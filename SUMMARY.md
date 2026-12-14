# SUMMARY — round `auto/Booth_Management_6_7/2026-12-15_0023`

## What I did
- The prompt's `## Next task` was **empty**. The plan on the newest branch says what to do in that case: carry, verify, record, stop. I started no task.
- **Copied the whole tree** from the newest sibling branch, `_2026-12-15_0013` (`00ce7bc`), in commit `chore(autopilot): carry tree from _2026-12-15_0013 (00ce7bc)`. Without it this branch would be bare `main`, and its PR would propose deleting every audit test and doc.
- Added this round's entry to the top of the round log under `## Next task` in `AUTOPILOT.md`. I left the Next task instruction itself unchanged: all 20 criteria are ticked, and nothing is left that an agent can do unattended. A person has to choose what comes next.
- I changed nothing in `src/` and added no file to `docs/autopilot/`.

## Why
- Copying the whole tree with `git checkout 00ce7bc -- .` was safe:
  - `git merge-base HEAD 00ce7bc` returned HEAD (`735de75`), so the source is a strict descendant of this branch.
  - `git diff --name-status --diff-filter=D` from `_2026-12-15_0003` and from `_2026-12-14_0033` to `00ce7bc` both printed nothing, so the source dropped no file the earlier tips had. `_0003` → `_0013` differs only in `AUTOPILOT.md`/`SUMMARY.md`.
- `main` has commits the audit branches never saw: the photo booth "กำลังถ่าย / Now Shooting" label, and the PromptPay id and PIN moved to env. I checked the carry doesn't revert them. None of the files those commits touched (`labels.ts`, `pinStore.ts`, `appConfig.ts`, `.env.example`, tests, `setup.ts`) differ between `main` and the tip, except `DisplayScreen.tsx`. Its diff is only audit work: the `<En>` wrapper and the glow removed from the card. `main`'s `nowServingLabel` change is still there.

## Verification
- After the carry:
  - `HEAD:` = `bba1414` = `00ce7bc:`, so the whole tree is byte-identical to the source.
  - `HEAD:src` = `64301b9` and `HEAD:docs` = `ab2c756`, the same as recent rounds. `main:src` = `5b6b233`, a different value, which shows the check can tell trees apart.
  - Criteria in `AUTOPILOT.md`: anchored `^- \[x\]` = 20, and `^- \[ \]` matched nothing (0).
- `npm test -- --reporter=dot` (unpiped): **Test Files 59 passed (59) · Tests 453 passed (453)**, `TEST_OK`. stderr had only the usual `App.test.tsx` "Falling back to memory cache" line. No timeouts.
- `npm run build` (unpiped, run separately): `tsc -b` passed, 116 modules, PWA v1.3.0 generateSW with 5 entries, `BUILD_OK`. Output files: `index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`. All three content hashes match earlier rounds, so the production bytes are unchanged.
- Post-docs Verify re-run (after docs commit `da893e4`; unpiped, test and build run separately):
  - `npm test -- --reporter=dot` → **59 files · 453 tests passed, 0 errors**, `TEST_OK`. stderr had only the usual memory-cache line.
  - `npm run build` → `BUILD_OK`, and all three hashes match again (`index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`).

## What I did NOT do
- Did not start any task (rule 1; the plan also says to stop).
- Did not touch `firestore.rules` (out of scope).

## Risk
- 🚨 **`firestore.rules:18` still reads `allow read, write: if request.time < timestamp.date(2026, 9, 30);`** (I re-read it this round). That date has passed, so a deployed copy of these rules **denies every read and write**. A person needs to fix this before the system goes live again.
- `main`'s `AUTOPILOT.md` is still the August version. Until one of these `auto/*` branches is merged, every round starts from bare `main` and has to carry again. `main` has moved on without these branches (photo booth label, env move). So far nothing overlaps badly, but each new `main` commit raises the chance that a future carry quietly reverts it.
- Gaps that tests pin but nobody has fixed:
  - No export.
  - Happy-Hour, cash-close and passport are not built.
  - The two-device write race (`idempotency E1`) is still open.
  - The PWA has `icons: []`, so it can't be installed.
  - `rounded-xl` is rounder than `rounded-2xl`.
  - HQ presence rows from two machines on the same booth look identical.
- Known flakes:
  - Tests that spawn git sometimes time out at 5s.
  - `npm test` can exit non-zero with all 453 tests passing, because of an `EnvironmentTeardownError` from `App.test.tsx`.
  - **If CI is red, check for these two before calling it a regression.**
- Matching hashes prove the carried source is *unchanged*. They don't prove it is *correct*.
