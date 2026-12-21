# SUMMARY — round `auto/Booth_Management_6_7/2026-12-22_0023`

## What I did
- The prompt's `## Next task` was **empty**, and all 20 acceptance criteria are already ticked. The plan on the newest branch says what to do in that case: carry, verify, record, stop. I didn't start a task.
- **Copied the whole tree** from the newest sibling branch, `_2026-12-22_0013` (`7b08761`), in the commit `chore(autopilot): carry tree from _2026-12-22_0013 (7b08761)`. This branch was cut from bare `main`, so without the carry its PR would propose deleting every audit test and doc.
- Added this round's entry to the top of the round log under `## Next task` in `AUTOPILOT.md`. I didn't change the instruction itself, because a person has to choose what happens next.
- Changed nothing in `src/` and added no file to `docs/autopilot/`.

## Why
- The one-command whole-tree carry (`git checkout 7b08761 -- .`) was safe for two reasons:
  - `git merge-base HEAD 7b08761` returned HEAD (`735de75`), so the source descends from this branch and already contains everything on `main`.
  - `git diff --diff-filter=D --name-only HEAD 7b08761` printed nothing, so the carry deletes no file.
- `7b08761` differs from the tip before it, `_2026-12-22_0003` (`2ff37a1`), only in `AUTOPILOT.md` and `SUMMARY.md`. `src` hashes to `64301b9` and `docs` to `ab2c756` on both, and on `_2026-12-21_0033` too.
- `main` is still at `735de75`, so the carry can't revert a new `main` commit. `main`'s `nowServingLabel` is still present in `DisplayScreen.tsx` (2 occurrences).

## Verification
- Right after the carry commit:
  - `git diff --stat --cached 7b08761` printed nothing.
  - `HEAD:` = `7db7aa1` = `7b08761:`, so the tree is byte-identical to the source.
  - `HEAD:src` = `64301b9` and `HEAD:docs` = `ab2c756`, the same as recent rounds. `main:src` = `5b6b233` is the control: the hash really does tell the two trees apart.
- Anchored tick count in `AUTOPILOT.md`: 20 ticked (`^- \[x\]`).
- I ran Verify before the docs commit as two separate unpiped commands:
  - `npm test` printed **Test Files 59 passed (59) · Tests 453 passed (453)** and `TEST_OK`.
  - `npm run build` passed `tsc -b`, built 116 modules, ran PWA v1.3.0 generateSW with 5 entries (849.13 KiB), and printed `BUILD_OK`.
  - The bundle hashes `index-bTUIGpdg.css`, `index-CyVIMiFT.js` and `workbox-9c191d2f.js` all match last round's.
- I didn't re-run after the docs commit. It changes only `AUTOPILOT.md` and `SUMMARY.md`, neither of which is under `src/` or read by a test or the build. `HEAD:src` is unchanged.

## What I did NOT do
- I didn't start a task. Rule 1 forbids it, and the plan says stop.
- I didn't touch `firestore.rules` because it's out of scope.

## Risk
- 🚨 **`firestore.rules:18` still reads `allow read, write: if request.time < timestamp.date(2026, 9, 30);`** (I read it again this round). That date has passed, so a deployed copy **denies every read and write**. A person needs to fix this before the system is used live again.
- `main`'s `AUTOPILOT.md` is still the August version. Until one of these `auto/*` branches is merged, every round starts from bare `main` and has to carry again. This loop has now repeated for hundreds of rounds with no new work; a person should merge one branch and either write a new `## Next task` or stop the runner.
- `App.test.tsx` uses an unmocked Firestore that opens real network connections. In earlier rounds it sometimes raised an `EnvironmentTeardownError`. If `npm test` exits non-zero with all 453 tests green, look at its `Errors` line first.
- These gaps are pinned by tests and still unfixed:
  - There's no export.
  - Happy-Hour, cash-close and passport aren't built.
  - The two-device write race (`idempotency E1`) is still open.
  - PWA has `icons: []`, so the app can't be installed.
  - `rounded-xl` is rounder than `rounded-2xl`.
  - HQ presence rows from two machines on the same booth look identical.
- Matching hashes prove the carried source is *unchanged*. They don't prove it's *correct*.
