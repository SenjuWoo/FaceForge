# FaceForge state

- **In the tree:** 0.28.0, the move from .NET 8 to .NET 10 (support for .NET 8 ended in November 2026). Built, tested
  and run unpackaged on a real install; not packaged and not released.
- **Released:** 0.27.0, tag `v0.27.0`, GitHub Latest. Rollback: `v0.26.0`.
- **Release files:** EXE 125,445,990 bytes, SHA-256 `38967EDE43524C88683F70C8559A92AFDB8F049680B59C3A0F2FC495514E51C1`;
  ZIP 118,566,624 bytes, SHA-256 `8172DC6000F2A3556011AC3F8854A0D191C5B6CA7A4A220A2DD3D9870F35DDA3`.
- **What it is:** a Windows app (React + WebView2 in WPF, .NET 10) that turns a photo into an editable
  RaceMenu preset. It has no command line; `app/qa/PACKAGED-APP-EXPORT.md` shows how to drive the EXE.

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
