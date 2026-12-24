# FaceForge validation

Active release: **0.27.0** - built, packaged and published as the GitHub Latest release. Every
gate below is out of game; the one still missing is a RaceMenu load.

0.24.3 is the last release on the pre-0.25 measuring method. Its validation section is kept for reference after the 0.25.0 ones.

## 2026-12-22 - 0.28.0 (.NET 10, not packaged yet)

- MediaPipe Tasks Vision 1.5.0 against 1.2.3, `qa/bench/landmarks.mjs` on 44 images: a face in the same 41, largest
  landmark difference 0.0.
- `app\build.ps1`: 162 frontend tests, 147 native assertions, desktop build with 0 warnings, 28 s.
- The built app (`bin\Release`, runtime 10.0.16) was started with the debugging port open and
  `packaged-app-check.mjs` run against it on a real install: the interface loaded, the install was indexed, the
  synthetic portrait analysed, outside requests were refused, navigation was blocked, and it closed with exit 0.
- `layout-qa.mjs` (four window sizes) and `browser-qa.mjs` pass against the built bundle, no outside request.
- Not checked: the single-file EXE and the ZIP, `package.ps1`, an export, anything in game.

## 2026-11-14 - 0.27.0

PASS, with the limits listed at the end.

Reproduction first (0.26.0 code, scratch harness running the app's own detector, analysis, quality
and view assessment in a browser): textured renders of the installed High Poly Head at known turns
from the real HeadRenderer, plus five real photos and degraded copies of the synthetic portrait.

| Evidence | 0.26.0 | 0.27.0 |
|---|---|---|
| Side view at 15 / 25 / 35 / 45 deg (renders) | all "too close to a full profile", not used | all used, correct side; read as 15.9 / 25.3 / 32.8 / 39.1 deg |
| Correctly placed left photo | "reads as the opposite side" | no warning, "Used · left 34°" |
| Quality: sharp synth / 4 px blur / 4x upscale | 0.65 ("may be blurred") / 0.64 / 0.64 | 1.00 / 0.35 (blur named) / 0.86 |
| Quality: five real photos | 0.62-0.80, four "may be blurred" | 0.91-1.00, no warnings |
| Front pose score, photo 1.3 deg off axis | 0.11 | 1.0 |
| Guided UI: synth front + left/right renders at -35/+40 deg | both ignored | "Used · left 34° · 89%", "Used · right 37° · 100%", combined 96% |
| Nose round trip (known nose reshape, render at true turn) | -- | not recoverable (+0.8 -> 1.0, -1.0 -> +0.47, 0 -> -1.23): pass removed |

| Gate | Result |
|---|---|
| `package.ps1` | exit 0, 0 warnings, 0 errors; version gate passed |
| Frontend tests | 162 passed, 13 files (+14: quality x4, angled views x5, render yaw x3, fit targets, slot status) |
| Native validation | PASS, 147 assertions (+8: web cache pruning) |
| Browser QA | green, with the new Guided multi-view stage (front 100% quality; reused portrait "Ignored · only 1° turned") |
| Layout QA | 4 of 4 sizes |
| Install test | ZIP extracted to an empty folder; EXE hash equals the built one |
| Packaged EXE | `qa/packaged-app-check.mjs` passed; Guided multi-view with -35/+40 deg renders used on the correct sides; Match pane renders each angle at its measured turn; dense fit completed |
| Update cleanup | first launch removed 12 stale interface copies: 510 MB to 35 MB |

Failing first: the 9 new multi-view tests failed on the 0.26.0 code; the fit-target test failed against
the committed `fit.ts`; the pruning assertions failed to compile before `WebBundleCache` existed.

Not covered: nothing was loaded in Skyrim; no live vision request; no real-person angle photos were
available, so angle acceptance was measured on renders of the installed head (and the real photos
for quality and front pose).

## 2026-11-13 - 0.26.0

PASS, with the limits listed at the end.

