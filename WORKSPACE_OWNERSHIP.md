# FaceForge workspace ownership

- Authoritative project root: this Git working tree (GitHub `SenjuWoo/FaceForge`, `main`).
- Product: a Windows app that turns a photo into an editable RaceMenu preset.
- Source: one tree, `app/`. The version is the first line of `app/VERSION.txt`.
- Rollback: Git tags. The per-version folders used until 2026-12-22 are in the tags `v0.24.2`, `v0.24.3`,
  `v0.25.0-beta.4`, `v0.26.0` and `v0.27.0`. Do not add version folders.
- Read-only: the installed game, mod-manager staging, saves and installed tools.
- State: `STATE.md`. Plan: `PLAN.md`. Decisions: `DECISIONS.md`. Agent entry point: `AGENTS.md`.
