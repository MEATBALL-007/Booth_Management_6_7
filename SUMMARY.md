# SUMMARY — round `auto/Booth_Management_6_7/2026-12-15_0033`

## What I did
- The prompt's `## Next task` was **empty**. The plan on the newest branch covers that case: carry, verify, record, stop. I didn't start a task.
- **Copied the whole tree** from the newest sibling branch, `_2026-12-15_0023` (`c8df942`), in the commit `chore(autopilot): carry tree from _2026-12-15_0023 (c8df942)`. Without the carry, this branch would be bare `main`, and its PR would propose deleting every audit test and doc.
- Added this round's entry to the top of the round log under `## Next task` in `AUTOPILOT.md`. I left the Next task instruction itself unchanged. All 20 criteria are ticked, and nothing is left that an agent can do unattended, so a person has to choose what comes next.
- I changed nothing in `src/` and added no file to `docs/autopilot/`.

## Why
- Copying the whole tree with `git checkout c8df942 -- .` was safe:
  - `git merge-base HEAD c8df942` returned HEAD (`735de75`), so the source is a strict descendant of this branch.
  - `git diff --name-status --diff-filter=D HEAD c8df942` printed nothing, so the carry deletes no file.
- `main` has commits the audit branches never saw: the photo booth "กำลังถ่าย / Now Shooting" label, and the PromptPay id and PIN moved to env. I checked that the carry doesn't revert them:
  - None of the files those commits touched (`labels.ts`, `DisplayScreen.test.tsx`, `.env.example`, `src/dashboard/*`, `appConfig.ts`, `promptpay.test.ts`, `setup.ts`, `CONTINUE_HERE.md`) differ between `main` and the tip.
  - The exception is `DisplayScreen.tsx`. Its diff is only audit work, and the `nowServingLabel` import from `main` shows up in the diff as an unchanged context line.

## Verification
- After the carry:
  - `HEAD:` = `464b282` = `c8df942:`, so the whole tree is byte-identical to the source.
  - `HEAD:src` = `64301b9` and `HEAD:docs` = `ab2c756`, the same as recent rounds.
  - `src` is also `64301b9` on `_2026-12-15_0003`, `_0013`, `_0023` and `_2026-12-14_0033`.
  - `main:src` = `5b6b233` is the control. It differs, which shows the hash check can tell trees apart.
  - Criteria in `AUTOPILOT.md`: 20 ticked, 0 open.
- `npm test -- --reporter=dot` (unpiped): **Test Files 59 passed (59) · Tests 453 passed (453)**, `TEST_OK`. stderr had only the usual `App.test.tsx` "Falling back to memory cache" line. No timeouts.
- `npm run build` (unpiped, run separately): `tsc -b` passed, 116 modules, PWA v1.3.0 generateSW with 5 entries, `BUILD_OK`.
  - Output files: `index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`. All three content hashes match earlier rounds.
- Post-docs Verify re-run (after docs commit `e4e131b`; unpiped, test and build run separately):
  - `npm test -- --reporter=dot` → **59 files · 453 tests passed, 0 errors**, `TEST_OK`. stderr had only the usual memory-cache line.
  - `npm run build` → `BUILD_OK`, and all three hashes match again (`index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`).

## What I did NOT do
- Didn't start any task (rule 1; the plan also says to stop).
- Didn't touch `firestore.rules` (out of scope).

## Risk
- 🚨 **`firestore.rules:18` still reads `allow read, write: if request.time < timestamp.date(2026, 9, 30);`**, which I re-read this round. That date has passed, so a deployed copy of these rules **denies every read and write**. A person needs to fix this before the system goes live again.
- `main`'s `AUTOPILOT.md` is still the August version. Until one of these `auto/*` branches is merged, every round starts from bare `main` and has to carry again. Each new commit on `main` raises the chance that a future carry quietly reverts it.
- These gaps are pinned by tests, and nobody has fixed them:
  - There's no export.
  - Happy-Hour, cash-close and passport aren't built.
  - The race when two devices write at once (`idempotency E1`) is still open.
  - The PWA has `icons: []`, so it can't be installed.
  - `rounded-xl` is rounder than `rounded-2xl`.
  - HQ presence rows from two machines on the same booth look identical.
- Known flakes:
  - Tests that spawn git sometimes time out at 5s.
  - `npm test` can exit non-zero even with all 453 tests passing, because of an `EnvironmentTeardownError` from `App.test.tsx`.
  - **If CI is red, check for these two before calling it a regression.**
- Matching hashes prove the carried source is *unchanged*. They don't prove it's *correct*.