| Gate | Result |
|---|---|
| `package.ps1` | exit 0, 0 warnings, 0 errors; new version gate (VERSION.txt = csproj = package.json) passed |
| Frontend tests | 148 passed, 13 files (+12: feature labels x2, style direction, style cues, fit stages x3, appearance ranking x3, child parts x2) |
| Native validation | PASS, 139 assertions (+8: render cache x5, loose-over-archive x3) |
| Browser QA | green, including the new `windowDoesNotScroll` check (failed on the pre-fix bundle) |
| Layout QA | 4 of 4 sizes |
| Install test | ZIP extracted to an empty folder; EXE hash equals the built one |
| Packaged EXE `qa/packaged-app-check.mjs` | loads at `https://app.faceforge/`, indexes the real install, analyses, network probe refused, foreign image refused, navigation refused |
| Packaged EXE, dense fit | "Analyze & improve" ran to completion (remaining landmark error 2.1% of eye distance on the synthetic portrait); no child head parts listed; window scroll height equals the window |
| Render cache benchmark | 64-render batches on a High Poly Head install, 0.25.0 vs 0.26.0 Core, same requests: warm 143-172 ms vs 40-61 ms; first 398-428 ms vs 204-250 ms; SHA-256 over all PNGs identical in each batch |

Failing first: every new frontend test failed before its fix (10 at once, then style-test and child-part
pairs); the render-cache assertion failed on the old renderer; the loose-over-archive assertion failed
with 0.25.0's `BsaMorphIndex.cs` swapped back in; `windowDoesNotScroll` was false on the pre-fix bundle.

Not covered: nothing was loaded in Skyrim; no live vision request; the bench Python tests were not re-run
(no bench code changed).

## 2026-11-13 - dependency updates and beta.4

PASS, with the limits listed at the end.

| Gate | Result |
|---|---|
| `package.ps1` | exit 0, 0 warnings, 0 errors; lockfile accepted by `--frozen-lockfile` |
| Frontend tests | 136 passed, 12 files, under TypeScript 7.0.2 |
| Native validation | PASS, 131 assertions |
| Browser QA / layout QA | green / 4 of 4 sizes |
| Install test | ZIP extracted to an empty folder; EXE hash equals the built one |
| Packaged EXE `qa/packaged-app-check.mjs` | passed 3 of 3 reruns; the first run failed once on a start-up navigation, now retried in the script |
| MediaPipe 1.2.0 vs 1.2.2 | landmarks for p1-p5 identical (0.0 difference in eye-distance units) through the app's own detector; the WASM binaries differ |

Not covered: nothing was loaded in Skyrim; no live vision request; the bench Python tests were not re-run.

## 2026-11-13 - second audit pass and beta.3

PASS, with the limits listed at the end.

| Gate | Result |
|---|---|
| `package.ps1` | exit 0, 0 warnings, 0 errors |
| Frontend tests | 136 passed, 12 files (+5: landmarker retry, cache clear, Jacobian assembly x3) |
| Native validation | PASS, 131 assertions |
| Browser QA | green: no request leaves localhost, logger endpoint refused, 0 console errors |
| Layout QA | 4 of 4 sizes pass |
| Install test | ZIP extracted to an empty folder; EXE hash equals the built one |
| Packaged EXE `qa/packaged-app-check.mjs` | loads at `https://app.faceforge/`, analyses the bundled portrait, network probe refused, foreign image refused, navigation refused |

Failing-first reproducers: the landmarker retry test failed with the cached rejection before the fix.
The Jacobian tests cover the new functions (they could not fail before: they did not exist).

Robustness probe (scratch test, removed): `measureFace` + `generateEfmSliders` on all-equal points,
pseudo-random noise, a NaN landmark and sub-pixel spread gave a clear error or 64 finite sliders.

Not covered: the bench Python tests were not re-run (their virtual environment was removed by an
earlier cleanup and no bench code changed); a live vision request; nothing was loaded in Skyrim.
Files read by search only, not line by line: `faceAnalysis.ts`, `sourceCorrection.ts`, `multiView.ts`,
`occlusion.ts`, `imageStyle.ts`, `headPartPreferences.ts`, `hphCalibration.ts`, `sliderCatalog.ts`
and the panels. They are covered by 136 tests and by browser QA, not by review.

