# SUMMARY — round `auto/Booth_Management_6_7/2026-12-13_0023`

## What I did
- The prompt's `## Next task` was **empty**. The plan on the newest branch says what to do in that case: carry, verify, record, stop. I started no task.
- **Copied the whole tree** from the newest sibling branch, `_2026-12-13_0013` (`90205ec`), in commit `chore(autopilot): carry tree from _2026-12-13_0013 (90205ec)`. Without this, the branch would be bare `main`, and its PR would propose deleting all the audit tests and docs.
- Added this round's entry to the top of the round log under `## Next task` in `AUTOPILOT.md`. The Next task itself is unchanged, because no work is left that an agent can do unattended. A person has to choose what comes next.
- I changed nothing in `src/` and added no file to `docs/autopilot/`.

## Why
- Copying the whole tree with `git checkout 90205ec -- .` was safe for three reasons:
  - `git merge-base HEAD 90205ec` returned HEAD (`735de75`), so the source is a strict descendant of this branch. `main` has not moved.
  - `git diff --diff-filter=D --name-only HEAD 90205ec` printed nothing, so the carry deletes no file.
  - The same deletion check from `e0ce372` (`_2026-12-13_0003`) and from `136ec93` (`_2026-12-12_0033`) to `90205ec` also printed nothing. `e0ce372` → `90205ec` differs only in `AUTOPILOT.md` and `SUMMARY.md`, so the source carries a docs-only change and nothing in `src/`.

## Verification
- After the carry:
  - `git diff --stat --cached 90205ec` (before committing) printed nothing.
  - `HEAD:` = `1516d39` = `90205ec:`, so the whole tree is byte-identical to the source.
  - `HEAD:src` = `64301b9`, the same as the last several rounds. `HEAD:docs` = `ab2c756`. Control: `main:src` = `5b6b233`, which shows the hash does change when the tree does.
  - Criteria block (`AUTOPILOT.md` lines 13–549): 20 ticked, 0 unticked.
- `npm test -- --reporter=dot` (unpiped): **Test Files 59 passed (59) · Tests 453 passed (453)**, `TEST_OK`. stderr had only the usual `App.test.tsx` "Falling back to memory cache" line. No timeouts.
- `npm run build` (unpiped, run separately): `tsc -b` passed, 116 modules, PWA generateSW with 5 entries, `BUILD_OK`. Output files: `index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`. All three content hashes match the previous rounds, so the production bytes are unchanged.
- Post-docs Verify re-run (after docs commit `97dd710`, unpiped, test and build run separately): `npm test -- --reporter=dot` → **59 files · 453 tests passed, 0 errors**, `TEST_OK`. `npm run build` → `BUILD_OK`, and all three hashes match again (`index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`).

## What I did NOT do
- Did not start any task (rule 1, and the plan says to stop).
- Did not touch `firestore.rules` (out of scope).

## Risk
- 🚨 **`firestore.rules:18` still reads `allow read, write: if request.time < timestamp.date(2026, 9, 30);`** (re-read this round). That date has passed, so a deployed copy of these rules **denies every read and write**. A person needs to fix this before the system is used live again.
- `main`'s `AUTOPILOT.md` is still the August version. Until one of these `auto/*` branches is merged, every round starts from bare `main` and has to carry again.
- Gaps that tests pin but nobody has fixed:
  - No export.
  - Happy-Hour, cash-close and passport are not built.
  - The two-device write race (`idempotency E1`) is still open.
  - The PWA has `icons: []`, so it can't be installed.
  - `rounded-xl` is rounder than `rounded-2xl`.
  - HQ presence rows from two machines on the same booth look identical.
- Known flakes: tests that spawn git sometimes time out at 5s, and `npm test` can exit non-zero with all 453 tests passing because of an `EnvironmentTeardownError` from `App.test.tsx`. **If CI is red, check for these two before calling it a regression.**
- Matching hashes prove the carried source is *unchanged*, not that it is *correct*.
