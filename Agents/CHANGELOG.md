# Agent Documentation Changelog

## 2026-11-20 — Initial documentation set

- Added the missing root `Agents/` directory required by `AGENTS.md`.
- Added current project context, codebase structure, coding rules, development status, architecture, WASM guide, and this changelog.
- Documented the current online/offline/server architecture from the repository's `main` branch.
- Recorded the discrepancy between the README's generated-WASM statement and the tracked `Website/pkg/` output/CI workflow.
- No application source code or runtime behavior was changed.

## 2026-11-21 — Updated Manage and TNT icons

- Replaced the custom-material manager gear with `assets/Manage.svg`.
- Replaced the TNT material's text glyph with `assets/elements/tnt.svg`.
- Updated the offline generator to inline both SVGs and include them in the offline build hash.