## 2026-11-13 - audit and beta.2

PASS, with the limits listed at the end.

| Gate | Result |
|---|---|
| `package.ps1` (build gate, publish, single-file and inventory gates) | exit 0, 0 warnings, 0 errors |
| Frontend tests | 131 passed, 12 files |
| Native validation | PASS, 131 assertions, counted at run time (the earlier "99" was a fixed string) |
| Browser QA `qa/browser-qa.mjs` | green; new checks: no request leaves localhost, and a POST to the landmark library's logging endpoint is refused |
| Layout QA `qa/layout-qa.mjs` | green at all four sizes |
| Install test | ZIP extracted to an empty folder: `FaceForge-0.25.0-STANDALONE.exe` + `README.md`, EXE hash equals the published one |
| Packaged EXE `qa/packaged-app-check.mjs` | interface loads at `https://app.faceforge/`, indexes the real install, analyses the bundled synthetic portrait, network probe refused, foreign image refused, navigation to another site refused |

Reproducers that failed before the fix and pass after it (all in `src/FaceForge.Core.Tests`):
npm shim folder resolves to the `.cmd`; a `.cmd` shim started as a real process receives each argument
intact; stdin is closed when there is no prompt; Claude's prompt is on stdin; a signed-out Claude
envelope is an error; interface labels survive a `.cmd` shim; a refused export keeps the existing file
and leaves no partial; a trace name cannot escape its folder; a damaged `.tri` is invalid data.

Run for real against Claude Code 2.1.309: the old argument order answers "Input must be provided
either through stdin or as a prompt argument"; the new form is accepted and reaches the account check.

Not covered: a live vision request that returns slider values (the CLI in the test environment was
signed out, and no photo was sent); Codex and Gemini CLIs are not installed here, so their invocations
are covered by the shared launch tests only; nothing was loaded in Skyrim.

## 2026-11-09 — packaged-app export (0.25.0 candidate)

PASS. The shipped EXE was driven end to end without build hooks: launched with
`WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS=--remote-debugging-port=9222`, the page was controlled over CDP
and the native save dialog through UI Automation. Recipe: `qa/PACKAGED-APP-EXPORT.md`.

| Step | Result |
|---|---|
| Analyse bundled photo p2 | 84% confidence, tilt -7.3, turn 13.3, nod 12.2, 16 sliders |
| Select installed parts | face `High Poly Head.esm\|000A07`, hair `Vanilla hair remake_Unlocked.esp\|000890`, eyes `CompleteVanillaEyeOverhaul_CVEObyLDD.esp\|000ABC`, brows `SGEyebrows.esp\|00080B` |
| Head-export pack | 4 entries: jslot, `racemenu-export-job.json`, README, dependencies, selections. `materializeWith` reads `RaceMenu Sculpt > Export Head, in game`; head parts carry HDPT types 1, 3, 2, 6 — no duplicate slot; 64 EFM sliders; skin tint present |
| Preset pack, neutral reshape | sculpt hosts present with empty deltas, correct when nothing is reshaped |
| Preset pack, face width 1.0 -> 0.9 | 1,793 sculpt deltas (head 1,284, eyes 176, brows 333), divisor 10,000 |
| FormIDs | three resolve in the live order through houseCARL; `SGEyebrows.esp\|00080B` is defined by the deployed copy (sha `a4249151...`), whose Data file matches the High Poly Head mod, while houseCARL's precedence names the `SE SG Brows` copy (sha `091a34ba...`, same EditorID at `000D6D`) |

Not covered: loading any preset inside Skyrim. The in-game appearance, colours, head parts and sculpt
remain unverified until someone runs the checklist.

## FaceForge 0.24.3 (published)


Status: tool-validated standalone release. In-game likeness is untested, and the OpenRouter
fix is not runtime-confirmed — see "Not verified" below.

0.24.2 is withdrawn. It passed every gate below except the one that mattered: nobody looked at
the rendered page. Its layout regression is recorded in CHANGELOG and DECISIONS.

## Authority and version gate

