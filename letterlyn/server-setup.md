# Letterlyn server setup (AWS Lightsail), for Remus

> **Status 2026-11-20 (Remus):** steps 1–9 and 11 done except: SSH keys, systemd units, email + MX/SPF/DKIM, disk alarm, uptime check, restore test. Backups changed: snapshots only, no nightly dumps for now. Env files use `DB_*` fields (the API reads them).

Letterlyn's own server. It's separate from every other business.
Ready-made server files are in the letterlyn repo under `apps/api/deploy/` (Doru sends them): systemd units, nginx config, sudoers rule, env example.

## 1. Instance
- **OS:** Ubuntu 24.04 LTS.
- **Region:** Frankfurt (eu-central-1).
- **Plan:** 2 GB RAM (about $12/month). Resize later if needed.
- **Static IP:** attach one.
- **Automatic daily snapshots:** on, keep 7.

## 2. Firewall (Lightsail networking)
- Ports **80 and 443** open to everyone.
- **SSH (22):** only from Remus's and Doru's IPs, key login only, no passwords.
- The database is never exposed to the internet.

## 3. DNS (A records → static IP)
- `letterlyn.com` and `www.letterlyn.com` (www redirects to the apex)
- `play.letterlyn.com`
- `api.letterlyn.com`
- `staging-api.letterlyn.com`
- Plus MX / SPF / DKIM for the email provider (section 10).

