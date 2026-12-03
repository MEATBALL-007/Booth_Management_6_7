# SUMMARY — round `auto/Booth_Management_6_7/2026-12-04_0004`

## What I did
- The prompt's `## Next task` was **empty**. The plan's own Next task says no work is left that an agent can pick up unattended, so this round was carry → verify → record → stop. All **20/20** acceptance criteria are ticked (anchored `^- \[x\]` count = 20, unticked = 0).
- The runner cut this branch from bare `main` (`735de75`), so I **carried the whole tree** from the newest sibling branch, `_2026-12-03_0034` (`4f361eb`). Commit: `chore(autopilot): carry tree from _2026-12-03_0034 (4f361eb)`.
- Added this round's entry to the top of the round log under `## Next task` in `AUTOPILOT.md`. The instruction itself is unchanged and still correct: a person has to choose the next piece of work.
- No `src/` changes and no new `docs/autopilot/` file.

## Why
- Without the carry, this branch is identical to `main`, and its PR would propose a tree missing all 59 test files and the audit docs.
- Copying the whole tree with `git checkout 4f361eb -- .` was safe because:
  - `git merge-base HEAD 4f361eb` returned HEAD (`735de75`), so the carry only adds on top of `main`.
  - `git diff --diff-filter=D HEAD 4f361eb` printed nothing, so no file is dropped.
  - `--diff-filter=D` from the three older tips (`7bc8cfd`, `57cf89b`, `74f9a6f`) to `4f361eb` also printed nothing, so the newest tip is not missing anything an earlier round had.
  - `4f361eb` differs from `7bc8cfd` (`_0024`) only in `AUTOPILOT.md` and `SUMMARY.md`, so the code is a tree earlier rounds already verified.
- `main`'s latest feature (photo booth "กำลังถ่าย / Now Shooting") survives the carry. The string is still in `src/i18n/labels.ts` and `src/screens/DisplayScreen.test.tsx`.

## Verification
- Before the carry commit, `git diff --stat --cached 4f361eb` printed nothing.
- After the carry commit:
  - `HEAD:` = `5458e0d` = `4f361eb:`, so the whole tree is byte-identical to the source.
  - `HEAD:src` = `64301b9` and `HEAD:docs` = `ab2c756`, both matching the recorded values. Control: `main:src` = `5b6b233`.
- `npm test -- --reporter=dot` (unpiped, first run): **Test Files 59 passed (59) · Tests 453 passed (453)**, `TEST_OK`. No timeouts and no teardown error.
- `npm run build` (unpiped, separate call):
  - `tsc -b` passed, 116 modules, PWA v1.3.0 generateSW with **5 entries**, `BUILD_OK`.
  - Output files: `index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`.
- All three content hashes match the previous round, so the production bytes are unchanged.
- Post-docs re-run: see the last line of this file.

## What I did NOT do
- Did not start any new work. The plan says a person must choose it, and prompt rules 1 and 5 forbid inventing a substitute task.
- Did not touch `firestore.rules`, which is out of scope.

## Risk
- 🚨 **`firestore.rules:18` still reads `allow read, write: if request.time < timestamp.date(2026, 9, 30);`** (re-read this round). That date has passed, so a deployed copy of these rules **denies every read and write**. A person needs to fix this before the system is used live again.
- Gaps that tests pin but nobody has fixed:
  - no export
  - Happy-Hour, cash-close and passport are not built
  - two-device write race (`idempotency E1`)
  - PWA has `icons: []`, so it can't be installed
  - `rounded-xl` is rounder than `rounded-2xl`
  - HQ presence rows can't be told apart
- Known flakes, neither of which hit this round's first run:
  - Tests that spawn git sometimes time out at 5s (P1, `roundedScale`, `pwa` I2).
  - `npm test` can exit non-zero with all 453 tests passing, because of an `EnvironmentTeardownError` from `src/App.test.tsx`, the one file that boots real Firestore. The previous round hit it once.
  - **If CI is red, check for these two before calling it a regression.**
- Matching hashes prove the carried source is *unchanged*, not that it is *correct*.

Post-docs Verify re-run (after docs commit `ea5be22`, unpiped, test and build as separate calls): `npm test -- --reporter=dot` → **59 files · 453 tests passed, 0 errors**, `TEST_OK` on the first run · `npm run build` → `BUILD_OK`, all three hashes match again (`index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`).
