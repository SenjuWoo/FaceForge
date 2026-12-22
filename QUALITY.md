# Quality assessment

How good the current version really is, scored from evidence. "Done" means the
tasks are finished; this file says whether the result is good. Re-assess after
every release or any change that touches what is scored here.

Version: 0.28.0
Commit: 7410669c6723
Date: 2026-12-22
Assessor: owner session; scores from the build gate on .NET 10 and the recorded 0.25.0 to 0.27.0 measurements
Verdict: prototype
Bar: a likeness preset made by hand in RaceMenu by an experienced author

| Dimension | Score | Evidence |
|---|---|---|
| Face measurement (front photo) | 3 | run (recorded): dense fit skill +0.41 on 30 synthetic cases against the real renderer (0 = neutral face, 1 = exact); real photos have no ground truth |
| Angle photos | 3 | run (0.27.0): 32.8 degrees read at a true 35 on renders; no angle photos of a person |
| In-game likeness | 2 | file: PLAN.md: no preset has been loaded in RaceMenu and judged by a person |
| Head parts, colours, preset format | 4 | run (0.27.0): the released EXE exported a pack with four real head parts and 1,793 sculpt deltas from an installed load order |
| Robustness and privacy | 4 | cmd: app\build.ps1 on .NET 10: 162 frontend tests, 147 native assertions, 0 warnings; run: the built (unpackaged) app on a real install analysed a photo and refused outside requests and navigation (packaged-app-check.mjs) |
| Agent surface | 2 | file: app/qa/PACKAGED-APP-EXPORT.md: no command line; an agent has to drive the window over the debugging port |
| Packaging | 3 | run (0.27.0): the download was checked end to end; 0.28.0 is not packaged |

Scores: 1 broken, 2 works in part, 3 works with clear gaps, 4 good with small
gaps, 5 matches the bar. A 4 or 5 needs evidence from running, seeing or
comparing the result, not from reading the code. The verdict can be no better
than the lowest score allows.

## Weakest points
- The result in the game is unproven.
- No command line: slow and awkward for an agent.

## Not checked
- The packaged 0.28.0 EXE, anything in game.

## Next to raise the score
- Load one preset in RaceMenu (PLAN, first owner row), then the command-line mode.
