# FaceForge state

## 2026-12-18 (companion manifest, lesson inbox; no release)

Added `uabs-companion.json` (schema 1, id `face-forge`): its entry is the starter bundle's registry
row for this id, unchanged, so lessons and field reports for `face-forge` resolve to this checkout
instead of the installed runtime. `lesson-inbox/` is created locally and gitignored (`/lesson-inbox/`).
Not in the snapshot or the EXE; the v0.27.0 assets are unchanged.

## 2026-12-18 (Dependabot 28-31 merged, stale snapshot zips removed; no release)

Dev dependencies of the 0.27.0 snapshot (`src/FaceForge.Web`): PR 28 playwright 1.65.0 -> 1.65.1,
PR 29 @types/react 19.3.0 -> 19.3.3, PR 30 vitest 5.1.0 -> 5.1.2, PR 31 vite 8.3.8 -> 8.4.0, each
squash-merged after `Build + run core tests (latest snapshot)` (runs the snapshot's `build.ps1`) and
`Browser QA` passed on its head (31 after a Dependabot rebase onto the other three): `0037e50`,
`681c881`, `56301f5`, `2499410`. All four are build and test tooling only; the v0.27.0 EXE and ZIP
are unchanged and main stays ahead of them by dev-tool updates only, as after 0.26.0/0.27.0.

Removed five untracked `FaceForge 0.23.0`..`0.24.1 .snapshot.zip` files from the repository root:
each held exactly the files of its snapshot folder at `19750f0^` (byte-identical, compared file by
file), each version has its tag (`v0.23.0`..`v0.24.1`), and no doc or script referenced them.

## 2026-12-18 (agent notes, no code change)

Added a root `AGENTS.md` (where things are, and the Lessons rule: read the open lessons first; hand
what you learn about another owner's work to that owner). It is not in the snapshot or the EXE, so
the v0.27.0 assets are unchanged.

Four critical Dependabot alerts (dev-only `vite`, opened 2026-12-17) sat on the archived snapshots:
0.24.3 fixed by merging Dependabot PR 32 (vite 8.3.7), 0.24.2 by bumping vite 8.1.6 -> 8.1.7 with
`pnpm install --lockfile-only`. The 0.27.0 snapshot and the released assets are not affected.
Dependabot PRs 28-31 (0.27.0 dev dependencies) are still open.

## 2026-11-26 (README presentation pass, no code change)

README rebuilt to the fleet presentation layout with proof from real runs: `docs/presentation/`
hero + social preview (kit cover), `app-packaged-fit.png` (released 0.27.0 EXE, hash checked, driven over
the WebView2 debugging port: generated face, male Nord, dense fit 1.5% of eye distance, network probes
refused), `screenshot-proof.png` (`qa/synthetic-face-proof.mjs`: 64 EFM sliders written, 60 moved, 0
outbound requests) and `screenshot-tests.png` (162 tests, 147 assertions). The public images use the
generated `qa/synthetic-face-seed4243.png` (provenance `qa/SYNTHETIC-FACE.md`), not the unrecorded
portrait; `docs/images/app-hero.png` removed from the index and gitignored (local file kept).
Corrected "last full release is v0.24.3" in README and VALIDATION. Baseline before the pass: `build.ps1`
green (162 tests, 147 assertions, 0 warnings); 0 open alerts, 0 open PRs.
Social preview: upload `docs/presentation/social-preview.png` by hand (Settings > General).

## 2026-11-14 (after the 0.27.0 release)

Dependabot PRs 27 (`@mediapipe/tasks-vision` 1.2.2 -> 1.2.3) and 26 (`vite` 8.3.7 -> 8.3.8, dev)
merged as `585e9f3` and `49e3986` after CI passed on each. MediaPipe 1.2.3 ships a different WASM
runtime (about 62 KB larger), so it was compared with 1.2.2 through the app's own path on 12 images
(five real photos, synthetic portrait and four degraded copies, two angled head renders): landmarks,
generated sliders, quality score and measured turn all identical (0.0 difference). CI and CodeQL
green on `49e3986`, 0 open alerts, 0 open PRs; local `build.ps1` passed (162 tests, 147 assertions,
0 warnings). Main is ahead of the v0.27.0 assets by these two updates only; results are identical.

## 2026-11-14 (multi-view and quality, 0.27.0)

Goal: make Guided multi-view and the quality score work (user report), audit and upgrade, release.
Done; GitHub `v0.27.0` (Latest). Snapshot `FaceForge 0.27.0/`; `FaceForge 0.26.0/` restored to its
released state (the work was started there and moved).

Root causes (VALIDATION 0.27.0 has the numbers): side views judged by a nose-offset fraction whose
window was ~2-15 degrees; side sign inverted against the renderer; quality from a 128 px thumbnail of
the whole frame; front pose from the same noisy offset; quality pixels and landmarks from different
frames; fixed 30-degree angle renders. New: `scoreFaceQuality`/`blurEffect`, degree-based
`assessView`, `renderYawFor`, `VERTICAL_MEASUREMENTS`, `WebBundleCache.PruneStale`.
Removed: the automatic profile nose pass (round trip could not recover a known nose).

Artifacts: EXE 125,445,990 bytes `38967EDE43524C88683F70C8559A92AFDB8F049680B59C3A0F2FC495514E51C1`; ZIP 118,566,624 bytes `8172DC6000F2A3556011AC3F8854A0D191C5B6CA7A4A220A2DD3D9870F35DDA3`.
Nexus kit: NEXUS-RELEASE.md; media in NEXUS-UPLOAD/media-0.27.0/ (local only).

Open: RaceMenu load of a 0.27.0 preset; real-person angle photos for a final acceptance check of the
turn limits; Vortex/direct plugins.txt filtering (unchanged).

## 2026-11-13 (after the 0.26.0 release)

Dependabot PR 25 (vitest 5.0.5 -> 5.1.0, dev dependency) merged as `e459022` after CI passed on its
head; CI and CodeQL green on main, 0 open alerts, 0 open PRs, 148 frontend tests pass locally. The
test runner is not in the EXE, so the released v0.26.0 assets are unchanged and still match main's
shipped code.

## 2026-11-13 (audit, 0.26.0)

Goal: finish the audit (the files beta.3 listed as not read line by line), fix, optimise, release
0.26.0 and prepare the Nexus upload. Done; GitHub release `v0.26.0`, full release and Latest (first published as pre-release, promoted the same day at the operator's request).

Snapshot `FaceForge 0.26.0/` copied from the tracked files of 0.25.0 (which stays as beta.4, last
known good). CURRENT.txt and Dependabot point at 0.26.0; CI picks the newest snapshot by itself.

Read line by line: faceAnalysis.ts, sourceCorrection.ts, multiView.ts, occlusion.ts, imageStyle.ts,
headPartPreferences.ts, hphCalibration.ts, sliderCatalog.ts, fit.ts 380-776, OutputPanel, MatchPanel
(sources), App slider handling. AboutModal/SourcePanel by search only (text and file inputs).

Fixed (CHANGELOG 0.26.0 has the detail): style factor direction and cue scale; feature-label cut-offs;
child head parts offered; appearance list cut before preference sort; window scroll from an unpositioned
hidden checkbox; ratio-fit stage prefixes (EFM_Oral case, EFM_EYE, cheek shape, duplicate brow angle);
loose morph precedence over archives; angle photo URL leak; stale no-SIMD WASM in the bundle; BSA
decompress cap; real names in comments. Optimised: per-index mesh cache (`HeadRenderer.MeshCache`,
ConditionalWeakTable on ResolvedDataView). Version single-sourced (`AppVersion`, `__APP_VERSION__`,
build.ps1 gate).

Verified by running: VALIDATION.md 0.26.0 entry. Artifacts: EXE 125,436,817 bytes `55EE7F6EA8CB2735098AB2875000BAD934016D5B353E03FAB84B24CA2A7E83FC`;
ZIP 118,563,185 bytes `1F4A420CA030ED2E73E9EF2AC5EDAB433260D6D5AB495B2FFD3E414F14A50D62`.

Nexus kit: NEXUS-RELEASE.md (index), NEXUS-UPLOAD/ (paste, BBCode description, changelog lines, media
plan, media-0.26.0/ screenshots from the packaged EXE; screenshots are local only, not in git).

Open:
- RaceMenu load of a 0.26.0 preset (qa/RACEMENU-CHECKLIST-0.26.0.md); still unproven in game.
- The README inside the v0.26.0 ZIP still says "marked as a pre-release". The assets and tag were left
  untouched (published bytes); the source README is fixed and ships corrected in the next build.
- Nexus upload itself (the user's account). Nexus currently has 0.24.3; 0.25.0 was never uploaded there.
- Provenance of qa/synthetic-neutral-portrait.png is not recorded in the repo; confirm before using
  the screenshots publicly.
- Vortex/direct plugins.txt filtering (unchanged reason).
- Commit `9741171` (beta.3) carries an AI co-author trailer against the operator rule; not rewritten
  because main is protected and the tag points at it.

## 2026-11-13 (dependency updates, 0.25.0-beta.4)

The six open Dependabot PRs (18, 20-24) were reviewed, applied in one commit and closed by Dependabot
once merged: TypeScript 7.0.2 (needs `src/assets.d.ts` for CSS imports), vite 8.3.7, plugin-react 6.3.0,
react + react-dom 19.3.1 + @types/react-dom 19.3.0, @mediapipe/tasks-vision 1.2.2, upload-artifact 7.
MediaPipe 1.2.2 landmarks equal 1.2.0 on p1-p5 (0.0 difference). Gate and packaged-EXE check as in
VALIDATION.md. Artifacts: EXE 129,379,846 bytes `821A5106DDA562987D653D1428CDB1980D2CC77739399260DBB80BBB1C09CF13`;
ZIP 122,498,437 bytes `E7F67A2E454552E22A5BBC87721CD958D6CC7D4CC0F9278B01C34C73DD66221E`.
Open items unchanged from the beta.3 entry below.

## 2026-11-13 (second audit pass, 0.25.0-beta.3)

Read in full: HeadRenderer, MorphRegistry, EnvironmentCatalog, EnvironmentDiscovery, Mo2Environment,
ResolvedDataView, DdsTexture, CharGenCatalog, PresetInspector, PluginHeaderReader, HeadPartCatalog,
SkyrimRecordIndex, BsaIndex, BsaMorphIndex, DeploymentManifestReader, denseFit.ts, photoColors.ts,
mediapipe.ts, the analysis/vision/export parts of App.tsx, and fit.ts lines 1-390.
Not read line by line: faceAnalysis.ts, sourceCorrection.ts, multiView.ts, occlusion.ts,
imageStyle.ts, headPartPreferences.ts, hphCalibration.ts, sliderCatalog.ts, OutputPanel, SourcePanel,
AnalysisPanel, AboutModal, the second half of fit.ts. They have tests (136) and browser QA.

Fixed (see CHANGELOG 0.25.0-beta.3): landmarker load failure was cached for the session; measured
Jacobians survived a re-index; unreadable slider renders were silent zeros; Dependabot split
react/react-dom; a real person's name in a comment. Test: mediapipe retry (failed first), Jacobian
clear and assembly. 136 frontend tests, 131 native assertions, 0 build warnings.

Verified by running: package.ps1 exit 0; browser QA and layout QA green; beta.3 ZIP extracted and its
EXE driven with qa/packaged-app-check.mjs. Degenerate-landmark probe: clear error or finite sliders.

Artifacts: EXE 129,232,434 bytes `1CD32494B51CB1277D2FBF6F46D0AFE289B28280C1CAD9EFD2D3129EF2E63375`;
ZIP 122,356,054 bytes `972989A62012B1F75931E45B42791C86837F31EE4F2F666DDE693B078EECFC27`.

Left, with reasons (details in CHANGELOG):
- Physical (Vortex/direct) installs treat every deployed plugin as installed, ignoring plugins.txt.
  All 3,017 plugins here are active (plugins.txt + Skyrim.ccc + base), so it cannot be shown to matter
  on this machine; filtering on another layout without a way to test risks dropping real parts.
- BsaMorphIndex prefers archive morphs to loose ones (the game prefers loose).
- Chargen meshes are re-read for every render (first measurement ~10 s).
- Dependabot PRs 18-23 are open; 19 (react alone) must not be merged by itself.
- A Claude/Codex/Gemini round trip returning slider values is still unproven (CLI signed out here).
- Bench Python tests not re-run (no venv; no bench code changed).

## 2026-11-13 (full audit, fixes, 0.25.0-beta.2)

Goal: audit the whole tree, fix what is broken or untrue with a failing test first, release through
the project's own path. Result: done for the code that was read (list below); pre-release
`v0.25.0-beta.2`. Still no in-game load.

Workspace: the project root is a real git checkout again (`.git` taken from a fresh clone of `main`
at `8a2820f`). Tracked files the 2026-11-09 cleanup had deleted were restored (`qa/bench/host/`,
the issue and PR templates, the Nexus paste).

Fixed, each with a reproducer that failed first (details in CHANGELOG 0.25.0-beta.2):
- Vision through a CLI: Claude Code never got its prompt (it sat after a variadic option); no npm
  `.cmd` shim could start (wrong file picked, and a command line cmd.exe cannot parse); stdin left
  open; a signed-out CLI read as "no JSON"; `&` in an image label refused a Gemini request.
- The interface could reach the network (MediaPipe's usage logger posts to a Google endpoint). Now a
  page connect policy plus a host request filter; browser QA and the packaged-app check prove it.
- `DEBUG = 1` shipped in `fit.ts`: every "Legacy ratios" pass saved renders to Documents. Off.
- Trace folder name could be `..` (recursive delete aimed at Documents). Resolved and checked.
- Bridge accepts messages only from `https://app.faceforge/`; navigation elsewhere is cancelled.
- A refused export truncated the chosen ZIP. Built beside the target, moved when complete.
- `.tri` parser: overflowing counts and header-sized allocations rejected as invalid data.
- Render/sculpt failures carry the request id, so the caller fails at once, not after 30 s.
- Two UI texts still taught "save the preset back out with sculpt data".
- Native assertion count was the literal "99"; now tallied (131).
- `BCnEncoder.Net` pinned to a real version (0 build warnings); Dependabot watches 0.25.0.
- Docs that were untrue: download README ("not published"), `GITHUB.md`, `VERSION.txt`,
  `NEXUS-RELEASE.md` (linked a tag that never existed), a second Nexus paste with older hashes
  (one copy now, in root `NEXUS-UPLOAD/`), `WORKSPACE_OWNERSHIP.md` (dead path).

Verified by running: `package.ps1` exit 0 with 0 warnings; 131 frontend tests; 131 native assertions;
browser QA and layout QA green; ZIP extracted to an empty folder and its EXE driven with
`qa/packaged-app-check.mjs` (loads, indexes the real install, analyses, network and navigation
refused). Claude Code 2.1.309 run by hand: old argument order rejected, new form accepted.

Artifacts: EXE 129,232,432 bytes `4AC2D24BEB32542CC12937DE3EB38F46BB904A549B5B69EE6A604C2AD4535C5C`;
ZIP 122,355,391 bytes `35CD28E71AB152F3748AADBC3EB047CDB1A73366F72B7633278E77866D3EF360`.

Not done / not verified:
- No preset loaded in RaceMenu (unchanged blocker for a full release).
- No live vision request returned slider values: the CLI was signed out in the test shell, and Codex
  and Gemini are not installed here.
- Read in full this pass: MainWindow, EmbeddedWebBundle, ExportPackager, CliVisionProvider,
  OpenRouterVision, BsaArchive, TriFile, nativeBridge, racemenu, headRender, build/package/CI, and
  the message, vision and export parts of App.tsx. Read only by search (swallowed errors, storage,
  links), not line by line: HeadRenderer, the catalog/MO2/DDS readers, faceAnalysis, fit, denseFit,
  sourceCorrection, the panels, and the qa/bench scripts.
- Known and left: an MO2 profile remembered from last run is re-indexed at start while automatic
  Vortex detection also runs, and whichever finishes last wins. Web cache folders under
  `%LOCALAPPDATA%\FaceForge\Web` are never pruned (the README now says the folder is removable).
  `OpenRouterVision` rejects a whole reply when one delta is slightly out of range.
- The bench Python tests were not re-run (the venv was removed by the earlier cleanup; no bench code
  changed).

- `qa/bench/audit_presets.py` stays untracked on purpose (commit `d9b09b0`; it is in the snapshot
  `.gitignore` now). Re-adding it during this audit reopened code-scanning alert 3, so it was taken
  out of the tree again rather than dismissing the alert.

Next: owner loads a preset in RaceMenu (`qa/RACEMENU-CHECKLIST-0.25.0.md`); then the unread files.

## 2026-11-09 (0.25.0-beta.1 published as a pre-release)

Beta because nothing here has been seen in Skyrim. Everything else is closed out: the packaged EXE was
driven end to end over the WebView2 debugging port, the exported preset carries four typed head parts
(1/3/2/6) and 1,793 sculpt deltas when the reshape is moved, the head-stage README and manifest name
Sculpt > Export Head, and the record identifiers resolve against the deployed plugins. Tag
`v0.25.0-beta.1`; binaries unchanged from the 2026-11-09 build (EXE 34BB816B..., ZIP BCB20B9E...) since
no product code changed after it.

## 2026-11-09 (packaged-app export verified)

The post-fix GUI export that earlier sessions could not drive now has real evidence. The release EXE
was launched with `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS=--remote-debugging-port=9222`, so the page
could be driven over CDP while the binary stayed the shipped one — no build hooks, nothing to remove
later. The native save dialog was driven with UI Automation and SendKeys.

Run: photo `qa/bench/out/photos/p2.png` -> Analyse (84% confidence, tilt -7.3, turn 13.3, nod 12.2) ->
hair `Vanilla hair remake_Unlocked.esp|000890`, eyes `CompleteVanillaEyeOverhaul_CVEObyLDD.esp|000ABC`,
brows `SGEyebrows.esp|00080B`, face `High Poly Head.esm|000A07` -> export.

- `FaceForge_Preset-RaceMenu-Head-Export.zip` (4,669 bytes): README carries the corrected
  `Save Preset` / `Sculpt > Export Head` split, `racemenu-export-job.json` says
  `materializeWith: "RaceMenu Sculpt > Export Head, in game"`, 4 head parts with unique HDPT types
  (1, 3, 2, 6), 64 EFM sliders, skin tint present.
- `FaceForge_Preset-RaceMenu-Preset-Pack.zip` (3,269 bytes, no reshape): sculpt hosts present with
  empty data - correct for a neutral reshape.
- Same pack after moving face width 1.0 -> 0.9 (13,721 bytes): 1,793 sculpt deltas across head, eyes
  and brows, divisor 10,000. The reshape path the earlier fix guards is real and exercised.
- FormIDs checked in the live order: three resolve directly through houseCARL. `SGEyebrows.esp|00080B`
  is defined by the *deployed* copy (sha a4249151...), while houseCARL's precedence names the
  `SE SG Brows` copy (sha 091a34ba...) whose same EditorID sits at 000D6D. The Data folder file is
  byte-identical to the High Poly Head copy, so the game loads 00080B and the preset is correct;
  houseCARL's winner differs from the deployed file in this Vortex setup.

Still unverified: anything in-game. No preset has been loaded in RaceMenu.

## 2026-11-08 (release-candidate cleanup)

- Export manifest instruction corrected to `RaceMenu Sculpt > Export Head, in game`; the Core test now
  reads `FaceForge/racemenu-export-job.json` out of a built ZIP and asserts the wording, alongside the
  existing README assertion. Verified by reverting the string and watching the test fail.
- `qa/RACEMENU-CHECKLIST-0.25.0.md` no longer mentions `femalehead.nif` or an exported `.tri` trio: it
  names `<name>.jslot` in `Presets`, `<name>.nif` and `<name>.dds` in `CharGen`, and the deployed
  location, matching the generated README and manifest.
- A reshape with no native renderer can no longer export silently: `reshapeExportBlock` refuses the
  export in the browser and says why, and App surfaces it. Three tests cover blocked, allowed-plain and
  allowed-desktop.
- Root README test count corrected to 131; nothing else in the release copy was stale.
- Coverage: 131 frontend tests (12 files), 99 native assertions, tsc clean, browser + layout QA green
  in CI. Artifacts: EXE 129,222,097 bytes `34BB816B35...`, ZIP 122,348,044 bytes `BCB20B9E0E...`.
- Still not done: no in-game load. The post-fix GUI export could not be driven in this environment -
  the photo picker is an HTML file input inside WebView2, background clicks are dropped by the WPF
  host, and foreground delivery is refused because the WebView child owns focus.

## 2026-11-08 (release-candidate fixes: export instructions, sculpt failures, head-part slots)

- **Fixed: the generated README taught the wrong RaceMenu command.** It said to re-save the preset
  from the Sculpt tab and called that what writes the head NIF/DDS. RaceMenu keeps the two apart:
  Save Preset writes the `.jslot`; Sculpt > Export Head writes `{name}.nif` + `{name}.dds` into
  `Data\SKSE\Plugins\CharGen`. The README now names both commands, says Export Head needs no sculpt
  edit, and a test reads the ZIP's README so the mistake cannot return. No other document repeated it.
- **Fixed: a failed sculpt conversion exported as success.** `TryComputeSculpt` now returns a reason -
  no chargen head for that sex/HighPoly setting, head mesh unloadable or topology mismatch, empty
  delta set, or a caught exception - and the desktop bridge sends that reason instead of an empty
  list. Export stops when nonzero reshape values exist and the conversion failed or came back empty.
- **Hardened: head-part selections must carry a slot.** Strict mode refuses a part with no HDPT type
  and refuses two parts for one slot, naming them; RaceMenu would apply one and ignore the other.
- Coverage: 131 frontend tests (12 files; +3 sculpt failure paths, +2 slot rules), 99 native
  assertions, tsc clean, layout QA at four sizes, analysis-flow browser QA green.
- Artifacts rebuilt by `package.ps1`: EXE 129,222,097 bytes `2460607C8F...`, ZIP 122,348,044 bytes
  `A0DE91937A...`, inventory EXE + README.md, FileVersion 0.25.0.0.
- Not done: any in-game load. The rebuilt EXE was launched and indexed the real install (2,974 mods,
  3,035 plugins, 19,615 head-part records), but the GUI export could not be re-driven after the fix -
  the window stopped accepting synthetic clicks - so the fix is covered by tests, not by a fresh GUI
  export.

## 2026-11-08 (head-part slot fix + likeness cause)

- **Confirmed defect, fixed.** RaceMenu's own presets store one head part per HDPT type - a real
  preset on this machine carries types 0,1,2,3,4,7, never a repeat - and each entry carries
  `formId`, `formIdentifier` and `type`. FaceForge wrote `{"formIdentifier": ...}` only and appended
  selections beside the template's parts, so a preset could hold two parts for one slot and the game
  would apply whichever it reached. `AppearanceChoice` now carries the record's raw `HeadPartType`,
  `buildRaceMenuPreset` emits `type`, and a selected part replaces the template part of the same
  slot; a template part with no `type` is resolved through the indexed HDPT records
  (`headPartTypeOf`). Two regression tests cover both paths (123 frontend tests now).
- **Why real photographs come out conservative - measured, not guessed.** Per-unit authority of every
  installed EFM head slider: **52 of 65 move the head mesh by 0.01% of head width or less**, 9 exceed
  0.02%, and the strongest (`EFM_Eyes_Height`) reaches 0.45%. Pushing the same sliders the fit picked
  to unit amplitude would move the head only **1.9-3.6%** of head width. The fit already uses 16-73% of
  that: p1 0.73, p3 0.53, p2 0.47, p4 0.21, p5 0.16, desktop export 0.18. So the ceiling is the morph
  basis, not the solver or lambda - a stronger prior will not create a likeness that EFM's head mesh
  cannot express. The 18 sliders that live on the eye/mouth meshes are outside this model and unscored.
- Resulting artifacts: EXE 129,222,097 bytes `137231862C...`, ZIP 122,348,044 bytes `F52814B0DE...`,
  inventory EXE + README.md.
- Gates after the change: tsc clean, 123 frontend tests, 99 native assertions, layout QA at four sizes,
  analysis-flow browser QA green. Repackaged and pushed.
- Not done: any in-game load, and no live vision request.

## 2026-11-08 (release-candidate validation)

- Audit methodology corrected: the presets are now measured on the chargen mesh of their own sex, and
  only same-sex pairs are compared. p1-p4 on hph_female (3832 verts), p5 on hph_male (3598 verts):
  1.96% / 1.02% / 0.99% / 0.65% / 0.59% of head width RMS. Same-sex pairs 0.35-1.82%; cross-sex pairs are
  refused as mesh mismatches. `audit_presets.py` now fails with an available/missing list when a fixture
  is absent. `make_presets.mjs` resolves its paths from the file and takes Playwright from the web
  project's dev dependency, so both tools run on another machine.
- Packaged-application smoke test (not a process check): the release ZIP was extracted, its EXE hash
  matched the published value, and the EXE was driven through the real UI. It indexed 2,974 source mods /
  3,035 plugins / 19,615 head-part records and detected High Poly Head; a photograph was imported and
  analyzed (tilt -7.3 degrees straightened, turn 13.3, nod 12.2, 224 paired points); the dense fit
  produced a rendered preset; and "Export Preset Pack" wrote a real archive with the jslot, a
  dependencies.json and an appearance-selections.json.
- That exported pack is the evidence the interactive path differs from the headless generator: 64 EFM
  sliders (mean |v| 0.241, max 1.07) and TWO head-part references (`High Poly Head.esm|000A07` face,
  `SGEyebrows.esp|00080B` brows) with matching `modNames`. Tint 0xFF99867F = (153,134,127), on the
  installed skin-tone gradient; hair 0x002D2017 = (45,32,23). Structural head movement of that export is
  0.61% of head width - the same order as the generated presets, so the packaged app is not producing
  different output.
- Sculpt in both paths is still an empty HPH host shell. No algorithm change: the audit found no
  implementation defect, only low authority from the conservative prior.
- Not done: any in-game RaceMenu load (no game run), and no live vision request (would spend the owner's
  quota and upload a photo). Provider status remains: detected, flags parse on 2.1.309, request untested.

## 2026-11-08 (pipeline audit, no code change)

- Ask: why presets can still read as generic with EFM active. Answered by measuring the five real-photo
  presets through the installed High Poly Head EFM model (`qa/bench/audit_presets.py`, read-only).
- Every EFM name in the five presets exists in the installed EFM slider set: **no unknown morph names**.
  49/53, 46/55, 36/43, 52/58 and 47/52 of them move the head mesh; the rest live on the eye/mouth meshes,
  which the head model does not cover.
- Magnitude is the finding: each preset moves the head **0.58-1.96% of head width in RMS**, largest single
  vertex 1.6-5.4%. Two different photos land **0.43-2.47% of head width apart**. At head width ~12.4 model
  units and ~150 mm real width, that is roughly 1-2 mm RMS. Subtle by construction.
- Sculpt data in all five is an empty HPH host shell (`data: []`), and no head parts are carried - both
  because the headless generator selected neither. The interactive export does write selected head parts
  (`racemenu.ts` line 289) and a reshape sculpt when one exists.
- The 0.059 slider correlation and 0.396 sign agreement quoted from `bench.py` describe the **legacy
  one-shot ratio path** (its docstring says so), not the shipped dense fit. The dense fit's own recorded
  numbers are skill +0.385 at the default lambda 1000 (+0.411 at 100, +0.339 cross-renderer); lambda 30
  measured -0.386 cross-renderer, which is why the default is conservative. No implementation defect was
  demonstrated, so no code was changed.
- Provider check: `claude.exe` on this machine is 2.1.309 and accepts the exact flag set the app sends
  (`-p --output-format json --max-turns --allowedTools --disallowedTools`); `--max-turns` is accepted but
  no longer listed in `--help`. Detection was verified; a live refinement request was **not** made, so
  found-binary is not claimed as a working request.
- `qa/RACEMENU-CHECKLIST-0.25.0.md` holds the manual pass, including what the measured magnitudes predict
  the tester should see.

## 2026-11-08 (release cleanup)

- Docs corrected: the in-snapshot `README.md` still described 0.24.3 and `START HERE.txt` still said
  0.23.1 (both now 0.25.0, and both name the 0.25.0 EXE). The root README no longer advertises an
  unpublished 0.25.0 release; 0.24.3 is stated as the latest public download. `VALIDATION.md` leads
  with 0.25.0 and keeps 0.24.3 as history. The two stale "browser-QA still failing" bullets are gone.
- `package.ps1` is now the only packaging step: it reads the version from `VERSION.txt`, refuses to
  build when the EXE FileVersion disagrees with it, stages exactly the EXE and `README.md`, fails on
  any other file in the inventory, and writes `NEXUS-UPLOAD\FaceForge-<version>-STANDALONE.zip`
  itself. One command produces both shippable files and prints both hashes.
- Browser QA is portable and enforced: Playwright is a dev dependency resolved through the web
  project's `package.json` (no absolute path into a user cache), the browser comes from
  `pnpm exec playwright install chromium`, and a new `qa/layout-qa.mjs` asserts shell height, page
  scroll, status rail, footer and three panels at 1366x768 (100% and 125% scaling), 1280x720 and
  1536x960. Both scripts run as a `browser` job in CI.
- Bench re-check after the dense-fit cache change: `bench.py --selfcheck` reports identical;
  12 bench unit tests pass. One-shot `hph_female` n=8 seed 1: slider corr 0.059, sign
  agreement 0.40, vertex skill +0.16 - inside sampling noise of the recorded n=30 baseline
  (0.05 / 0.37-0.45 / +0.08), and that path did not change.
- Artifacts rebuilt by `package.ps1`: EXE 129,222,097 bytes, SHA-256
  `34BB816B356718F26C334CA89DA10312B785F27E489A234A3F5720746E0A6800`; ZIP 122,348,044 bytes,
  SHA-256 `BCB20B9E0E5C02244434502F40D25FAC123483FD9F7F5D81F6720031936C829D`, inventory
  `FaceForge-0.25.0-STANDALONE.exe` + `README.md`.
- Found by the new browser gate on its first run: the Dependabot bump on main raised `react` to
  19.3.1 while `react-dom` stayed 19.2.8, and React refuses to run with mismatched versions
  (minified error #527, blank window). 0.25.0 pins both at 19.2.8, which is react-dom's newest
  stable. The published 0.24.3 snapshot is left untouched, so its source tree still carries the
  mismatch; its released EXE predates the bump and is unaffected.

## 2026-11-07 (continued after a Claude Code usage stop)

- The interrupted session (`~/.claude/projects/Z--Backup--Skyrim--Ai-modding-workspace-FaceForge/
  323ab87b-….jsonl`, 2,154 records) was recovered: it stopped right after the colour layer, having
  handed the owner five presets to test in RaceMenu. Nothing was in flight; the next planned item
  was eye-texture colour ranking for head parts.
- Fixed the reported "it keeps telling me to install the latest versions" (Nexus, 2026-08-14).
  Provider detection was PATH-only, and a double-clicked EXE inherits Explorer's PATH, so an
  installed CLI read as missing with no way to point at it. Now: known install folders are searched
  (`%APPDATA%\npm`, `~/.local/bin`, `.bun/bin`, `.volta/bin`, `%LOCALAPPDATA%\npm|pnpm|Programs\codex`,
  WindowsApps), a manual path per provider is stored in `%LOCALAPPDATA%\FaceForge\vision-paths.json`,
  and Settings has a **Locate…** button (file or folder; a `.ps1` pick resolves to its sibling
  `.cmd`/`.exe`). Verified here: with PATH stripped to a GUI-like set, `claude.exe` is found in
  `~/.local/bin`; `codex`/`gemini` are genuinely absent; a stored override turns "not installed" into
  "installed" at the stored path. `dotnet run --project src/FaceForge.Core.Tests -- --vision` prints
  the stored overrides and the resolved statuses.
- `build.ps1` could not complete on this machine: `Get-Command pnpm` resolves the `pnpm.ps1` shim,
  which re-parses arguments, so `install --frozen-lockfile` reached pnpm as one token and failed.
  It now prefers the `.cmd`/`.exe` shim and the flag is quoted. The full gate runs green.
- `qa/browser-qa.mjs` could not run at all: it hardcoded the pre-reset 0.12.0 path, waited for a
  "63 values" label that no longer exists, and crashed on a missing `.pose-grid` readout. Root is now
  derived from the script location, the wait is the real "Analysis complete" status, and a missing
  pose readout reports `null` (fails the tilt check) instead of throwing. It completes and writes its
  report. The four stale UI expectations were then fixed; see the 2026-11-08 entry above.
- Version strings unified to 0.25.0 everywhere (were 0.24.3 / 0.24.15 / 0.24.28 / 0.23.2).
- Built `FaceForge-0.25.0-STANDALONE.exe` (126,867,574 bytes, SHA-256 `0D0483D7…`, FileVersion
  0.25.0.0; launch check 10 s alive then stopped, and again with a stripped PATH).
- 0.25.0 is on GitHub main at `22f8513` (first commit `1a5189a`, then `22d7275`, then the
  dense-fit cache fix); CI green on the last two SHAs, and Dependabot / CodeQL / secret scanning all
  read 0 open alerts afterwards. Two alerts the push
  opened were fixed at source rather than dismissed: 27 Dependabot alerts from a
  `qa/bench/requirements.txt` that pinned Pillow for a developer-only venv (the manifest is now
  a README instruction, `.venv/` is ignored), and a CodeQL "clear text storage" finding on the
  dense-fit Jacobian cache in localStorage (the cache is memory-only per run now; the head is
  measured once per launch, about ten seconds).
- Not released: no tag, no GitHub release, no Nexus file version. That waits on an in-game check.
- Still open: no in-game RaceMenu load of any preset (p1..p5 from the colour layer are untested);
  eye parts still rank by name only.

## 2026-10-30 (later): lost work found on GitHub, overlaid into 0.25.0

- Owner pointed at GitHub. `SenjuWoo/FaceForge` PR #1 (closed, unmerged, commit `70939cd`,
  2026-08-15, "0.24.26-0.24.28") holds a native head renderer, a measured-Jacobian fit ("Analyze &
  improve"), Match pane, sculpt reshape, BSA/MO2/DDS support. `main` never had it. Details and
  limits: PLAN.md "Recovered prior work".
- Active snapshot is now `FaceForge 0.25.0` = 0.24.3 + those 33 files (path-conflict check against
  later `main` changes: none). CURRENT.txt points at it. Product version strings still read 0.24.3.
- Verified there: `tsc -b` clean; vitest 100 passed; native `Core.Tests` 96 assertions PASS. New
  NuGet dependency BCnEncoder.Net (declared 2.1.4, restore resolved 2.2.0, warning NU1603).
- Not verified: desktop app launch, fit quality, in-game result. Versions 0.24.4-0.24.25 and their
  notes are unrecoverable from GitHub.
- Phase 0 benchmark DONE (`FaceForge 0.25.0/qa/bench/`, numbers in `BASELINE-2026-10-30.json`):
  synthetic round trip on a [U] linear EFM head model, seed 1, 30 cases, determinism self-check
  passes, 9 unit tests pass. Detector found the face in 30/30 renders on every head.
  * One-shot path (== 0.24.3 code): slider correlation 0.05 (hph_female), sign agreement 0.37-0.45
    (below a coin flip), vertex skill +0.08 hph_female / -0.09 vanilla_female / -0.19 hph_male /
    -0.92 vanilla_male (0 = no better than leaving the head neutral). Only EFM_Nose_Height,
    Lip_Height, Lip_Width recover well (corr 0.8-0.98) and at 10-30% of the true magnitude.
  * Recovered PR #1 fit, hph_female, 30 cases, ~8 s and ~400 renders per case: vertex skill -4.65
    with python-rendered photos, -1.77 in the best case (photo rendered by the same C# renderer).
    Pixel-space skill incl. reshape: -2.4 front, -3.0 at yaw 35 (one-shot -0.37 / -0.34).
  * Why (12 cases, same renderer): the fit's own loss for the TRUE sliders has median 0.42 vs 0.81
    for the neutral head, and the fit reaches 0.15, lower than truth in 12/12. The optimiser works;
    the 39-ratio objective does not single out the true face (it is under-determined and noisy).
    Not isolated: how much of the 0.42 floor is photo-path vs render-path processing.
  * Caveats: synthetic sparse sliders, not photos; model [U] until an F5 export is compared; vertex
    score ignores the fit's reshape moves (pixel score includes them); only hph_female was run for the
    fit. A real-photo result may differ. No in-game result exists.
- Phase 2 PROTOTYPE done in python (not in the product): dense landmark fit with a measured detector
  Jacobian, `qa/bench/phase2.py`, results `PHASE2-PROTOTYPE-2026-10-30.json`. Vertex skill on the same
  cases: hph_female +0.59 (one-shot +0.08, PR #1 fit -1.77), hph_male +0.57 (-0.19), vanilla_female
  +0.40 (-0.09), vanilla_male +0.23 (-0.92); stable on a held-out seed (+0.62) and a dense generator
  (+0.57). Same synthetic-only caveats; 12 bench unit tests pass. Next: port to TypeScript, then a
  real-photo check (needs the owner's test photos).
- Phase 2 PORTED (2026-10-30): `FaceForge 0.25.0/src/FaceForge.Web/src/domain/denseFit.ts` + Match pane
  wiring (default method "Dense landmarks", fallback to the ratio fit on failure or by choice, "Re-measure
  head" button). Verified: `tsc -b` clean, vitest 106 passed (6 new, incl. parity with the Python
  solver on a seeded fixture), native 96 assertions PASS. Benchmarked headless via the real C# renderer
  (hph_female, 30 cases, `PHASE2-PORT-2026-10-30.json`): +0.41 best case, +0.34 with a photo from a
  different renderer at the default lambda 1000 (it was -0.39 at lambda 30). NOT verified: the desktop
  app was not launched, the Match pane UI was not clicked through, no real photograph, nothing in game.
  Other heads were not re-run through the port. No EXE built; version strings still 0.24.3.
- First real photos (owner sent 5, 2026-10-30; copies in gitignored `qa/bench/out/photos/`, not committed):
  dense fit run through the real renderer, side-by-side sheets `out/photos/p*.sheet*.png`. Frontal photos
  (4 female, 1 male): residual 2.2-5.1% of eye distance, shape changes from the neutral head are SUBTLE
  at the default lambda 1000 and not recognisably the person; the head is still bald, untinted, default
  brows. One turned, mouth-open photo (residual 8-9%) went wrong: at lambda 100 four sliders hit the +-3
  rail and the chin narrowed unnaturally, i.e. yaw and expression were read as face shape. No pose or
  expression compensation exists in the dense method. Conclusion: the shape fit is not the main gap any
  more; colour/head parts, pose and expression handling, and a larger-authority sculpt are.
- COLOUR LAYER built (2026-10-30, `domain/photoColors.ts`, `appearance.ts`, export in `racemenu.ts`, UI in the
  output panel): reads skin, lip, iris and hair colour from the front photo at landmark-defined regions; the
  export writes a skin-tone tint (`tintInfo`, index 0, SkinTone.dds, or recolours the template's own SkinTone
  layer) and `actor.hairColor`; "Apply photo colours" toggle with swatches and confidences. Iris colour only
  feeds the existing eye-part ranking by name. Verified: tsc clean, vitest 120 passed (14 new), native 96
  assertions, `vite build` OK, UI rendered with a real photo and no console errors, and five real `.jslot`
  files built through the real export path (`qa/bench/out/photos/p1..p5.jslot`, gitignored).
  * Wrong idea found and dropped: tint = photo / installed skin albedo. The installed head texture averages
    only (128,110,102) so every channel ratio exceeded 1 and clamped to white. The tint is now the point on
    Skyrim's own skin-tone preset gradient (Skyrim.esm COLO HumanFemaleSkinWhite01-10, HumanSkinDarkSkin05-10)
    with the matching lightness; lightness only, hue not matched. The albedo code was removed again.
  * Limits: one photo each, so lighting, white balance and makeup move every colour; the photo-lightness to
    preset mapping is a calibration choice [U]; tint multiply semantics are inferred from the preset values,
    not confirmed in game; lip colour is shown but not written (its tint index is race-specific and Core does
    not read race tint lists; a template with a Lips layer could be recoloured later); light eyes in a small
    photo read wrong (the 300x400 photo's blue eyes came out grey-brown at confidence 0.43, so it is not used).
  * Head parts: eye parts are suggested by NAME only. Of 1866 installed eye parts only about 21% carry
    brown/blue/green in their EditorID (78/179/143) and many are follower-specific, so a real fix needs eye
    textures read from NIF/TXST. Hair and brow STYLE matching is not done.
  * Version strings in this tree are inconsistent (an earlier note here said they all read 0.24.3, which was
    wrong): build.ps1, package.ps1, EmbeddedWebBundle.cs, OpenRouterVision.cs say 0.24.28; the Desktop csproj
    says 0.24.15; package.json, ExportPackager.cs, racemenu.ts say 0.24.3. Make them one 0.25.0 at release.

## 2026-10-30 rework kickoff (Claude Code) -- plan proposed, no code changed

- Active version still `0.24.3`. Rework plan: `PLAN.md` (status PROPOSED, awaiting approval).
- Recovery check after PC reset: local tree equals GitHub `SenjuWoo/FaceForge` main (last feature
  release 0.24.3, 2026-08-12; later commits are only Dependabot and doc/link edits). No other
  FaceForge folder in `Z:\Backup` or the user profile; no earlier Claude session for this project.
  Any unpublished work after 2026-08-12 is not on this machine.
- CORRECTION (verified 2026-10-30): the "51 EFM sliders are inert on High Poly Head" finding
  below (2026-08-05) is WRONG. `--morphs` reads loose files only (`Complete: false`; four BSAs pack
  facegenmorphs inis). `High Poly Head.bsa` ships `morphs\kl\femalehead_efm.tri` (3832 vertices, 134
  EFM_* morphs, FRTRI003 parsed to end of file) and registers it in its packed
  `high poly head.esm\morphs.ini`. EFM is live on HPH. Same for the old idea "transfer EFM morphs to
  HPH topology" -- unnecessary. The registry should read BSAs (houseCARL `housecarl_bsa_extract`
  works; BSArch did not).
- Python 3.14 shared runtime has no numpy/scipy/PIL/onnx/mediapipe; QA scripts need a venv.
  GPU: RTX 4080 SUPER 16 GB. dotnet 10.0.403, node v26.13.0.
- `qa/*.mjs` and `render-head.py` were not run; only the native `--morphs` report was.

---

- Active version: `FaceForge 0.24.3` (parent 0.24.2, withdrawn), tool-validated release.
- Final EXE: `FaceForge-0.24.3-STANDALONE.exe`, 125,978,736 bytes.
- SHA-256: `73BF90EA0A2A5B4D52E19BB7DABF592AB13BA192F5F4C7A8F42F2DFFE2D200E0`.
- FileVersion 0.24.3.0; launch verified (still running after 14s, then stopped).
- Tests: 100 frontend, 96 native assertions. TypeScript clean, .NET Release clean, 0 warnings.
- Rendered-layout check at 1092x614 and 1280x720 (see below) -- this is what 0.24.2 skipped.
- Product version: `0.24.3`; public distribution remains exactly one self-contained EXE.

## What changed in 0.24.3

0.24.2 is withdrawn. Its small-screen fix relaxed `.app-shell` from `height: 100%` to
`min-height: 100%`, and the shell is a `58px minmax(0, 1fr) 82px` grid -- a `1fr` track only
resolves against a definite height. Without one the middle track sized to content, the
workspace panels stopped scrolling internally, and they grew to their full content length.
The source panel's portrait area stretched down several screens.

Restored to `height: 100%` with the original `min-height: 680px` floor. That floor is what
makes a short viewport reachable, and it was already in 0.24.1 -- only the root `overflow:
hidden` -> `auto` was ever needed.

Measured in a rendered browser:

    1092x614 (a 1366x768 laptop at 125% scaling)
      shell 680px, root scrollable, status rail at 680 and fully visible after a 66px scroll
      workspace panels fixed at 562px; output panel scrolls internally over 2720px of content

    1280x720
      shell 720px, fills the viewport exactly, no page scroll; all three panels 602px

Everything else from 0.24.2 carries forward byte-for-byte. The measurement pipeline is
untouched; exported presets remain identical to 0.24.1.

## What changed in 0.24.2 (withdrawn)

Four defects reported on the Nexus page, plus one warning for a fifth that is only partly
explained. The measurement pipeline is untouched; exported presets are identical to 0.24.1.

**OpenRouter 404.** `OpenRouterVision.cs` pinned `provider: { zdr, data_collection,
require_parameters }` together with a strict `response_format`. Routing clauses intersect,
and the intersection was empty for every model, which OpenRouter returns as 404. Only
`data_collection: "deny"` survives. Dropping `require_parameters` means a provider may ignore
`response_format`, so `ExtractJsonObject` now recovers the object from a fenced or
prose-wrapped reply with a brace-balanced, string-aware scan, and `DescribeFailure` surfaces
the upstream error text instead of guessing at key/credits/model.

**Small screens.** `html`/`body`/`#root` were `overflow: hidden` against a 680px
`.app-shell` minimum height. ~614 CSS px of usable height on a 1366x768 panel at 125%
scaling clipped the export row with nothing to scroll. Overflow is `auto`, shell is
`min-height: 100%`. `min-width: 980px` unchanged.

**MO2.** `IsRunningUnderModOrganizer` checks the loaded modules for `usvfs*` and falls back
to `MO_PROFILE`. On a match, the WebView2 startup failure is replaced with an explanation.
Not a workaround -- running under USVFS is still unsupported.

**Dependency panel.** A present plugin with an unidentified source mod rendered as "missing"
beside a counter that called it present. Now "present, source mod not identified". A warning
card appears when `EFM_PLUGIN` is absent, because FaceForge writes only the `EFM_` family and
RaceMenu silently discards all of it without that mod.

### Open

The "generic result in game" report is not closed. The EFM warning explains the case where
EFM is missing, and one reporter had it present. Slider gain was inspected and left alone:
`RESPONSE_GAIN` 0.18 against sensitivities of 14-38 lands inside the range hand-authored
presets occupy, so there is no measured reason to move it. Needs a photo plus the exported
`.jslot` to go further. Photograph guidance is still unwritten.

## What changed in 0.24.1

FaceForge stops applying the same measurement several times, and stops letting a guessed baseline
sculpt at full strength. Both defects predate 0.23.x; both were found from a preset the user
exported and loaded in game, which came out flat with enormous flat brows.

**One measurement, one family.** EFM, CME, NSK and SPG are separate mods registering separate morph
targets, and RaceMenu sums every registered morph onto the head. 31 of 39 measurements were being
written into 2-3 families at once, so the same displacement landed on the face two to four times.
Confirmed on this install: EFM's `human.ini` maps `EFM_Jaw_Width` to `EFM_Jaw_Narrow`/`EFM_Jaw_Wide`,
while the vanilla `FemaleHeadChargen.tri` behind RaceMenu's `CME_JawWidth` carries
`JawNarrow`/`JawWide` and holds no `EFM_`-prefixed morph at all. Each measurement now writes only the
highest-priority family the install offers and the head can move; a single family's own fan-out is
left alone.

Only fires when a slider inventory is loaded — without one FaceForge writes EFM alone, which is why
exports made before loading an inventory were unaffected.

**Guessed baselines are capped.** A baseline is a divisor, so a small wrong one is a multiplier, not
a bias. On the reported export every *measured* baseline put the face within 10% of neutral
(nose -7%, jaw -10%) while every *guessed* one threw it to the end of the range (brow height +70%,
brow width +78%, brow thickness +168%). 0.19.0 was right to refuse to calibrate these against a
render — Skyrim's brows and irises are textures, so the neutral head has no brow geometry — but the
estimate was still handed a measurement's authority. `browHeight`, `browWidth`, `browThickness`,
`irisSize` and `lipGap` now keep direction and ordering but cap at 30% of family range. `browAngle`
divides degrees rather than a baseline and is excluded.

Net on the reported preset: EFM_Brow_Height 2.30 -> 0.90, EFM_Brow_Width 2.43 -> 0.90,
EFM_Brow_Thickness 2.93 -> 0.90, EFM_Oral_Height -2.16 -> -0.90, nine duplicate sliders dropped,
and everything on a measured baseline (jaw, nose, cheeks, mouth width) unchanged.

**0.24.1 then removed three of the five guesses entirely.** The rendered numbers had been in
`qa/race-calibration.json` since 0.20.0 and pass 0.19.0's own acceptance rule (reject only when the
heads disagree by more than half the mean): browWidth 4.0% spread, browThickness 8.5%, browHeight
24.3%. The guesses they replace were 40%, 63% and 30% low. Only irisSize (51.2%) and lipGap (169.2%)
genuinely fail the rule; they stay estimated and capped, with their values moved to the measured
median so they no longer sit at the extreme of the observed range. The three 0.90s above become
0.80, 0.28 and -0.02 -- measurements rather than the limiter.

**0.24.1 also detects a covered forehead.** MediaPipe returns brow landmarks whether or not a brow
is visible, so a fringe was being measured as a brow. FaceForge now compares cheek, forehead and
brow patches from the analysed frame and fades the brow axes when the forehead is not skin. The
brow band corroborates by material match with the forehead, not by difference from skin, so a cast
shadow is damped rather than trusted.

## Measured on this installation, 2026-08-05

| head | vertices | registered sliders | live | inert |
|---|---|---|---|---|
| vanilla female | 996 | 148 | 86 | 62 |
| vanilla male | 898 | 104 | 89 | 15 |
| High Poly Head female | 3832 | 148 | 35 | 113 |
| High Poly Head male | 3598 | 104 | 38 | 66 |

**51 EFM sliders are live on the vanilla head and inert on High Poly Head.** Expressive Facegen
Morphs registers its extension against `Actors\Character\Character Assets\FemaleHeadChargen.tri` and
ships 996-vertex morphs; the HPH head is 3832, and nothing on this install registers an EFM
extension against the `KL\High Poly Head` path. The EFM sliders that survive on HPH are the ones
whose morphs sit on the eye and mouth meshes, which HPH does not replace.

This corrects a documented assumption in `hphCalibration.ts` ("High Poly Head ships its own
EFM-compatible morphs"). It is a gating question, not a gain question — the response-gain
conclusion in that file is unaffected.

Reproduce: `dotnet run --project src/FaceForge.Core.Tests -- --morphs "<Data>" NordRace`.

## Handoff questions from the FollowerForge session, answered

1. **Does RaceMenu's Export Head bake slider shaping into vertices?** Yes.
   `qa/measure-exported-head.py` fits an exported head against the full 122-morph vanilla set with
   each opposed pair as one bounded variable. The FaceForge-built Inoue export leaves **58.6%** of
   its displacement outside that set; the hand-made, sculpt-carrying Silvia export leaves **57.9%**.
   Two heads built by different routes retain the same proportion of non-vanilla shape, so extension
   morphs and sculpt alike survive into the exported geometry. The jslot carries no vertex data; the
   exported NIF does. An unconstrained fit is worthless here — it puts +6978 on `CheeksUp` against
   −6976 on `CheeksDown` and "explains" anything.
2. **Does FaceForge derive the skin tone?** No. It writes no `tintInfo` at all; a fresh template
   ships `tintInfo: []`. The RGB(206,205,204) darkening in the reported preset came from the
   foundation preset the user loaded.
3. **Head part `type` ordinals.** FaceForge writes head parts as `{ formIdentifier }` with no `type`
   field. The ordinals in the reported preset are inherited from the foundation. RaceMenu resolves
   by FormID, which is consistent with the preset loading correctly.

## Runtime boundary

No runtime confirmation of 0.24.0. The before/after values are computed from the shipped formula and
the defects are measured from installed files; neither is an in-game observation. The user-side test
is to re-export the same photograph with 0.24.0 and load it on the same HPH character -- the brows
should read as brows rather than as slabs, and the rest of the face should be recognisably the shape
0.23.2 produced. SSEEdit, xEdit, and Creation Kit were not launched. Skyrim Data, Vortex staging,
CharGen, and installed tools stayed read-only.

## Next useful work

1. **Calibrate irisSize and lipGap.** Three of the five were adopted in 0.24.1; these two fail the
   disagreement rule and remain estimates on a cap. lipGap varies 169% across rendered heads because
   a closed mouth's lip separation is near zero and noise dominates; irisSize varies 51% because two
   of twenty heads are outliers (DarkElf male 0.0707, Elder male 0.1177) and the iris is a texture on
   a sphere. Either needs a different reference than a neutral render -- a rendered head wearing a
   real brow/eye head-part, or a photo corpus -- not another guess.
2. **Validate occlusion detection against real photos.** The thresholds (0.10 skin variation, 0.22
   occluder distance) are set from the pale-skin/brown-fringe case that prompted it and from the
   fact that a false positive is cheap. They have not been swept over a range of skin tones,
   lighting, or head coverings. This is the highest-value next measurement.
3. **Transfer EFM morphs to High Poly Head topology.** The morphs exist at 996 vertices and HPH is a
   subdivision of the same head with the same UVs, so a barycentric transfer would make ~51 sliders
   live again rather than merely honest. This is the single largest remaining fidelity gain and it
   is bounded work; it needs its own version and a render-and-measure check.
4. **Read slider inis out of BSAs.** ECE Sliders for Racemenu ships its `morphs.ini`/`races.ini`
   inside a BSA, so its CME/SPG sliders are invisible to the registry and fall through to the
   permissive path. BSArch cannot unpack that archive (it lists but extracts nothing), so this needs
   a BSA reader rather than a shell-out.
5. Calibrate the reliability thresholds against a small real-photo set, especially turned faces; the
   current 12% asymmetry and 180-pair gates deliberately catch the known 26% / 155-pair defect.
6. The diagnostic preview draws `correctedLandmarks`, which mirror-averaging only symmetrises for
   paired points — 155 of 478 on the known turned photo — so the contour ring alternates between
   symmetrised and raw points and reads as a sawtooth. Cosmetic; measurements are unaffected because
   the measurement landmarks are always paired.
