# SUMMARY — round `auto/Booth_Management_6_7/2026-12-16_0023`

## What I did
- The prompt's `## Next task` was **empty**. The plan on the newest branch says what to do then: carry, verify, record, stop. I didn't start a task.
- **Copied the whole tree** from the newest sibling branch, `_2026-12-16_0013` (`837fa4a`), in the commit `chore(autopilot): carry tree from _2026-12-16_0013 (837fa4a)`. Without the carry, this branch is bare `main`, and its PR would propose deleting every audit test and doc.
- Added this round's entry to the top of the round log under `## Next task` in `AUTOPILOT.md`. I left the instruction itself alone. All 20 criteria are ticked, and nothing is left that an agent can do unattended, so a person has to choose what comes next.
- I changed nothing in `src/` and added no file to `docs/autopilot/`.

## Why
- The whole-tree carry (`git checkout 837fa4a -- .`) was safe for two reasons:
  - `git merge-base HEAD 837fa4a` returned HEAD (`735de75`), so the source is a strict descendant of this branch.
  - `git diff --name-status --diff-filter=DR 735de75 837fa4a` printed nothing, so the carry deletes and renames no files.
- `main` has its own commits that the audit branches never saw: the photo booth "กำลังถ่าย / Now Shooting" change, and the PromptPay id and PIN moved to env. `git diff --stat main HEAD` printed nothing for the files those commits touched, so the carry doesn't revert them. The files checked were `src/i18n/labels.ts`, `src/screens/DisplayScreen.test.tsx`, `src/domain/appConfig.ts` and its test, `.env.example`, `src/dashboard` and `CONTINUE_HERE.md`.

## Verification
- Tree hashes after the carry:
  - `HEAD:` = `8d57eb4` = `837fa4a:`, so the tree is byte-identical to the source.
  - `HEAD:src` = `64301b9` and `HEAD:docs` = `ab2c756`, the same as recent rounds.
- Criteria in `AUTOPILOT.md` at HEAD: 20 ticked (`^- \[x\]`), 0 open (`^- \[ \]`).
- Before the docs commit, run unpiped:
  - `npm test -- --reporter=dot` → **Test Files 59 passed (59) · Tests 453 passed (453)**, `TEST_OK`, no timeouts.
  - `npm run build` (a separate command) → `tsc -b` passed, 116 modules, PWA v1.3.0 generateSW with 5 entries, `BUILD_OK`.
  - Bundle hashes `index-bTUIGpdg.css`, `index-CyVIMiFT.js` and `workbox-9c191d2f.js` all match last round's.
- Post-docs Verify re-run, after docs commit `cd725a8` (unpiped, test and build as separate commands):
  - `npm test -- --reporter=dot` → **59 files · 453 tests passed**, `TEST_OK`. stderr had only the memory-cache line; the gRPC line below did **not** recur.
  - `npm run build` → `BUILD_OK`, and all three hashes match again (`index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`).

## What I did NOT do
- Didn't start a task. Rule 1 forbids it, and the plan says stop.
- Didn't touch `firestore.rules` (out of scope).

## Risk
- 🚨 **`firestore.rules:18` still reads `allow read, write: if request.time < timestamp.date(2026, 9, 30);`.** That date has passed, so a deployed copy **denies every read and write**. A person needs to fix this before the system goes live again.
- **Intermittent stderr line, seen on 1 of 2 runs.** On the first run only, besides the usual memory-cache line, `App.test.tsx` printed `GrpcConnection RPC 'Listen' stream … Code: 3 INVALID_ARGUMENT: Invalid resource field value`.
  - This isn't new. The same line was logged in round `_2026-12-03` and caused the `EnvironmentTeardownError` flake then. The previous round's run just didn't print it.
  - The cause: that test's unmocked Firestore talks to a real server. This time it didn't fail the run (36s, a fast run).
  - If `npm test` exits non-zero with all 453 tests green, look here first. The real fix is to mock Firestore in `App.test.tsx`, and a person has to choose that task.
- `main`'s `AUTOPILOT.md` is still the August version. Until one of these `auto/*` branches is merged, every round starts from bare `main` and has to carry again, and each new commit on `main` makes it likelier that a carry quietly reverts something.
- These gaps are pinned by tests and still unfixed:
  - There's no export.
  - Happy-Hour, cash-close and passport aren't built.
  - The race when two devices write at once (`idempotency E1`) is still open.
  - The PWA has `icons: []`, so it can't be installed.
  - `rounded-xl` is rounder than `rounded-2xl`.
  - HQ presence rows from two machines on the same booth look identical.
- Known flakes: tests that spawn git can time out at 5s, and `App.test.tsx` can raise a teardown error. **If CI is red, check for these two before calling it a regression.**
- Matching hashes prove the carried source is *unchanged*. They don't prove it's *correct*.
