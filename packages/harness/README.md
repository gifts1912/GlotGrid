# i18n Missing Keys & Locale Sync · GlotGrid (`dsh-glotgrid`)

Local-first i18n ally matrix, hardcoded UI string scanner & 6-gate locale sync for DeepSeek Harness (`dsh`).

- Supports JSON, YAML, VS Code `package.nls*.json`, DSH `locale/*.json`, Flutter `.arb`, Apple `.xcstrings`, and Android `strings.xml`
- 6 deterministic release checks (`MISSING_KEY`, `ORPHAN_KEY`, `PLACEHOLDER_MISMATCH`, `LENGTH_BUDGET_OVERFLOW`, `GLOSSARY_VIOLATION`, `STALE_TRANSLATION`)
- `<1,500`-token glossary-locked translation batches with safe round-trip writeback
- Audits, hardcoded-string scans and translation batches are free, without sign-in and without a usage limit. Writing translations back is free for 20 per project (counted per key and language; rewriting one is free). Writing back more than 20 translations per project needs Pro. Pro is ¥19.9 lifetime (7-day full refund) in mainland China or $5 lifetime (7-day full refund) elsewhere

Homepage: https://zhiyuanv.com/glotgrid.html

To open it without a file, click “+” in the right sidebar and pick the **GlotGrid** card.
