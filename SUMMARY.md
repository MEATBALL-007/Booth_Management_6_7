# SUMMARY — round `auto/Booth_Management_6_7/2026-12-19_0018`

## What I did
- The prompt's `## Next task` was **empty**. For that case the plan on the newest branch says: carry, verify, record, stop. I didn't start a task.
- **Copied the whole tree** from the newest sibling branch, `_2026-12-19_0008` (`c3d84ea`), in the commit `chore(autopilot): carry tree from _2026-12-19_0008 (c3d84ea)`. Without the carry this branch is bare `main`, and its PR would propose deleting every audit test and doc.
- Added this round's entry to the top of the round log under `## Next task` in `AUTOPILOT.md`. I left the instruction itself alone: all 20 criteria are ticked and nothing more can be done unattended, so a person has to choose the next step.
- Changed nothing in `src/` and added no file to `docs/autopilot/`.

## Why
- The whole-tree carry (`git checkout c3d84ea -- .`) was safe for two reasons:
  - `git merge-base HEAD c3d84ea` returned HEAD (`735de75`), so the source descends from this branch and already contains everything on `main`.
  - `git diff --name-status --diff-filter=D HEAD c3d84ea` printed nothing, so the carry deletes no file.
- `c3d84ea` differs from the previous tip `_2026-12-18_0033` (`f38fc2b`) only in `AUTOPILOT.md` and `SUMMARY.md`, so no source changed between those rounds.
- `main` is still `735de75`. Of the files touched by `main`'s last five commits, the only one the carry changes is `src/screens/DisplayScreen.tsx`. I read that diff: it holds only audit work (`<En>`, `สด · LIVE`, the card glow removed), and `nowServingLabel` is still imported and used. The rest (`labels.ts`, `DisplayScreen.test.tsx`, `CONTINUE_HERE.md`, `.env.example`, `src/dashboard/*`, `appConfig*`, `promptpay.test.ts`, `test/setup.ts`) show an empty `diff --stat`.

## Verification
- Tree hashes after the carry commit:
  - `HEAD:` = `725ec1d` = `c3d84ea:`, so the whole tree is byte-identical to the source.
  - `HEAD:src` = `64301b9` and `HEAD:docs` = `ab2c756`, the same as recent rounds. Control: `main:src` = `5b6b233`.
- Anchored tick count in `AUTOPILOT.md`: 20 ticked, 0 open.
- Before the docs commit, unpiped, as two separate commands:
  - `npm test -- --reporter=dot` → **Test Files 59 passed (59) · Tests 453 passed (453)**, `TEST_OK`, no timeouts. stderr had only the memory-cache line from `App.test.tsx`.
  - `npm run build` → `tsc -b` passed, 116 modules, PWA v1.3.0 generateSW with 5 entries (849.13 KiB), `BUILD_OK`.
  - Bundle hashes `index-bTUIGpdg.css`, `index-CyVIMiFT.js` and `workbox-9c191d2f.js` all match last round's.
- Post-docs Verify re-run, after docs commit `a08417e` (unpiped, test and build as separate commands):
  - `npm test -- --reporter=dot` → **59 files · 453 tests passed**, `TEST_OK`. stderr again had only the memory-cache line.
  - `npm run build` → `BUILD_OK`, and all three hashes match again (`index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`).

## What I did NOT do
- Didn't start a task. Rule 1 forbids it, and the plan says stop.
- Didn't touch `firestore.rules` (out of scope).

## Risk
- 🚨 **`firestore.rules:18` still reads `allow read, write: if request.time < timestamp.date(2026, 9, 30);`** (I read it again this round). That date has passed, so a deployed copy **denies every read and write**. A person needs to fix this before the system goes live again.
- `App.test.tsx` uses an unmocked Firestore that can reach a real server. It has intermittently caused an `EnvironmentTeardownError`. It didn't appear this round. If `npm test` exits non-zero with all 453 tests green, look there first.
- `main`'s `AUTOPILOT.md` is still the August version. Until one of these `auto/*` branches is merged, every round starts from bare `main` and has to carry again, and each new commit on `main` makes it likelier that a carry quietly reverts something.
- Gaps pinned by tests and still unfixed:
  - no export
  - Happy-Hour, cash-close and passport not built
  - two-device write race (`idempotency E1`) open
  - PWA `icons: []`, so the app can't be installed
  - `rounded-xl` is rounder than `rounded-2xl`
  - HQ presence rows from two machines on one booth look identical
- Known flakes: git-spawning tests can time out at 5s, and `App.test.tsx` can raise a teardown error. **If CI is red, check these two before calling it a regression.**
- Matching hashes prove the carried source is *unchanged*, not that it's *correct*.