## 4. Software
- nginx
- Node.js 24 LTS from NodeSource (so it lives at `/usr/bin/node`)
- rsync and curl (used by the deploys)
- MariaDB 11, bound to localhost only
- certbot (Let's Encrypt) with automatic renewal
- unattended-upgrades for security patches

## 5. Users and folders
- **Deploy user:** `letterlyn`, non-root, owns everything below.
- **No repo, no git, no source code on the server.** GitHub Actions builds on every push (`staging` branch → staging, `main` → production) and uploads only the finished files over SSH. The same steps also run as a script from Doru's Mac.
- **SSH keys on `letterlyn`:** the GitHub Actions deploy key and Doru's key (Doru sends both public keys).
- **Sudo rule:** `letterlyn` may only restart `letterlyn-api` and `letterlyn-api-staging` (no password), nothing else. File: `sudoers-letterlyn` → `/etc/sudoers.d/letterlyn`, mode 440.
- **Web roots:** `/srv/letterlyn/www/site` and `/srv/letterlyn/www/play`. They receive only built files.
- **API:** `/srv/letterlyn/api/releases/<id>` (production) and `/srv/letterlyn/api-staging/releases/<id>` (staging): one bundled file each, `current` points at the live one. A failed health check switches back automatically.

## 6. nginx sites (HTTPS everywhere, HTTP → HTTPS)
- Ready-made: `letterlyn.conf` → `/etc/nginx/sites-available/`, enabled, then one `certbot --nginx` run for all five names.
- **letterlyn.com** → `/srv/letterlyn/www/site`
- **play.letterlyn.com** → `/srv/letterlyn/www/play`
  - gzip on.
  - Long cache for hashed asset files (`/assets/*`), no cache for `index.html`.
- **api.letterlyn.com** → reverse proxy to `127.0.0.1:3000`
- **staging-api.letterlyn.com** → reverse proxy to `127.0.0.1:3001`

## 7. API services (systemd; files ready: `letterlyn-api.service`, `letterlyn-api-staging.service`)
- **Services:** `letterlyn-api` (port 3000) and `letterlyn-api-staging` (port 3001), `Restart=always`.
- **Secrets:** `/etc/letterlyn/api.env` and `/etc/letterlyn/api-staging.env`, mode 600, owned by `letterlyn`. Never in git.
- Template: `api.env.example`. The API creates its tables itself on start (migrations).

## 8. Database
- **Databases:** `letterlyn_prod` and `letterlyn_staging`.
- **Users:** one per database, privileges only on its own database.

## 9. Backups
- **Database dump:** nightly dump of both databases (gzip) to a **private Lightsail bucket**, kept 30 days.
- **Snapshots:** the daily instance snapshots (section 1).
- **Restore test:** once, after the first real data.

## 10. Email
- **Addresses:** `support@letterlyn.com` (required by the app stores) and `privacy@letterlyn.com` (GDPR requests). A forward to Doru's inbox is enough.
- **Provider:** the company's usual one.

## 11. Monitoring
- **Lightsail alarms:** CPU > 80% and disk > 80% send email.
- **Uptime check:** free (e.g. UptimeRobot) on `https://api.letterlyn.com/health`, which arrives with M2.

## 12. Admin and content (secure.letterlyn.com), added 2026-12-01

The admin runs **on this same server**: a second Node program next to the player API, plus a folder with the admin site's files. Nothing new to buy. Ready-made files (service units, nginx block, sudoers line, env example) will be in `apps/admin-api/deploy/` when the admin is built; Doru sends them.

**DNS**
- `secure.letterlyn.com` and `staging-secure.letterlyn.com` → the same static IP.

**System user (separation)**
- New system user **`letterlyn-admin`**: no login shell, no SSH. The admin services run as this user; the player API keeps running as `letterlyn`.
- The deploy user `letterlyn` still uploads all releases, and the admin release folders are readable by `letterlyn-admin`.

**Folders**
- **Admin site files:** `/srv/letterlyn/www/secure` and `/srv/letterlyn/www/secure-staging`, built files only (uploaded by `letterlyn`).
- **Admin API:** `/srv/letterlyn/admin-api/releases/<id>` and `/srv/letterlyn/admin-api-staging/releases/<id>`, with a `current` link, like the player API.
- **Published content:** `/srv/letterlyn/content` and `/srv/letterlyn/content-staging`. Owned by `letterlyn-admin`, which writes new content versions there when Doru publishes. Readable by nginx; nobody else writes there.

**Services (systemd)**
- `letterlyn-admin-api` (port **3002**) and `letterlyn-admin-api-staging` (port **3003**), `User=letterlyn-admin`, `Restart=always`, listening on 127.0.0.1 only.
- Secrets: `/etc/letterlyn/admin-api.env` and `/etc/letterlyn/admin-api-staging.env`, mode 600, owned by `letterlyn-admin`. They hold the content database login, the session secret and the 2FA encryption key. Never in git.
- **Sudo rule:** add `letterlyn-admin-api` and `letterlyn-admin-api-staging` to the restart-only list of `letterlyn`.

**Database**
- New databases: **`letterlyn_content_prod`** and **`letterlyn_content_staging`**.
- New users: **`letterlyn_admin_prod`** and **`letterlyn_admin_staging`**, privileges only on their own content database. The admin creates its tables itself on start (migrations).
- The player users (`letterlyn_prod`, `letterlyn_staging`) get **no** access to the content databases.
- Later, when the admin gets player pages (flags, players, purchases), the admin user gets read access on specific player tables. Doru will say which.

**nginx**
- **secure.letterlyn.com:**
  - `/` → `/srv/letterlyn/www/secure` (the admin site; `index.html` for every page path);
  - `/api/` → reverse proxy to `127.0.0.1:3002`.
- **staging-secure.letterlyn.com:** the same, with `secure-staging` and port 3003.
- **Headers on both:**
  - HSTS;
  - `X-Frame-Options: DENY`;
  - `X-Content-Type-Options: nosniff`;
  - `Referrer-Policy: no-referrer`;
  - `X-Robots-Tag: noindex`;
  - a strict Content-Security-Policy (the ready-made block has it).
- **Login rate limit:** an nginx `limit_req` on `/api/auth/` (about 5 per minute per IP), on top of the app's own lockout.
- **api.letterlyn.com** gets one new location: `/content/` → `/srv/letterlyn/content` (static files, gzip, long cache for versioned files, no cache for `manifest.json`). Same on staging with `content-staging`.
- Add both new names to the certbot certificate.

**Software**
- **python3** (already on Ubuntu 24.04): the publish step runs the second checker with it. Standard library only, nothing to install.

**Backups**
- Include the two content databases in the snapshots and dumps (section 9) **and** `/srv/letterlyn/content`.
- The content database is the only copy of the editors' work, so a restore test matters here.

**Optional extra layer (decide with Doru)**
- **Cloudflare Access** in front of `secure.letterlyn.com` (free up to 50 users): nobody reaches even the login page without first passing Cloudflare's sign-in.
- It needs the letterlyn.com DNS on Cloudflare (proxied). If DNS stays where it is, skip this. The admin's own 2FA and lockout still protect it.

**Email (not needed for v1)**
- Invites: the admin copies the invite link and sends it to the editor directly, so the admin sends no email.
- Login alerts are written to the log at first; email alerts later through the company's mail provider (section 10).

## Priority
1. **Now** (before any store submission):
   - **Email:** section 10.
   - **Site:** sections 1–6 for letterlyn.com, so the privacy policy page has a home.
2. **Before M2 goes live:**
   - **API and database:** sections 7–9.
   - **Monitoring:** section 11.
3. **Before the admin goes live:**
   - **Admin and content:** section 12.
