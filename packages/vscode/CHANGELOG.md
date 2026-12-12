# Changelog

## 0.1.2 (2026-12-12)

- CLI, Studio, and the skill report the same score. Unused code keys warn without lowering it. "$10 off" is kept as written.

## 0.1.1 (2026-12-11)

- New store title "i18n Missing Keys & Locale Sync · GlotGrid", with a description and search keywords picked by what people type in each store.
- Refreshed demo GIFs and social preview.
- A missing directory no longer passes with 100, `audit` exits 1 when it fails, one-line exported components are scanned, and the hard-coded string scanner no longer hangs on long lines.

## 0.1.0 (2026-12-09)

- Initial release of **i18n Ally Matrix & Locale Sync · GlotGrid** across VS Code, Open VSX, Cursor, Claude Code, Codex, Antigravity, DeepSeek Harness (`dsh-glotgrid`), and npm (`glotgrid-mcp`).
- Added deterministic 7-format loader & round-trip writer (JSON, YAML, `package.nls*.json`, `locale/*.json`, `.arb`, `.xcstrings`, `strings.xml`).
- Added UI hardcoded string scanner, 6-gate release validator (`0..100` score), and `<1,500`-token glossary-locked batch sync.
- Added interactive bilingual GlotGrid Localization Studio UI with 1-click zero-file demo (`?demo=1`).
