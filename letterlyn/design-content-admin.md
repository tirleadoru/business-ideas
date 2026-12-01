# Design note: content database, rule engine, admin

Status: **draft for Doru's approval** (2026-12-01). Nothing here is built yet.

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

**Roles:** for now, admin (everything). Later, an **editor** role for native-speaker checkers: they can edit and flag, but not unlock or publish.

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

## 7. Order of work

1. **Rule engine** in TypeScript + parity test with today's checker. Nothing changes for Doru, and `check-all` keeps working.
2. **Word-card pilot** on one shelf (Around the House), in JSON. It shows the fields, length and tone, and how we handle words with two meanings.
3. **Database tables + import** of today's JSON, plus admin v1, read-only: browse, issues, flags.
4. **Admin editing:** live checks, swap suggestions, lock/unlock, change log.
5. **Publish:** versioned content files, second checker, JSON export.
6. **Bulk why lines and cards** for all shelves, imported as drafts and reviewed in the admin. Doru's manual read-through happens there too.

Steps 1 and 2 don't depend on each other and can start now.

## 8. Questions for Doru

1. **Cards per sense, shared across topics** (one BAT=LILIAC card everywhere): OK?
2. **The content section first** in the planned admin site (before players, purchases…), with the same login rules: 2FA, lockout, audit log. OK?
3. **How the app gets content.** I recommend: the app downloads the published content version, with a copy bundled in each release as fallback, so word fixes don't need a store release. The other option is content only through app releases, which is simpler but slow to fix.
4. **Editor role** for native-speaker checkers later: wanted, or admin-only for now?
