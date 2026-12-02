# Design note: content database, rule engine, admin

Status: **approved by Doru 2026-12-01** (answers in §8). Nothing here is built yet.

## 1. Why

All 29 shelves are locked. Next we add why lines and word cards, and Doru does a manual read-through. Those need a proper place to work. The artifact page can't do it: it's read-only, can't take edits, and doesn't run the rules. Two goals:

1. **One place to edit content:** the admin (the content section of `secure.letterlyn.com`, already planned in plan.md).
2. **The same rules everywhere.** The command line, the admin and the publish step all run one rule engine, so a change that breaks a rule can't be saved or published.

## 2. Where we are today

- **Content:** JSON in `letterlyn/packages/content/catalog`: `shelves.json` and `topics/<shelf>.json`. Locks are in `audited.json` and Doru's reviews in `reviews.json`.
- **Change history:** `work/decisions/*.json` files.
- **Size:**
  - 29 shelves, 435 packs, 8,700 topics;
  - 147,520 word slots;
  - **34,069 different EN–RO pairs**: the most cards we'd need, fewer after leaving out names;
  - 97 why lines so far.
- **Rules live in three scripts:**
  - `check-catalog.mjs`: JavaScript, the main checker, ~40 checks;
  - `apply_decisions.py`: Python, checks each swap (hidden words, within-4, max uses, variety, ratings);
  - `second-checker.py`: Python, the independent cross-check.
  - `checker-selftest.py` plants rule breaks and makes sure each one is caught.
- **The app doesn't read the catalogue yet:** it still has its old built-in packs. So the format the app reads is still open, and we can design it now.

## 3. The data model

A word card is about a **word in one meaning**, not about a topic. A why line is about **a word in one topic**. That split is the key decision:

| Thing | Belongs to | Example |
|---|---|---|
| **Word card**: meaning + example, EN and RO | a **sense**: one EN–RO pair in one meaning | BAT=LILIAC (the animal) and BAT=BÂTĂ (the club) are two cards. TOKEN=JETON and TOKEN=FISĂ are two cards. |
| **Why line** | a **word in a topic** | why HUMIDITY is in *Hair* |
| **Lock, review** | a **pack** | Kitchen locked 2026-11-30 |

The same card shows in every topic that uses the word, so BAT=LILIAC is written and checked once.

### Tables (MySQL, next to the player tables the API already has)

