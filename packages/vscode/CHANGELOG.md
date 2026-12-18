# Changelog

## Unreleased

## 0.1.7 (2026-12-17)

- Fixed: in VS Code, links in the panel (the website, buying, other tools) did nothing. They now open in your browser after VS Code asks once.

## 0.1.6 (2026-12-17)

- Fixed: the GlotGrid panel did not open in newer DeepSeek Harness versions (0.3.0 and its previews).
- Inside Claude, GlotGrid no longer sends any usage counts.

## 0.1.5 (2026-12-17)

- Update public repository and issue tracker links to `https://github.com/gifts1912`.

- Free for your first 5 projects, without sign-in. Auditing, scanning, preparing batches and applying translations in the same project within two hours are one use; the built-in example never counts.
- Buying shows the WeChat Pay code at once, also inside Claude and Antigravity. Pro unlocks on payment; linking an email comes afterwards.

## 0.1.4 (2026-12-15)

- Domestic edition detection now selects Domestic (¥3.9 / month, WeChat Pay) whenever Chinese appears anywhere in the OS preferred language list (macOS `AppleLanguages`, Windows `User Profile\Languages` / `LocaleName`, Linux `LANGUAGE`), even when not the primary language, with `navigator.languages` fallback in client scripts.
- Replaced the paywall and account panel bundle link with NoteRecall cross-promotion (`https://www.zhiyuanv.com/noterecall.html`).

## 0.1.3 (2026-12-14)

- Pro is now a subscription: ¥3.9 / month in mainland China (WeChat Pay) or $19.9 / year elsewhere (card), with a 7-day free trial for first-time subscribers; cancel any time. The one-time purchase is no longer sold; earlier one-time purchases remain valid forever.
- The 7-day trial without an account is gone. The built-in demo results stay free, and the subscribe page can be closed.
- Refunds: full refund within 7 days of any charge.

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
