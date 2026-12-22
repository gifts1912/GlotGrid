# i18n Missing Keys & Locale Sync · GlotGrid

**i18n missing keys and locale sync: find missing translations, broken placeholders and hardcoded strings in JSON, YAML, Flutter ARB, .xcstrings and strings.xml, then let your AI agent translate gaps in batches. Local, in VS Code and Cursor.**

## Features

- **7-Format Deterministic Loader & Round-Trip Writer**: Nested/flat JSON, YAML, VS Code `package.nls*.json`, DeepSeek Harness `locale/*.json`, Flutter `.arb`, Apple `.xcstrings`, and Android `strings.xml` — preserving key ordering and metadata.
- **Hardcoded UI String Scanner**: Scans `.tsx`, `.jsx`, `.vue`, `.html`, and `.ts` for unlocalized visible text and `title`/`placeholder`/`aria-label`/`alt` props while ignoring imports, CSS utility classes, URLs, symbols, and `console.*`, suggesting semantic dot-keys.
- **6 Release Integrity Gates (0–100 Score)**:
  1. `MISSING_KEY`
  2. `ORPHAN_KEY`
  3. `PLACEHOLDER_MISMATCH` (`{name}`, `{{count}}`, `%s`, `%d`, `$1`, `<0>...</0>`, `%KEY%`)
  4. `LENGTH_BUDGET_OVERFLOW` (explicit char budgets & `> 2.2x` expansion checks)
  5. `GLOSSARY_VIOLATION` (locked terms & forbidden translations)
  6. `STALE_TRANSLATION` (SHA-256 base fingerprint drift via `.glotgrid-lock.json`)
- **`<1,500`-Token Glossary-Locked Batching & Safe Writeback**: Generates compact `<glotgrid_batch>` chunks and refuses writeback if placeholder or glossary checks fail.
- **100% Local & Zero Cloud LLM Cost**: Runs deterministically on Node.js >= 24.

## Commands

- **GlotGrid: Open Localization Studio** (`glotgrid.openStudio`)
- **GlotGrid: Run 6-Gate i18n Audit** (`glotgrid.auditWorkspace`)
- **GlotGrid: Rate 5 Stars ⭐** (`glotgrid.rateExtension`)

## Privacy & Pricing

- 100% local processing; source files and locale bundles never leave your machine.
- Audits, hardcoded-string scans and translation batches are free, without sign-in and without a usage limit. Writing translations back is free for 20 per project (counted per key and language; rewriting one is free). Writing back more than 20 translations per project needs Pro. Pro is a one-time purchase: ¥19.9 lifetime in mainland China (WeChat Pay) or $5 lifetime elsewhere (card), both with a 7-day full refund.
- Homepage: https://zhiyuanv.com/glotgrid.html · Privacy: https://zhiyuanv.com/software.html#glotgrid-privacy