- **shelves**: id, kind (universal/local), lang (for local), title_en, title_ro, position.
- **packs**: id, shelf, position, title_en, title_ro, covers, leaves, launch, added_on;
  - **locked** (yes/no + date, who, note);
  - **reviewed** (Doru's own read-through, kept separate: an automatic audit never marks a pack as reviewed).
- **topics**: id, pack, position (play order: within-4 depends on it), title_en, title_ro, learn (off for name topics).
- **senses**: id, en (nullable: Romanian place names have no English partner), ro (nullable), note to tell senses apart ("the animal").
- **topic_words**: topic, slot, sense, kind (word / "+" extra), rating (core/good/weak/bad), **why_en, why_ro**.
- **cards**: sense, meaning_en, example_en, meaning_ro, example_ro, status (draft/approved), approved by and when.
- **candidates**: replacement words per topic with ratings (today's `work/pools` and `work/ratings`), so the admin can suggest swaps.
- **flags**: a note on a pack, topic, word or card (text, who, open/resolved). This replaces artifact comments and pasted auditor lists.
- **change_log**: every change with who, when, before, after and why. This replaces `work/decisions`.
- **publishes**: version number, date, check report, file checksums.

## 4. One rule engine

**Where:** a TypeScript module in `packages/content/src/rules/`. `check-catalog.mjs` is already JavaScript, so this is mostly moving and splitting it, not rewriting.

**Input:** one catalogue snapshot (shelves, packs, topics, words, ratings, locks), in the same shape whether it comes from the JSON files or the database.

**Three functions:**
1. `checkCatalog(snapshot)`: every rule over everything. Used by `check-all` and the publish step.
2. `checkChange(snapshot, change)`: applies one change to a copy and returns:
   - any rule it breaks;
   - **which locked packs it affects**. For example, a word used once more on a shelf can push a word in a locked pack past 8 uses, or a new word can repeat within 4 puzzles of a locked topic.

   This replaces the checks in `apply_decisions.py`.
3. `suggest(snapshot, topic, slot)`: replacement words from the candidates, best rating first, **only ones that already pass every rule**. This is the admin's Swap button.

**Severity:** today "ALL CHECKS PASS" means 0 errors and 0 warnings, and we keep that. In the admin, **any issue blocks saving**. The allowed exceptions we decided (CAMP BED is UK, PAJAMAS=PIJAMA is fine, FRISBEE stays…) stay in the rule code as lists, as now. They change rarely, and each change has to pass the self-test.

**Speed:** the whole catalogue fits in memory (8,700 topics), so the admin can keep one snapshot in the API and recheck the affected shelf on each save. When porting, I'll measure it. The goal is under a second.

**Safety net:**
- **Parity test:** the new engine must report exactly what the old checker reports, on today's catalogue and on every planted break in the self-test. Only then is the old script retired.
- **Self-test** stays and runs in CI.
- **Second checker** (Python, written separately on purpose) runs at every publish on the exported snapshot. If the two disagree, publishing is blocked.

## 5. The flow in the admin

1. Browse: shelf → pack → topic, showing words, ratings, why lines and card status.
2. **Edit** a word, why line or card. The rules run live, and the issues show next to the field. Save works only when the change is clean.
3. **Locked packs** can't be edited. "Unlock" asks for a reason, which goes in the log, and the pack shows as "needs re-lock" until it's locked again. The editor also warns when a change touches other locked packs.
4. **Flags:** the auditor's comments and Doru's notes go on the exact word or topic. Resolving a flag means a change, or "keep" with a reason.
5. **Publish:** full rule check + second checker + self-test, then a versioned content file per language. Each publish is also exported as JSON into git, for history and backup.

**Roles (both built from the start; Doru, 2026-12-01):**

| | Admin | Content editor |
|---|---|---|
| Browse everything, see issues | yes | yes |
| Edit words, why lines, cards in **unlocked** packs (rules run on save) | yes | yes |
| Add and resolve flags, mark a pack "checked by me" | yes | yes |
| Approve cards (draft → approved) | yes | yes, logged with their name |
| Lock / unlock packs | yes | no: they ask with a flag |
| Publish content | yes | no |
| Create and disable users | yes | no |

Every account uses the same login rules (password + TOTP 2FA, lockout, 8 h sessions). Doru creates editors with an invite link, and the editor sets their password and 2FA on first login. Every change shows who made it.

## 6. Until the admin exists: JSON stays the source

We keep working on the JSON exactly as now, in shapes that import cleanly:
- **Why lines:** already in the topic files (`why`).
- **Word cards:** new files `catalog/cards/<shelf>.json`, keyed by sense: `"BAT=LILIAC"`, with `"#2"` for a second meaning of the same pair if one ever shows up.

  ```json
  "BAT=LILIAC": { "meaning_en": "...", "example_en": "...", "meaning_ro": "...", "example_ro": "...", "status": "draft" }
  ```
- **The checker gets card checks:**
  - every word in a locked pack has a card;
  - the example uses the word;
  - length limits;
  - no dictionary names;
  - no real people's names (from a list).

  Whether a card is kid-friendly stays a human check.

The one-time import reads exactly these files. After that, the database is the source and the JSON is only an export.

## 7. How content reaches the apps (Doru, 2026-12-01)

All content lives in the database and reaches the apps **only through the API**. A word fix never needs a store release.

- **Publish** creates a **content version**:
  - a small **manifest**: version, list of shelves and packs, a checksum per pack;
  - one **file per pack**: topics, words, why lines, and the cards for that pack's words.
- **The app** asks for the manifest on launch and downloads only the packs whose checksum changed. It saves them on the phone and plays from the saved copy, so it works offline after that.
- **First launch:** the app downloads the manifest plus the packs needed to start, and the rest in the background or when the player opens a shelf.
- **Size:** today's catalogue (all 8,700 topics, both languages) is 3.5 MB, 1.3 MB compressed. Cards will add several MB, which is why it's per pack, not one big file.
- **Starter in the app (Doru, 2026-12-01): the launch packs** (8 shelves × 5 packs). They're bundled in exactly the same format as a publish: the same manifest and the same per-pack files. On first launch, the app copies them into the same on-phone content store that synced packs use, as content version 0. After that there is one place and one code path for all content, and syncs update or replace the starter packs like any other pack. So a first launch with no internet still plays.
- **Web build:** the same manifest and pack files, cached by the browser.

## 8. Decisions (Doru, 2026-12-01)

1. **One card per meaning, shared across topics.** The same word uses the same card wherever the meaning is the same. A word with two meanings gets two cards (BAT=LILIAC, BAT=BÂTĂ).
2. **The admin comes before any manual content checking.** Reviewing content is the long-running work, so the process must be refined in the admin, not on artifact pages. Build the content section of the admin first.
3. **Content only through the API, saved on the phone.** The app bundles only the launch packs as a starter, in the same format and store as synced content (§7), and syncs each new publish.
4. **Two roles from the start:** admin and content editor (§5). Doru will create editors early.

## 9. Tech stack (approved by Doru 2026-12-01)

- **Everything in TypeScript, in the existing monorepo.**
- **Rule engine:** `packages/content`, shared by the CLI, the admin API and the tests.
- **Admin API:** Hono + MariaDB, the same stack as `apps/api`, sharing its db code. It's a **separate program on the same server** (`apps/admin-api`, its own systemd service and internal port), reached through nginx at `secure.letterlyn.com`. Admin routes don't exist in the public player API at all. No extra machine and no extra cost; setup steps for Remus are on the server checklist page (https://claude.ai/artifact/3RZVW5eDurcLFqf1Rdh33u, step 12).
- **Admin site:** `apps/admin`, Vite + React. The admin is mostly tables and forms, and React fits that (and matches the mobile app's React).
- **Content delivery:** publish writes the manifest and per-pack files. The player API (or nginx, with caching) serves them at `api.letterlyn.com`.
- **Python:**
  - The **second checker stays in Python** on purpose: a separate implementation in a different language is what makes it an independent check. It runs as a gate at publish (the server has python3) and in CI, together with the self-test.
  - The **wordfill tools** (`apply_decisions.py`, `trim_variety.py`, `mark_audited.py`) are replaced by admin features and retired.
  - The **pool and rating scripts** stay as offline tools only for as long as bulk drafting still uses them.

### Security (approved by Doru 2026-12-01)

What needs protecting: **player data** (accounts, saves, purchases) and **admin access** (whoever gets in can change content for every player). The published content itself is public by design, since every phone downloads it, so drafts, flags and logs never go into it.

- **Server** (on the server checklist page): only 80/443 open; SSH only from Remus's and Doru's IPs with keys; automatic security updates; no source code on the server.
- **Database:**
  - MariaDB listens only inside the server, never on the internet.
  - **Content and admin data live in their own database** (`letterlyn_content_prod`), with its own user. The player API's user has no access to it at all: no admin accounts, passwords, logs or drafts.
- **Admin is separated:**
  - its own program on the same server, with its own address (`secure.letterlyn.com`);
  - none of its routes exist on `api.letterlyn.com`.
  - Optional extra layer: Cloudflare Access (free for up to 50 users) in front of it, so nobody can even reach the login page without passing Cloudflare's own sign-in first.
- **Login:**
  - passwords hashed with argon2id;
  - **2FA required for everyone** (TOTP + backup codes);
  - lockout after 5 tries;
  - 8 h sessions in secure cookies (httpOnly, Secure, SameSite=Strict) with CSRF protection;
  - single-use invite links that expire in 48 h;
  - an admin can end any user's sessions.
- **Permissions checked on the server for every request**, not just hidden in the UI. An editor's request to lock or publish is refused by the API itself.
- **Requests:**
  - every input validated;
  - database queries always parameterized (as the current API already does);
  - body size limits and rate limits (already in the API).
- **Site headers:** HTTPS only, HSTS, a strict Content Security Policy on the admin site, no third-party scripts in the admin.
- **Secrets:** only in env files on the server, never in git; secret scanning on the repos; dependency versions pinned (already the case); `npm audit` in CI.
- **Logs:**
  - every admin action in the change log with who and when;
  - failed logins and lockouts logged;
  - an alert on repeated failures.
- **Backups:** encrypted snapshots, plus a real restore test (still open on the server checklist page).
- **Collect little:** player accounts store only what the game needs (no emails where a sign-in provider ID is enough), which also fits the kids policy.
- **Before launch:** a security review of the code (`/security-review`), and a check of the live admin from outside.

## 10. Order of work

**Progress:** step 1 done 2026-12-01: `packages/content/src/rules` (checkCatalog, checkChange, suggest). Parity with the old checker is proven on the real catalogue in 5 modes and on 34 planted breaks (`scripts/rules-parity.py`; the old script stays in `scripts/legacy/` until we retire it). 9 engine tests in check-all; a save check takes ~0.5 s.

Step 3 started 2026-12-01: `packages/db` (MariaDB helpers shared by both APIs), `apps/admin-api` with the content schema (migration `001_content`: shelves, packs, pack_locks, pack_reviews, topics, topic_slots, topic_words, senses, cards, card_complete_packs, candidates, flags, change_log, publishes, settings) and the one-time import (`npm run import -w @letterlyn/admin-api`, ~12 s for the whole catalogue). A round-trip test proves nothing is lost: the catalogue read back from the database equals the JSON snapshot, and the rule engine reports the same in 4 modes. **Senses are per shelf for now** (cards were written per shelf, for that shelf's topics); the same pair on two shelves is two senses until the admin offers a merge. Words are stored one row per language (`topic_words`), lined up by slot, so a new language needs no new columns. The real import runs only after the clearly wrong words (helper flags) are fixed. Not imported yet: the history in `work/decisions` (stays in git).

Audits vs locks (Doru, 2026-12-02): migration `003_pack_audits`; the import puts `audited.json` into `pack_audits` (information, still feeds the engine's "audited pack changed" check), `pack_locks` starts empty; the admin shows "Not reviewed · Audited <date>" until Doru locks a pack after his review. The admin will be restyled to the wireframes (sidebar, look, two-step sign-in, Content section) after the word flags are done; the topic review screen gets added to the wireframes first.

Step 5 (admin editing) built 2026-12-02, local only until Doru's OK: `apps/admin-api/src/content/edit.ts` (rule-checked word changes on a live in-memory snapshot, card edits and topic versions, flags, Topic OK in `topic_checks` (migration 004), lock/unlock with reason), review screens per wireframe boards 84 + 85, 6 API tests (`test/edit.test.ts`). In the admin, "audited pack changed" and "no word card" don't block a save (audits are information; locking needs every card).

Step 4 started 2026-12-01: sign-in and roles in `apps/admin-api` (migration `002_admin_users`). Name + password (argon2id, Node's built-in, ≥12 characters) + TOTP code or one-time backup code; 2FA secrets encrypted (AES-256-GCM, `TOTP_KEY`); single-use invite links (48 h), the first admin's from `npm run invite` on the server; 5 wrong tries → 15 min lock, every attempt in `admin_login_events` (90 days); 8 h sessions in a `__Host-` cookie (httpOnly, Secure, SameSite=Strict) + CSRF token + Origin check + JSON-only; roles checked by the API (`src/auth/roles.ts`: editors read/edit/flag; admins also lock, publish, manage users); admins can disable/enable, end sessions, reset 2FA, change roles (never themselves, never the last admin); every change in `change_log`. 16 auth tests + 6 import tests; CI workflow `check-admin-api.yml`. Next: the admin site (login, invite, 2FA setup screens), then the content browse.


1. **Rule engine** in TypeScript + parity test with today's checker. `check-all` keeps working, and nothing changes for Doru.
2. **Word-card pilot** on one shelf (Around the House), in JSON, alongside step 1. It sets the card fields, length and tone before the cards table is final. Doru looks at it in a simple page; real review starts in the admin.
3. **Database tables + one-time import** of today's JSON (topics, locks, why lines, pilot cards, pools, ratings, history).
4. **Admin v1:** login with 2FA, both roles and invites; browse shelf → pack → topic, issues, flags.
5. **Admin editing:** live rule checks, swap suggestions, lock/unlock with reasons, change log, "checked by" per pack.
6. **Publish + delivery:** content versions, manifest and per-pack files, the second checker as a gate, the JSON export to git; the API endpoints the app syncs from.
7. **Bulk why lines and cards** for all shelves, imported as drafts. Then Doru and the editors review in the admin, including the manual read-through.
8. **The app** switches from its built-in packs to synced content.
