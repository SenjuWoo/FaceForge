# FaceForge state

- **Released:** 0.28.0, tag `v0.28.0`, GitHub Latest: the move from .NET 8 (support ended November 2026) to .NET 10. Rollback: `v0.27.0`.
- **Release files:** EXE 116,759,655 bytes, SHA-256 `3CDFD4400F0AAD20B671EF5065B077464F75DEBBC4FD64318D25509AD85C7542`;
  ZIP 109,734,627 bytes, SHA-256 `CE74C9143108A5612C91E64704D274EB07024BB3EAFB401923816EBC2BD1674B`.
  `app/qa/packaged-app-check.mjs` passed against the EXE from the ZIP (analysis ran, no outbound request, no navigation).
- **What it is:** a Windows app (React + WebView2 in WPF, .NET 10) that turns a photo into an editable
  RaceMenu preset. It has no command line; `app/qa/PACKAGED-APP-EXPORT.md` shows how to drive the EXE.

- **On main, not released:** library updates since 0.28.0 (BCnEncoder.Net 2.3.0, K4os LZ4 Streams 1.3.10,
  WebView2 1.0.4402.50; build side: TypeScript 7.1.2, Vite React plugin 6.3.1, Playwright 1.66.1). BC and LZ4 decoding was
  equal to the old versions on the same generated data (2026-12-23). They ship with the next release; run
  `packaged-app-check.mjs` on that EXE. Mutagen 0.55.0: head parts, form lists and races of one installed game were equal
  under both versions (`VALIDATION.md`, 2026-12-24). Plugins are now always read in the same order; before, two mods that
  change the same race list could give different valid races from one run to the next.

## Layout (since 2026-12-22)

One source tree in `app/`; the version is the first line of `app/VERSION.txt`. Before that, every version
was a copied folder. The old folders are in the tags `v0.24.2`, `v0.24.3`, `v0.25.0-beta.4` and `v0.26.0`.
Never add a version folder again: bump in place and tag.

## Not proven

- No preset has been loaded in RaceMenu and judged by a person.
- Angle photos were checked on renders of an installed head, not on photos of a person.
- No live vision request was sent for 0.27.0.
- Plugins switched off in `plugins.txt` can still show up as head-part choices with Vortex or a direct install.
- `app/qa/synthetic-neutral-portrait.png` has no recorded origin; use `synthetic-face-seed4243.png` in public.

## Dead ends

- Nose depth from an angle photo: a round trip could not recover a known nose.
- Raising `RESPONSE_GAIN` because a result looks generic: it already lands in the range of hand-made presets.
- Robust landmark re-weighting and more re-detections: no gain (`docs/RESEARCH.md`).

## Local only (ignored by Git)

`app/qa/bench/out/` holds bench results and the p1-p5 photo fixtures the RaceMenu checklist names.
`NEXUS-UPLOAD/media-*` holds the page screenshots. `docs/superpowers/` holds old working plans.

## Next

`PLAN.md`.
