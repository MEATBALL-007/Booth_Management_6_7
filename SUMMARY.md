# SUMMARY — round `auto/Booth_Management_6_7/2026-12-12_0003`

## What I did
- The prompt's `## Next task` said to redo the **Undo** criterion. That text is stale: it comes from `main`'s August copy of `AUTOPILOT.md`, because the runner cuts every branch from bare `main`. On the newest branch all **20/20** criteria are already ticked (anchored count of ticked boxes = 20, unticked = 0). Under prompt rule 5 ("already done"), this round was carry → confirm → verify → record → stop.
- **Carried the whole tree** from the newest sibling branch, `_2026-12-10_0030` (`5813cf4`). Commit: `chore(autopilot): carry tree from _2026-12-10_0030 (5813cf4)`.
- **Checked the Undo fix in the carried code, not just its checkbox:**
  - `src/order/ordersRepo.ts:38` maps `undefined` → `deleteField()`.
  - `src/queue/queueActions.ts:36` has `cancel(reason)`.
  - `src/queue/queueActions.ts:58` has `orderSnapshot()`.
  - `src/screens/QueuePanel.tsx:69` calls `Q.cancel(reason)`.

  These match all three code steps the prompt asked for. The tests that prove them (`undoRoundTrip.audit.test.tsx` and `undoDeleteField.audit.test.ts`) are part of the 453 passing tests.
- Added this round's entry to the top of the round log under `## Next task` in `AUTOPILOT.md`. No changes to `src/` and no new file in `docs/autopilot/`.

## Why
- Doing the Undo work again would have rewritten finished, tested code just to look like progress. Rule 5 forbids that, and so does the plan's own instruction (the 2026-09-22_0133 lesson).
- **I did not change the Next task to "No-show", even though the prompt asked for that.** No-show is already ticked and has its own tests. The current Next task is correct as written: no work is left that an agent can do unattended, so a person has to pick what comes next. Pointing it at No-show would send the next round to redo finished work.
- Copying the whole tree with `git checkout 5813cf4 -- .` was safe:
  - `git merge-base HEAD 5813cf4` returned HEAD (`735de75`), so the source is a strict descendant of `main`.
  - `git diff --diff-filter=D --name-only HEAD 5813cf4` printed nothing, so the carry deleted no file.

## Verification
- After the carry:
  - `git diff --stat --cached 5813cf4` (before committing) printed nothing.
  - `HEAD:` = `d574146` = `5813cf4:`, so the whole tree is byte-identical to the source.
  - `HEAD:src` = `64301b9`, which is also the `src` hash of `_2026-12-10_0030`, `_0020` and `_0000` and of `_2026-12-09_0000`.
  - `HEAD:docs` = `ab2c756`. Control: `main:src` = `5b6b233`.
- `npm test -- --reporter=dot` (unpiped): **Test Files 59 passed (59) · Tests 453 passed (453)**, `TEST_OK`. stderr had only the usual `App.test.tsx` "Falling back to memory cache" line. No timeouts.
- `npm run build` (unpiped, run separately): `tsc -b` passed, 116 modules, PWA generateSW with 5 entries, `BUILD_OK`. Output files: `index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`. All three content hashes match the previous rounds, so the production bytes are unchanged.
- The post-docs Verify re-run is recorded on the last line of this file.

## What I did NOT do
- Did not redo Undo, and did not start No-show or any other work (rules 1 and 5).
- Did not touch `firestore.rules` (out of scope).

## Risk
- 🚨 **`firestore.rules:18` still reads `allow read, write: if request.time < timestamp.date(2026, 9, 30);`** (re-read this round). That date has passed, so a deployed copy of these rules **denies every read and write**. A person needs to fix this before the system is used live again.
- The runner keeps handing out the stale August task because `main`'s `AUTOPILOT.md` is never updated. That will continue until one of these `auto/*` branches is merged into `main`.
- Gaps that tests pin but that nobody has fixed:
  - no export
  - Happy-Hour, cash-close and passport are not built
  - two-device write race (`idempotency E1`)
  - the PWA has `icons: []`, so it can't be installed
  - `rounded-xl` is rounder than `rounded-2xl`
  - HQ presence rows can't be told apart
- Known flakes:
  - Tests that spawn git sometimes time out at 5s.
  - `npm test` can exit non-zero with all 453 tests passing, because of an `EnvironmentTeardownError` from `App.test.tsx`.
  - **If CI is red, check for these two before calling it a regression.**
- Matching hashes prove the carried source is *unchanged*, not that it is *correct*.

Post-docs Verify re-run (after docs commit `43876a4`, unpiped, test and build run separately): `npm test -- --reporter=dot` → **59 files · 453 tests passed, 0 errors**, `TEST_OK`. stderr had only the usual "Falling back to memory cache" line. `npm run build` → `BUILD_OK`, and all three hashes match again (`index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`).
