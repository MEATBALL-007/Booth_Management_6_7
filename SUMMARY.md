# SUMMARY — round `auto/Booth_Management_6_7/2026-12-16_0013`

## What I did
- The prompt's `## Next task` was **empty**. The plan on the newest branch covers that case: carry, verify, record, stop. I didn't start a task.
- **Copied the whole tree** from the newest sibling branch, `_2026-12-16_0003` (`9d4800d`), in the commit `chore(autopilot): carry tree from _2026-12-16_0003 (9d4800d)`. Without the carry, this branch would be bare `main`, and its PR would propose deleting every audit test and doc.
- Added this round's entry to the top of the round log under `## Next task` in `AUTOPILOT.md`. I left the Next task instruction itself unchanged. All 20 criteria are ticked, and nothing is left that an agent can do unattended, so a person has to choose what comes next.
- I changed nothing in `src/` and added no file to `docs/autopilot/`.

## Why
- Copying the whole tree with `git checkout 9d4800d -- .` was safe:
  - `git merge-base HEAD 9d4800d` returned HEAD (`735de75`), so the source is a strict descendant of this branch.
  - `git diff --name-status --diff-filter=DR 735de75 9d4800d` printed nothing, so the carry neither deletes nor renames any file.
- `main` has commits the audit branches never saw (photo booth "กำลังถ่าย / Now Shooting", PromptPay id and PIN moved to env). `git diff --stat main HEAD` over the files those commits touched printed nothing, so the carry doesn't revert them. Those files are `src/i18n/labels.ts`, `src/screens/DisplayScreen.test.tsx`, `src/domain/appConfig.ts` (and its test), `.env.example`, `src/dashboard` and `CONTINUE_HERE.md`.
  - `DisplayScreen.tsx` differs from `main` only by the audit edits (`<En>` secondary text, `สด · LIVE`, no glow on the get-ready card). The diff removes none of the photo-booth lines.

## Verification
- After the carry:
  - `HEAD:` = `ce47fde` = `9d4800d:`, so the whole tree is byte-identical to the source.
  - `HEAD:src` = `64301b9` and `HEAD:docs` = `ab2c756`, the same as recent rounds. `main:src` = `5b6b233` is the control, and it differs.
  - Criteria in `AUTOPILOT.md`: 20 ticked (`^- \[x\]`), 0 open (`^- \[ \]`).
- `npm test -- --reporter=dot` (unpiped): **Test Files 59 passed (59) · Tests 453 passed (453)**, `TEST_OK`. stderr had only the usual `App.test.tsx` "Falling back to memory cache" line. No timeouts.
- `npm run build` (unpiped, run separately): `tsc -b` passed, 116 modules, PWA v1.3.0 generateSW with 5 entries, `BUILD_OK`.
  - Output files: `index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`. All three content hashes match `_0003`'s.
- Post-docs Verify re-run (after docs commit `76c433e`; unpiped, test and build run separately):
  - `npm test -- --reporter=dot` → **59 files · 453 tests passed, 0 errors**, `TEST_OK`. stderr had only the usual memory-cache line.
  - `npm run build` → `BUILD_OK`, and all three hashes match again (`index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`).

## What I did NOT do
- Didn't start any task (rule 1; the plan also says to stop).
- Didn't touch `firestore.rules` (out of scope).

## Risk
- 🚨 **`firestore.rules:18` still reads `allow read, write: if request.time < timestamp.date(2026, 9, 30);`**. I re-read it this round. That date has passed, so a deployed copy of these rules **denies every read and write**. A person needs to fix this before the system goes live again.
- `main`'s `AUTOPILOT.md` is still the August version. Until one of these `auto/*` branches is merged, every round starts from bare `main` and has to carry again. Each new commit on `main` raises the chance that a future carry quietly reverts it.
- These gaps are pinned by tests, and nobody has fixed them:
  - There's no export.
  - Happy-Hour, cash-close and passport aren't built.
  - The race when two devices write at once (`idempotency E1`) is still open.
  - The PWA has `icons: []`, so it can't be installed.
  - `rounded-xl` is rounder than `rounded-2xl`.
  - HQ presence rows from two machines on the same booth look identical.
- Known flakes:
  - Tests that spawn git sometimes time out at 5s.
  - `npm test` can exit non-zero even with all 453 tests passing, because of an `EnvironmentTeardownError` from `App.test.tsx`.
  - **If CI is red, check for these two before calling it a regression.**
- Matching hashes prove the carried source is *unchanged*. They don't prove it's *correct*.
