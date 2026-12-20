# SUMMARY — round `auto/Booth_Management_6_7/2026-12-21_0023`

## What I did
- The prompt's `## Next task` was **empty**. The plan on the newest branch says what to do in that case: carry, verify, record, stop. I didn't start a task.
- **Copied the whole tree** from the newest sibling branch, `_2026-12-21_0013` (`4e9e7ce`), in the commit `chore(autopilot): carry tree from _2026-12-21_0013 (4e9e7ce)`. This branch was cut from bare `main`, so without the carry its PR would propose deleting every audit test and doc.
- Added this round's entry to the top of the round log under `## Next task` in `AUTOPILOT.md`. I didn't change the instruction itself: all 20 criteria are ticked, and a person has to choose what happens next.
- Changed nothing in `src/` and added no file to `docs/autopilot/`.

## Why
- The one-command whole-tree carry (`git checkout 4e9e7ce -- .`) was safe for two reasons:
  - `git merge-base HEAD 4e9e7ce` returned HEAD (`735de75`), so the source descends from this branch and already contains everything on `main`.
  - `git diff --diff-filter=D --name-status HEAD 4e9e7ce` printed nothing, so the carry deletes no file.
- `4e9e7ce` differs from the previous tip `_2026-12-21_0003` (`1b72510`) only in `AUTOPILOT.md` and `SUMMARY.md`. No source changed between those rounds.
- `main` is still at `735de75`, so the carry can't revert any new `main` commit. `main`'s `nowServingLabel` is still in `DisplayScreen.tsx` (2 occurrences).

## Verification
- Tree hashes after the carry commit:
  - `HEAD:` = `88100b8` = `4e9e7ce:`, so the tree is byte-identical to the source.
  - `HEAD:src` = `64301b9` and `HEAD:docs` = `ab2c756`, the same as recent rounds.
- Anchored tick count in `AUTOPILOT.md`: 20 ticked (`^- \[x\]`), 0 open (`^- \[ \]`).
- Verify, before the docs commit, run unpiped as two separate commands:
  - `npm test -- --reporter=dot` → **Test Files 59 passed (59) · Tests 453 passed (453)**, `TEST_OK`, no timeouts. The only stderr was the usual `Falling back to memory cache` line from `App.test.tsx`. No gRPC `INVALID_ARGUMENT` lines this time.
  - `npm run build` → `tsc -b` passed, 116 modules, PWA v1.3.0 generateSW with 5 entries (849.13 KiB), `BUILD_OK`.
  - Bundle hashes `index-bTUIGpdg.css`, `index-CyVIMiFT.js` and `workbox-9c191d2f.js` all match last round's.
- I didn't re-run after the docs commit. That commit changes only `AUTOPILOT.md` and `SUMMARY.md`. Neither file is under `src/` or read by any test or the build, and `HEAD:src` is unchanged.

## What I did NOT do
- Didn't start a task. Rule 1 forbids it, and the plan says stop.
- Didn't touch `firestore.rules` (out of scope).

## Risk
- 🚨 **`firestore.rules:18` still reads `allow read, write: if request.time < timestamp.date(2026, 9, 30);`** (I read it again this round). That date has passed, so a deployed copy **denies every read and write**. A person needs to fix this before the system is used live again.
- `main`'s `AUTOPILOT.md` is still the August version. Until one of these `auto/*` branches is merged, every round starts from bare `main` and has to carry again.
- `App.test.tsx` uses an unmocked Firestore that opens real network connections. In earlier rounds it intermittently printed gRPC errors or raised an `EnvironmentTeardownError`. If `npm test` exits non-zero with all 453 tests green, look at its `Errors` line first.
- Gaps pinned by tests and still unfixed:
  - no export
  - Happy-Hour, cash-close and passport not built
  - two-device write race (`idempotency E1`) open
  - PWA `icons: []`, so the app can't be installed
  - `rounded-xl` is rounder than `rounded-2xl`
  - HQ presence rows from two machines on one booth look identical
- Matching hashes prove the carried source is *unchanged*. They don't prove it's *correct*.
