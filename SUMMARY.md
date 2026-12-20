# SUMMARY — round `auto/Booth_Management_6_7/2026-12-21_0013`

## What I did
- The prompt's `## Next task` was **empty**. For that case the plan on the newest branch says: carry, verify, record, stop. I didn't start a task.
- **Copied the whole tree** from the newest sibling branch, `_2026-12-21_0003` (`1b72510`), in the commit `chore(autopilot): carry tree from _2026-12-21_0003 (1b72510)`. Without the carry this branch is bare `main`, and its PR would propose deleting every audit test and doc.
- Added this round's entry to the top of the round log under `## Next task` in `AUTOPILOT.md`. I left the instruction itself alone: all 20 criteria are ticked and nothing more can be done unattended, so a person has to choose the next step.
- Changed nothing in `src/` and added no file to `docs/autopilot/`.

## Why
- The whole-tree carry (`git checkout 1b72510 -- .`) was safe for two reasons:
  - `git merge-base HEAD 1b72510` returned HEAD (`735de75`), so the source descends from this branch and already contains everything on `main`.
  - `git diff --diff-filter=D --name-status HEAD 1b72510` printed nothing, so the carry deletes no file.
- `1b72510` differs from the previous tip `_2026-12-20_0033` (`9d7d471`) only in `AUTOPILOT.md` and `SUMMARY.md`, so no source changed between those rounds.
- `main` is still at `735de75`, so no new commit on `main` could be reverted. `main`'s `nowServingLabel` is still in `DisplayScreen.tsx` (2 occurrences).

## Verification
- Tree hashes after the carry commit:
  - `HEAD:` = `a22df48` = `1b72510:`, so the whole tree is byte-identical to the source.
  - `HEAD:src` = `64301b9` and `HEAD:docs` = `ab2c756`, the same as recent rounds.
- Anchored tick count in `AUTOPILOT.md`: 20 ticked, 0 open.
- Before the docs commit, unpiped, as two separate commands:
  - `npm test -- --reporter=dot` → **Test Files 59 passed (59) · Tests 453 passed (453)**, `TEST_OK`, no timeouts.
  - `npm run build` → `tsc -b` passed, 116 modules, PWA v1.3.0 generateSW with 5 entries (849.13 KiB), `BUILD_OK`.
  - Bundle hashes `index-bTUIGpdg.css`, `index-CyVIMiFT.js` and `workbox-9c191d2f.js` all match last round's.
- Post-docs Verify re-run, after docs commit `e717e7c` (unpiped, test and build as separate commands):
  - `npm test -- --reporter=dot` → **59 files · 453 tests passed**, `TEST_OK`. stderr had only the memory-cache line: the gRPC `INVALID_ARGUMENT` lines from the first run **did not come back**, so they are intermittent.
  - `npm run build` → `BUILD_OK`, and all three hashes match again (`index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`).

## What I did NOT do
- Didn't start a task. Rule 1 forbids it, and the plan says stop.
- Didn't touch `firestore.rules` (out of scope).
- Didn't investigate the new `App.test.tsx` stderr lines (see Risk). Fixing it would mean editing a test's mocks, which is a task nobody assigned.

## Risk
- 🚨 **`firestore.rules:18` still reads `allow read, write: if request.time < timestamp.date(2026, 9, 30);`** (I read it again this round). That date has passed, so a deployed copy **denies every read and write**. A person needs to fix this before the system goes live again.
- **New this round:** besides the usual memory-cache line, `App.test.tsx` stderr showed gRPC `Listen` and `Write` streams failing with `INVALID_ARGUMENT: Invalid resource field value in the request` (first run only; the post-docs re-run didn't show them). So the test actually opened a network connection to Firestore and sent requests that the server rejected. The tests stayed green. It confirms the known problem that `App.test.tsx` uses an unmocked Firestore. My guess is that the cause is the Firebase config moving into env (`17e8c2e` on `main`), but I didn't verify that. That test has also intermittently raised an `EnvironmentTeardownError`. If `npm test` exits non-zero with all 453 tests green, look there first.
- `main`'s `AUTOPILOT.md` is still the August version. Until one of these `auto/*` branches is merged, every round starts from bare `main` and has to carry again.
- Gaps pinned by tests and still unfixed:
  - no export
  - Happy-Hour, cash-close and passport not built
  - two-device write race (`idempotency E1`) open
  - PWA `icons: []`, so the app can't be installed
  - `rounded-xl` is rounder than `rounded-2xl`
  - HQ presence rows from two machines on one booth look identical
- Matching hashes prove the carried source is *unchanged*, not that it's *correct*.