- Authoritative project: `FaceForge`; parent: 0.24.2 (withdrawn); active: 0.24.3.
- Snapshot created by full copy of 0.24.2 with build outputs excluded (node_modules, dist,
  bin, obj, artifacts, TestResults, mediapipe wasm, embedded web bundle).
- Version strings bumped in build.ps1, package.ps1, README.md, ExportPackager.cs,
  OpenRouterVision.cs, EmbeddedWebBundle.cs, FaceForge.Desktop.csproj, package.json,
  AboutModal.tsx, racemenu.ts. Historical references in `faceAnalysis.ts` left as written.
- Game, Vortex, MO2, CharGen, and installed-tool trees were read-only. SSEEdit / xEdit /
  Creation Kit not launched.
- CURRENT, VERSION, CHANGELOG, STATE, DECISIONS, GITHUB, NEXUS-RELEASE, and VALIDATION updated.

## Rendered layout

Vite dev server against the installed build cache, measured through the browser rather than
asserted from the stylesheet.

- 1092x614 (a 1366x768 panel at 125% scaling): shell 680px tall, `#root` scrollable
  (scrollHeight 680 vs clientHeight 614), `.status-rail` bottom at 680 before scrolling and
  fully inside the viewport after scrolling 66px. Workspace panels fixed at 562px; the output
  panel scrolls internally over 2720px of content.
- 1280x720: shell height 720px, exactly equal to the viewport, no page scroll on `#root` or
  the document. All three workspace panels 602px — unchanged from 0.24.1 behaviour.

## Build and package

- `package.ps1`: PASS.
- Frontend: 9 files / 100 tests PASS.
- Native core: 96 assertions PASS, 1 preset, 4 plugins.
- TypeScript build + Vite production build: PASS.
- .NET Release: 0 warnings / 0 errors.
- Publish single-file gate: one `FaceForge.exe`.
- Launch check: packaged EXE ran for 14 seconds and was then stopped. FileVersion 0.24.3.0.
- EXE: `FaceForge-0.24.3-STANDALONE.exe`, 125,978,736 bytes,
  SHA-256 `73BF90EA0A2A5B4D52E19BB7DABF592AB13BA192F5F4C7A8F42F2DFFE2D200E0`.
- ZIP: `FaceForge-0.24.3-STANDALONE.zip`, 119,141,039 bytes,
  SHA-256 `4B3B01A0D4868D92897E22EABB0057958F1F30D071ADD03A92CFF57D84596F05`,
  containing the EXE and README.md only.

## Coverage added since 0.24.1

- OpenRouter routing: asserts `data_collection: "deny"` is sent and that `zdr` and
  `require_parameters` are absent. The previous suite asserted the broken routing and had to
  be corrected.
- `ExtractJsonObject`: bare object, fenced object, brace inside a string literal, prose with no
  object (rejected), truncated object (rejected).
- `DescribeFailure`: upstream error text is carried through instead of replaced.

## Not verified

- **The OpenRouter fix is not runtime-confirmed.** No live request was made — that needs a key
  and credits. The diagnosis (an empty provider pool returned as 404) is derived from the
  request FaceForge sent and from OpenRouter's documented routing behaviour, and the assertions
  cover the request shape, not the response. Structural validation is not runtime confirmation.
- **The MO2 detection was not exercised under a real MO2 launch.** The usvfs module check and
  the `MO_PROFILE` fallback are both untriggered in this environment.
- **The layout was measured, not seen.** Element geometry was read from the live page; no
  screenshot was captured, so nothing rules out a purely visual defect that does not move a box.
- **In-game likeness is untested**, as in every prior release. The EFM warning addresses a known
  silent-failure path; it does not close the open report of a generic result with EFM present.


## FaceForge 0.25.0 (in progress) -- 2026-10-30

- Overlay of GitHub PR #1 onto 0.24.3: `tsc -b` clean; vitest 100 passed; native `Core.Tests` 96
  assertions PASS; bench unit tests 9 passed; bench determinism self-check PASS.
- Phase 0 benchmark numbers: `app/qa/bench/BASELINE-2026-10-30.json` (see STATE.md).
- NOT verified: the desktop app was never launched; no real photograph was run; no in-game RaceMenu
  load; the linear head model is unconfirmed against an F5 export; no EXE built from 0.25.0.
