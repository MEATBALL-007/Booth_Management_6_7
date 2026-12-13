# SUMMARY — round `auto/Booth_Management_6_7/2026-12-13_0033`

## What I did
- The prompt's `## Next task` was **empty**. The plan on the newest branch says what to do in that case: carry, verify, record, stop. I started no task.
- **Copied the whole tree** from the newest sibling branch, `_2026-12-13_0023` (`0599b6a`), in commit `chore(autopilot): carry tree from _2026-12-13_0023 (0599b6a)`. Without this, the branch would be bare `main`, and its PR would propose deleting all the audit tests and docs.
- Added this round's entry to the top of the round log under `## Next task` in `AUTOPILOT.md`. The Next task itself is unchanged: no work is left that an agent can do unattended, and a person has to choose what comes next.
- I changed nothing in `src/` and added no file to `docs/autopilot/`.

## Why
- Copying the whole tree with `git checkout 0599b6a -- .` was safe:
  - `git merge-base HEAD 0599b6a` returned HEAD (`735de75`), so the source is a strict descendant of this branch.
  - `git diff --diff-filter=D --name-only HEAD 0599b6a` printed nothing, so the carry deletes no file.
  - `90205ec` (`_2026-12-13_0013`) → `0599b6a` differs only in `AUTOPILOT.md` and `SUMMARY.md`, so the source added only docs on top of the previously verified tree.

## Verification
- After the carry:
  - `git diff --stat --cached 0599b6a` (before committing) printed nothing.
  - `HEAD:` = `32fc8c3` = `0599b6a:`, so the whole tree is byte-identical to the source.
  - `HEAD:src` = `64301b9` and `HEAD:docs` = `ab2c756`, the same as the last several rounds.
  - Criteria in `AUTOPILOT.md`: anchored `^- \[x\]` = 20, `^- \[ \]` = 0.
- `npm test -- --reporter=dot` (unpiped): **Test Files 59 passed (59) · Tests 453 passed (453)**, `TEST_OK`. stderr had only the usual `App.test.tsx` "Falling back to memory cache" line. No timeouts.
- `npm run build` (unpiped, run separately): `tsc -b` passed, 116 modules, PWA v1.3.0 generateSW with 5 entries, `BUILD_OK`. Output files: `index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`. All three content hashes match the previous rounds, so the production bytes are unchanged.
- Post-docs Verify re-run (after docs commit `613c526`, unpiped, test and build run separately): `npm test -- --reporter=dot` → **59 files · 453 tests passed, 0 errors**, `TEST_OK`. `npm run build` → `BUILD_OK`, and all three hashes match again (`index-bTUIGpdg.css` · `index-CyVIMiFT.js` · `workbox-9c191d2f.js`).
  - This run's stderr had one extra line the first run didn't: `App.test.tsx > dashboard mode shows the PIN gate` logged `GrpcConnection RPC 'Listen' stream … INVALID_ARGUMENT: Invalid resource field value`. That's `App.test.tsx` reaching real Firestore (a known pattern, see Risk) with no project config. It caused no failure and no `Errors` line, but it shows the test talks to the network.

## What I did NOT do
- Did not start any task (rule 1, and the plan says to stop).
- Did not touch `firestore.rules` (out of scope).

## Risk
- 🚨 **`firestore.rules:18` still reads `allow read, write: if request.time < timestamp.date(2026, 9, 30);`** (re-read this round). That date has passed, so a deployed copy of these rules **denies every read and write**. A person needs to fix this before the system is used live again.
- `main`'s `AUTOPILOT.md` is still the August version. Until one of these `auto/*` branches is merged, every round starts from bare `main` and has to carry again.
- Gaps that tests pin but nobody has fixed:
  - No export.
  - Happy-Hour, cash-close and passport are not built.
  - The two-device write race (`idempotency E1`) is still open.
  - The PWA has `icons: []`, so it can't be installed.
  - `rounded-xl` is rounder than `rounded-2xl`.
  - HQ presence rows from two machines on the same booth look identical.
- Known flakes: tests that spawn git sometimes time out at 5s, and `npm test` can exit non-zero with all 453 tests passing because of an `EnvironmentTeardownError` from `App.test.tsx`. **If CI is red, check for these two before calling it a regression.**
- Matching hashes prove the carried source is *unchanged*. They don't prove it is *correct*.
