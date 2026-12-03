# SUMMARY — round `auto/Booth_Management_6_7/2026-12-03_0034`

## What I did
- The prompt's `## Next task` was **empty**. The plan's own Next task says no work is left that an agent can pick up unattended, so this round was carry → verify → record → stop. All **20/20** acceptance criteria are ticked (anchored `^- \[x\]` count = 20, unticked = 0).
- The runner cut this branch from bare `main` (`735de75`), so I **carried the whole tree** from the newest sibling branch, `_2026-12-03_0024` (`7bc8cfd`). Commit: `chore(autopilot): carry tree from _2026-12-03_0024 (7bc8cfd)`.
- Added this round's entry to the top of the round log under `## Next task` in `AUTOPILOT.md`. The instruction itself hasn't changed and is still correct: a person has to choose the next piece of work.
- No `src/` changes and no new `docs/autopilot/` file.

## Why
- Without the carry, this branch is identical to `main`, and its PR would propose a tree missing all 59 test files and the audit docs.
- Copying the whole tree with `git checkout 7bc8cfd -- .` was safe for three reasons:
  - `git merge-base HEAD 7bc8cfd` returned HEAD (`735de75`), so the carry only adds on top of `main`.
  - `git diff --diff-filter=D HEAD 7bc8cfd` printed nothing, so no file is dropped.
  - `7bc8cfd` differs from `57cf89b` (`_0014`) only in `AUTOPILOT.md` and `SUMMARY.md`, so this tree is one that earlier rounds already verified.
- `main`'s latest feature (photo booth "กำลังถ่าย / Now Shooting") survives the carry. The `DisplayScreen.tsx` diff from `main` to the source tip doesn't touch it.

## Verification
- Before the carry commit, `git diff --stat --cached 7bc8cfd` printed nothing.
- After the carry commit:
  - `HEAD:` = `95e6bf9` = `7bc8cfd:`, so the whole tree is byte-identical to the source.
  - `HEAD:src` = `64301b9` and `HEAD:docs` = `ab2c756`, both matching the recorded values. Control: `main:src` = `5b6b233`.
- `npm test -- --reporter=dot` (unpiped, first run): **Test Files 59 passed (59) · Tests 453 passed (453)**, `TEST_OK`, no timeouts.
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
- Tests that spawn git sometimes time out at 5s (P1, `roundedScale`, `pwa` I2). That didn't happen this round. If CI goes red, check for a timeout before calling it a regression.
- 🚨 **A new flake appeared this round: `npm test` can exit non-zero while every test passes.**
  - The first post-docs run printed **59 files · 453 tests passed** but also `Errors 1 error`, so it ended `TEST_FAIL`. The error was `EnvironmentTeardownError: [vitest-worker]: Closing rpc while "onUserConsoleLog" was pending`, attributed to `src/App.test.tsx`.
  - Cause: `App.test.tsx` is the one test file that boots **real Firestore**. On that run Firestore logged gRPC `INVALID_ARGUMENT` stream errors (no env config, so the request is invalid) *after* the worker started tearing down, and the run was slow (109s against 66s and 91s for the green runs).
  - The tree is the same in every run (only `AUTOPILOT.md`/`SUMMARY.md` changed between the green run and this one), and the immediate re-run was green. So I'm treating this as a host-timing flake, not a regression.
  - **If CI is red with all tests passing, look for this error first.** Fixing it would mean mocking Firestore in `App.test.tsx`. That is new work for a person to choose, and I did not do it.
- Matching hashes prove the carried source is *unchanged*, not that it is *correct*.

Post-docs Verify re-run (after docs commit `955db0a`, all unpiped, test and build as separate calls): `npm test -- --reporter=dot` run 1 → **59 files · 453 tests passed, but `Errors 1 error`** (`EnvironmentTeardownError` from `src/App.test.tsx`, see Risk) → `TEST_FAIL` · run 2 → **59 files · 453 tests passed, 0 errors** `TEST_OK` · `npm run build` → `BUILD_OK`, all three hashes match again (`index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`).