- Game Data, Vortex staging and installed tools were read-only; High Poly Head.bsa morph files were
  extracted to `qa/bench/cache/` (gitignored), not into Data.
- Phase 2 prototype: 12 bench unit tests pass (umeyama, bounded ridge, scorer, head model). Results
  are synthetic only; no real photograph, no desktop app run, no in-game load. The dev servers started
  for the runs (Vite 5173, BenchHost 5199) were stopped afterwards.
- Phase 2 port: tsc clean; vitest 106 passed; native Core.Tests 96 assertions PASS. Dense fit run headless
  through the real C# renderer (BenchHost) on 30 synthetic cases; UI not clicked through; no EXE built;
  no real photograph; no in-game load. Vite (5173) and BenchHost (5199) stopped afterwards.
- Colour layer: tsc clean; vitest 120 passed; native 96 assertions PASS; `vite build` OK; UI rendered in a
  browser with a real photo (swatches shown, no console errors). Five presets built through the real export
  path from real photos. NOT verified: loading any of them in RaceMenu, whether the tint looks right in game,
  the desktop EXE (not built from this tree), lip tints, eye-texture colour.

## FaceForge 0.25.0 (in progress) -- 2026-11-07 build gate

- `build.ps1` end to end: PASS (pnpm install --frozen-lockfile, vitest 120, vite build, native
  Core.Tests 99 assertions, Desktop Release build).
- `package.ps1`: PASS, single-file gate one EXE. `FaceForge-0.25.0-STANDALONE.exe`, 129,222,097 bytes,
  SHA-256 `34BB816B356718F26C334CA89DA10312B785F27E489A234A3F5720746E0A6800`, FileVersion 0.25.0.0.
  Launch check: ran 10 s and was stopped. Not released, not pushed.
- Vision provider detection exercised on this machine with a GUI-like PATH (`~/.local/bin` and the npm
  folders removed): `claude` resolves to `%USERPROFILE%\.local\bin\claude.exe`; `codex` and
  `gemini` are not installed here. A stored override is honoured at the stored path.
- Three new native assertions: a folder pick resolves the command inside it; a `.ps1` pick resolves to
  its sibling `.cmd`; a missing path resolves to nothing.
- `qa/browser-qa.mjs` runs to completion again (root derived from the script path, real
  "Analysis complete" wait). Report: no console, page or HTTP errors, generated families `EFM` only.
  STALE AND FAILING, so the browser gate is NOT green: `symmetryIsQualityOnly`, `poseCorrectionVisible`,
  `rotatedTiltDetected` (this UI has no `.pose-grid` readout) and `smallFaceReframed` (warning-list text
  changed).
- Settings dialog rendered at 1536x960: provider card with Install / Locate… / Official help, the path
  row and the hint. The double-encoded apostrophes ("providerâ€™s") are fixed.
- Layout measured at 1366x768 (100% and 125% scaling) and 1536x960: shell equals the viewport, no
  page scroll, status rail at the bottom and visible, three panels 650/820 px, footer visible, no
  page errors.
- `browser-qa.mjs` re-run after the Jacobian cache moved out of localStorage: all checks green,
  64 of 64 declared EFM sliders written, no console/page/HTTP errors.
- Packaged EXE launched with PATH cut to `C:\Windows\system32;C:\Windows` and stayed up for 8 s.
- CI on GitHub (`Build + run core tests (latest snapshot)`) passed on the pushed SHA.

## 2026-12-24 - Mutagen 0.47.4 against 0.55.0

FaceForge's own reading code, built once with each version, read every plugin of one installed game that holds head
parts: 323 plugins, 19,856 head parts, 10 playable races. Head parts, form lists and races were equal line by line, no plugin gave an
error, and a second run of the old version equalled the first. Without a `plugins.txt` the result was the same. The
game folder was opened for reading only; sizes and dates of all plugins and archives were unchanged.
Not covered: Mod Organizer 2, a game in another language (5 of the 323 plugins are localized).
