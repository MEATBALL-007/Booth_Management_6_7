# SUMMARY — round `auto/Booth_Management_6_7/2026-12-21_0033`

## What I did
- The prompt's `## Next task` was **empty**. The plan on the newest branch says what to do in that case: carry, verify, record, stop. I didn't start a task.
- **Copied the whole tree** from the newest sibling branch, `_2026-12-21_0023` (`2f3aee2`), in the commit `chore(autopilot): carry tree from _2026-12-21_0023 (2f3aee2)`. This branch was cut from bare `main`, so without the carry its PR would propose deleting every audit test and doc.
- Added this round's entry to the top of the round log under `## Next task` in `AUTOPILOT.md`. I didn't change the instruction itself: all 20 criteria are ticked, and a person has to choose what happens next.
- Changed nothing in `src/` and added no file to `docs/autopilot/`.

## Why
- The one-command whole-tree carry (`git checkout 2f3aee2 -- .`) was safe for two reasons:
  - `git merge-base HEAD 2f3aee2` returned HEAD (`735de75`), so the source descends from this branch and already contains everything on `main`.
  - `git diff --diff-filter=D --name-only HEAD 2f3aee2` printed nothing, so the carry deletes no file.
- `2f3aee2` differs from the previous tip `_2026-12-21_0013` (`4e9e7ce`) only in `AUTOPILOT.md` and `SUMMARY.md`. No source changed between those rounds.
- `main` is still at `735de75`, so the carry can't revert any new `main` commit. `main`'s `nowServingLabel` is still in `DisplayScreen.tsx` (2 occurrences).

## Verification
- Right after the carry commit:
  - `git diff --stat --cached 2f3aee2` printed nothing.
  - `HEAD:` = `bc8d0f4` = `2f3aee2:`, so the tree is byte-identical to the source.
  - `HEAD:src` = `64301b9` and `HEAD:docs` = `ab2c756`, the same as recent rounds.
- Anchored tick count in `AUTOPILOT.md`: 20 ticked (`^- \[x\]`), 0 open (`^- \[ \]`).
- I ran Verify before the docs commit, unpiped, as two separate commands:
  - `npm test -- --reporter=dot` printed **Test Files 59 passed (59) · Tests 453 passed (453)** and `TEST_OK`, with no timeouts. The only stderr was the usual `Falling back to memory cache` line from `App.test.tsx`.
  - `npm run build` passed `tsc -b`, built 116 modules, ran PWA v1.3.0 generateSW with 5 entries (849.13 KiB), and printed `BUILD_OK`.
  - The bundle hashes `index-bTUIGpdg.css`, `index-CyVIMiFT.js` and `workbox-9c191d2f.js` all match last round's.
- I didn't re-run after the docs commit. It changes only `AUTOPILOT.md` and `SUMMARY.md`. Neither file is under `src/`, and no test or build step reads them. `HEAD:src` is unchanged.

## What I did NOT do
- I didn't start a task. Rule 1 forbids it, and the plan says stop.
- I didn't touch `firestore.rules` because it's out of scope.

## Risk
- 🚨 **`firestore.rules:18` still reads `allow read, write: if request.time < timestamp.date(2026, 9, 30);`** (I read it again this round). That date has passed, so a deployed copy **denies every read and write**. A person needs to fix this before the system is used live again.
- `main`'s `AUTOPILOT.md` is still the August version. Until one of these `auto/*` branches is merged, every round starts from bare `main` and has to carry again.
- `App.test.tsx` uses an unmocked Firestore that opens real network connections. In earlier rounds it sometimes printed gRPC errors or raised an `EnvironmentTeardownError`. If `npm test` exits non-zero with all 453 tests green, look at its `Errors` line first.
- These gaps are pinned by tests and still unfixed:
  - There's no export.
  - Happy-Hour, cash-close and passport aren't built.
  - The two-device write race (`idempotency E1`) is still open.
  - PWA has `icons: []`, so the app can't be installed.
  - `rounded-xl` is rounder than `rounded-2xl`.
  - HQ presence rows from two machines on the same booth look identical.
- Matching hashes prove the carried source is *unchanged*. They don't prove it's *correct*.
