# SUMMARY — round `auto/Booth_Management_6_7/2026-12-16_0033`

## What I did
- The prompt's `## Next task` was **empty**. The plan on the newest branch says what to do in that case: carry, verify, record, stop. I didn't start a task.
- **Copied the whole tree** from the newest sibling branch, `_2026-12-16_0023` (`f7a526e`), in the commit `chore(autopilot): carry tree from _2026-12-16_0023 (f7a526e)`. Without the carry this branch is bare `main`, and its PR would propose deleting every audit test and doc.
- Added this round's entry to the top of the round log under `## Next task` in `AUTOPILOT.md`. I left the instruction itself alone: all 20 criteria are ticked and nothing is left that an agent can do unattended, so a person has to choose what comes next.
- Changed nothing in `src/` and added no file to `docs/autopilot/`.

## Why
- The whole-tree carry (`git checkout f7a526e -- .`) was safe for two reasons:
  - `git merge-base HEAD f7a526e` returned HEAD (`735de75`), so the source is a strict descendant of this branch.
  - `git diff --diff-filter=D --name-only HEAD f7a526e` printed nothing, so the carry deletes no files.
- `main` has its own commits the audit branches never saw (photo booth "กำลังถ่าย / Now Shooting"; PromptPay id and PIN moved to env). `git diff --name-only main HEAD` over the files those commits touched printed nothing: `labels.ts`, `DisplayScreen.test.tsx`, `domain/appConfig.ts`, `.env.example`, `src/dashboard`, `promptpay.test.ts`, `test/setup.ts`, `CONTINUE_HERE.md`. The one shared file, `DisplayScreen.tsx`, differs from `main` only by the audit work (`<En>` wrapper, glow removed from the callout card); `nowServingLabel` is still imported and used.

## Verification
- Tree hashes after the carry commit:
  - `HEAD:` = `8a46fb6` = `f7a526e:`, so the whole tree is byte-identical to the source.
  - `HEAD:src` = `64301b9` and `HEAD:docs` = `ab2c756`, the same as recent rounds (`main:src` = `5b6b233` is the control).
- Criteria in `AUTOPILOT.md` at HEAD: 20 ticked (`^- \[x\]`), 0 open (`^- \[ \]`).
- Before the docs commit, unpiped, as two separate commands:
  - `npm test -- --reporter=dot` → **Test Files 59 passed (59) · Tests 453 passed (453)**, `TEST_OK`, no timeouts. stderr had only the memory-cache line from `App.test.tsx`.
  - `npm run build` → `tsc -b` passed, 116 modules, PWA v1.3.0 generateSW with 5 entries, `BUILD_OK`.
  - Bundle hashes `index-bTUIGpdg.css`, `index-CyVIMiFT.js` and `workbox-9c191d2f.js` all match last round's.
- Post-docs Verify re-run, after docs commit `b44cbcf` (unpiped, test and build as separate commands):
  - `npm test -- --reporter=dot` → **59 files · 453 tests passed**, `TEST_OK`. stderr again had only the memory-cache line.
  - `npm run build` → `BUILD_OK`, and all three hashes match again (`index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`).

## What I did NOT do
- Didn't start a task. Rule 1 forbids it, and the plan says stop.
- Didn't touch `firestore.rules` (out of scope).

## Risk
- 🚨 **`firestore.rules:18` still reads `allow read, write: if request.time < timestamp.date(2026, 9, 30);`.** That date has passed, so a deployed copy **denies every read and write**. A person needs to fix this before the system goes live again.
- `App.test.tsx` uses an unmocked Firestore that can reach a real server. It intermittently prints a gRPC `INVALID_ARGUMENT` line and once caused an `EnvironmentTeardownError` (round `_2026-12-03`). It didn't appear this round. If `npm test` exits non-zero with all 453 tests green, look there first.
- `main`'s `AUTOPILOT.md` is still the August version. Until one of these `auto/*` branches is merged, every round starts from bare `main` and has to carry again, and each new commit on `main` makes it likelier that a carry quietly reverts something.
- Gaps pinned by tests and still unfixed: no export; Happy-Hour, cash-close and passport not built; two-device write race (`idempotency E1`) open; PWA `icons: []` (not installable); `rounded-xl` rounder than `rounded-2xl`; HQ presence rows from two machines on one booth look identical.
- Known flakes: git-spawning tests can time out at 5s, and `App.test.tsx` can raise a teardown error. **If CI is red, check these two before calling it a regression.**
- Matching hashes prove the carried source is *unchanged*, not that it's *correct*.
