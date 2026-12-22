# SUMMARY — round `auto/Booth_Management_6_7/2026-12-23_0033`

**No feature work this round, but I found a likely reason why every round gets an empty task, and corrected the plan file for it.** The project still needs a person to choose what happens next (see Risk).

## What I did
- The prompt's `## Next task` was **empty** and all 20 acceptance criteria are already ticked, so I followed the plan: carry, verify, record, stop.
- **Copied the whole tree** from the newest sibling branch, `_2026-12-23_0023` (`2a55ac6`), unchanged.
- **Fixed the heading in `AUTOPILOT.md`** from `## Next task — do ONLY this` back to `## Next task`, which is what `main` uses.
- **Moved the round log out of the Next task section** into a new `## Round log` section. No log entry was removed.
- Wrote no new code. Every `src/` change in this PR comes from earlier rounds.

## Why
- **Carry:** this branch was cut from bare `main`, which has none of the audit work.
- **Heading:** the suffix looks like part of the runner's prompt template that an agent copied into the file on 2026-08-15 (`09978c8`). The evidence that it matters:
  - The prompt shows this file's other sections in full. Only Next task is blank, and it was the section whose heading had been changed.
  - On 2026-08-15 at 00:40, `11e0ae1` had a fully written task under the suffixed heading. My notes from the 00:42 round say its prompt arrived with an empty task.
- **Log:** about 5,700 lines of round log sat under the same heading. If the heading fix works, all of that could have gone into the next prompt.

## Verification
- Right after the carry commit, `HEAD:` and `2a55ac6:` were both `3377a51`, so the trees are byte-identical. `HEAD:src` = `64301b9` and `HEAD:docs` = `ab2c756`, the same as last round.
- Before the docs commit:
  - `npm test -- --reporter=dot`: **59 files passed, 453 tests passed**, no `Errors` line.
  - `npm run build`: `tsc -b` passed, 116 modules, PWA generateSW with 5 entries. The usual >500 kB chunk warning appeared.
  - Bundle hashes `index-bTUIGpdg.css`, `index-CyVIMiFT.js` and `workbox-9c191d2f.js` match last round's.
- After the docs commit, the tests ran twice **with different results**:
  - **First run, in two shards: 5 of 453 tests failed**, all with `Test timed out in 5000ms`. They were `idempotency` B6, `reannounce` B1, one in `QueuePanel.test.tsx` and two in `OrderStation.test.tsx`.
  - Just after that run, the 4-core machine measured 82–98% busy with none of my commands running. `src/` was still `64301b9`, the same code that had passed minutes earlier.
  - **Second run, in three shards with the same 5-second limit: all passed.** 117 + 173 + 163 = **453 tests in 59 files**.
  - `npm run build`: passed, with the same three bundle hashes.
- The only edits since the second run fill in these results here and in `AUTOPILOT.md`.

## What I did NOT do
- **I didn't confirm the heading theory.** The runner's code is outside the repo and listing that folder was blocked. The next prompt will show it: if the 🛑 text appears under Next task, the theory was right.
- I didn't pick a substitute task. Rules 1 and 5 forbid it.
- I didn't touch `firestore.rules`, which is out of scope.

## Risk
- 🚨 **The database rules in this repo have expired.** `firestore.rules` allows access only before 2026-09-30. If that is the deployed version, Firestore **denies every read and write** and the app can't work at an event. A person needs to set a new date and redeploy. I can't see which version is deployed.
- **The heading fix may change what the runner does.** The next prompt may contain the short "no task, wait for a person" text instead of a blank. It won't stop the rounds by itself.
- **The runner's own Verify could fail on a busy machine.** If the failures are all `Test timed out in 5000ms`, re-run before suspecting the code. I think load caused mine, but I couldn't see which process was using the CPU.
- **This loop produces almost nothing new.** By the log's own count, this is the 393rd carry-and-verify round in a row. To end it, merge one of these branches, then write a new `## Next task` or stop the runner.
- **This PR does change production code**, all from earlier rounds: `ordersRepo.ts`, `queueActions.ts`, `QueuePanel.tsx`, `DisplayScreen.tsx`, `ui/Button.tsx` and `tailwind.config.js`. Review those before merging.
- **A ticked box doesn't always mean the feature exists.** Some criteria were closed as recorded gaps, and tests pin these as still missing or unfixed:
  - Happy-Hour pricing, cash close and passport aren't built.
  - The donation thermometer has a number but no bar.
  - There's no export.
  - Two devices can still write the same order at once (`idempotency E1`).
  - The PWA has `icons: []`, so it can't be installed properly.
  - `rounded-xl` is rounder than `rounded-2xl`.
  - Two HQ machines on the same booth look identical in the presence list.
- `App.test.tsx` uses real, unmocked Firestore. In earlier rounds it sometimes made `npm test` fail with all 453 tests green. If that happens, read the `Errors` line first.
