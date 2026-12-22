# SUMMARY — round `auto/Booth_Management_6_7/2026-12-23_0023`

**No new work this round.** The project has no task an agent can pick up, and a person needs to choose what happens next (see Risk).

## What I did
- The prompt's `## Next task` was **empty**, and all 20 acceptance criteria are already ticked. For that case the plan on the newest branch says: carry, verify, record, stop. I didn't start a task.
- **Copied the whole tree** from the newest sibling branch, `_2026-12-23_0013` (`8a9a4e0`), in the commit `chore(autopilot): carry tree from _2026-12-23_0013 (8a9a4e0)`.
- Added this round's entry to the round log under `## Next task` in `AUTOPILOT.md`. The instruction itself is unchanged and still correct: wait for a person.
- Wrote no new code. Every `src/` change in this PR comes from earlier rounds.

## Why
- This branch was cut from bare `main`, which has none of the audit work. Without the carry, the branch would contradict its own plan, which says that work is here.
- Copying the whole tree was safe:
  - `git merge-base HEAD 8a9a4e0` returned HEAD (`735de75`), and `main` is still at that commit. `main`'s latest feature, the photo booth "Now Shooting" label, is still in `DisplayScreen.tsx`.
  - No file is missing compared with the two rounds before it (`0ecdd85`, `cce3c5c`). They differ only in `AUTOPILOT.md` and `SUMMARY.md`.

## Verification
- Right after the carry commit, `HEAD:` and `8a9a4e0:` were both `118aac7`, so the trees are byte-identical. `HEAD:src` = `64301b9` and `HEAD:docs` = `ab2c756`, the same as last round.
- Verify before the docs commit, run as two commands:
  - `npm test -- --reporter=dot`: **59 files passed, 453 tests passed**, `TEST_OK`, no `Errors` line. The only stderr was the usual `Falling back to memory cache` warning from `App.test.tsx`.
  - `npm run build`: `tsc -b` passed, 116 modules, PWA generateSW with 5 entries (849.13 KiB), `BUILD_OK`. The usual >500 kB chunk warning appeared.
  - Bundle hashes `index-bTUIGpdg.css`, `index-CyVIMiFT.js` and `workbox-9c191d2f.js` match last round's.
- Verify after the docs commit. I split the tests into two halves with `--shard=1/2` and `--shard=2/2` (`--maxWorkers=2` each), which together cover the whole suite:
  - Tests: 30 files / 220 passed and 29 files / 233 passed, which adds up to the same **59 files, 453 tests**.
  - Build: `BUILD_OK`, with the same three bundle hashes.
  - The only edit since that run fills in these results here and in `AUTOPILOT.md`.

## What I did NOT do
- I didn't pick a substitute task. Rules 1 and 5 forbid it, and the plan says stop.
- I didn't touch `firestore.rules`, which is out of scope.

## Risk
- 🚨 **The database rules in this repo have expired.** `firestore.rules:18` allows access only before 2026-09-30. If that is the deployed version, Firestore **denies every read and write** and the app can't work at an event. A person needs to set a new date and redeploy. I can't see which version is deployed.
- **This loop produces nothing new.** By the log's own count, this is the 392nd round in a row that only carried and verified. It continues until a person merges one of these branches and either writes a new `## Next task` or stops the runner.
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
- Matching hashes prove the carried source is unchanged. They don't prove it's correct.
