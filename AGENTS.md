# FaceForge - notes for agents

FaceForge turns photos into RaceMenu presets for Skyrim SE. The active source is the snapshot
folder named in `CURRENT.txt`; its `build.ps1` is the build and test gate CI runs. Progress is in
`STATE.md`, the plan in `PLAN.md`, reasons in `DECISIONS.md`, ownership in
`WORKSPACE_OWNERSHIP.md`.

## Lessons

Before working, read the open lessons (`lesson.py inbox face-forge`) and judge each on its merits:
fix a defect with a test, apply what holds, reject the rest with a reason, then close it with
`lesson.py done`. What you learn about another owner's tool, forge or skill that the next agent
should not have to rediscover goes to that owner with `lesson.py drop <owner>`.
