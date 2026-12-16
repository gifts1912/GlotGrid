---
name: glotgrid
description: Audit multi-format i18n locale matrices across 6 release gates, scan TSX/JSX/Vue/HTML UI source for hardcoded strings, prepare <1,500-token glossary-locked translation batches, and validate round-trip locale writeback.
---

# i18n Missing Keys & Locale Sync · GlotGrid

GlotGrid enforces deterministic localization quality across **JSON**, **YAML**, **VS Code `package.nls*.json`**, **DeepSeek Harness `locale/*.json`**, **Flutter `.arb`**, **Apple `.xcstrings`**, and **Android `strings.xml`**.

## 1. Six Deterministic Release Gates (0–100 Score)

1. **`MISSING_KEY`**: Key present in base locale, missing or empty in a target locale.
2. **`ORPHAN_KEY`**: Key present in a target locale (absent from base) or unused in scanned UI code.
3. **`PLACEHOLDER_MISMATCH`**: Verify `{name}`, `{{count}}`, `%s`, `%d`, `$1`, `<0>...</0>`, and `%KEY%` tokens match verbatim between source and translation.
4. **`LENGTH_BUDGET_OVERFLOW`**: Enforce explicit character limits (e.g. `<= 15`, `<= 30`) and flag `> 2.2x` length expansion.
5. **`GLOSSARY_VIOLATION`**: Lock brand names and forbid unwanted translations.
6. **`STALE_TRANSLATION`**: Detect base string edits via SHA-256 fingerprint drift.

## 2. Compact Glossary-Locked Translation Batches (< 1,500 Tokens)

When translating missing or stale keys, structure work into compact `<glotgrid_batch>` chunks under 1,500 tokens listing source string, required placeholder tokens, character budget, and glossary constraints. Never overwrite target locale files if any placeholder token or locked glossary term fails validation.

## Documentation & Studio UI

Full documentation, multi-format CLI/IDE integrations, and interactive Localization Studio: https://zhiyuanv.com/glotgrid.html and https://github.com/gifts1912/GlotGrid.
