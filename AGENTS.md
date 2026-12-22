# FaceForge - notes for agents

FaceForge turns photos into RaceMenu presets for Skyrim SE. One source tree: `app/` (version in the first
line of `app/VERSION.txt`). `app/src/FaceForge.Web` is the interface and the face maths (TypeScript),
`FaceForge.Core` reads the game and renders heads (.NET 10), `FaceForge.Desktop` is the window.

## Commands

```powershell
app\build.ps1            # the gate CI runs: frontend tests, web bundle, native checks, desktop build
app\package.ps1          # build.ps1, then the single-file EXE and the release ZIP
node app\qa\layout-qa.mjs    # window sizes; needs the bundle served on port 4173 (see .github/workflows/ci.yml)
node app\qa\browser-qa.mjs   # photo to preset in a real browser, same server
```

- One frontend test file: `pnpm exec vitest run src/domain/<name>.test.ts` in `app/src/FaceForge.Web`.
- `build.ps1` builds the web part in `%LOCALAPPDATA%\FaceForge\Build`, not in the source folder.
- Making a preset for someone: there is no command line. Drive the released EXE over its debugging port with
  the recipe in `app/qa/PACKAGED-APP-EXPORT.md`; synthetic mouse clicks do not reach the page.

## Rules

- Game `Data`, mod-manager folders and saves are read-only inputs.
- A slider the photo cannot measure stays neutral. Change a gain or a limit only on a measurement; reasons are
  in `DECISIONS.md`, numbers in `docs/RESEARCH.md`, evidence per release in `VALIDATION.md`.
- In-game likeness is unproven until a person has loaded a preset in RaceMenu. Never claim it.
- The interface must stay offline. Only vision refinement, after consent, uses the network.
- Commits and public text carry no personal names, machine paths or AI attribution.

## Release

1. Bump `app/VERSION.txt` and the files `build.ps1` names when they differ; add the entry to `CHANGELOG.txt`,
   the README's recent changes and `VALIDATION.md`.
2. `app\package.ps1`; run `app/qa/packaged-app-check.mjs` against the EXE; put the sizes and hashes it prints
   into README, `STATE.md` and `NEXUS-RELEASE.md`.
3. Push `main`, wait for CI and CodeQL on that commit, check alerts, tag `v<version>`, create the GitHub
   release with the EXE and the ZIP. Never move a tag or replace an asset. Nexus is the owner's upload.

## Records and lessons

`STATE.md` is current truth, `PLAN.md` the open rows, `QUALITY.md` the scored assessment. Before working, read
the open lessons (`lesson.py inbox face-forge`) and judge each on its merits: fix a defect with a test, apply
what holds, reject the rest with a reason, then close it with `lesson.py done`. What you learn about another
owner's tool, forge or skill goes to that owner with `lesson.py drop <owner>`.
