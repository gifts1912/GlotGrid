# i18n Missing Keys & Locale Sync · GlotGrid

[![gifts1912/GlotGrid MCP server](https://glama.ai/mcp/servers/gifts1912/GlotGrid/badges/score.svg)](https://glama.ai/mcp/servers/gifts1912/GlotGrid)

> **Local-first i18n ally matrix, hardcoded UI string scanner & 6-gate locale sync for Cursor, Claude Code, Codex, DeepSeek Harness, VS Code, and Antigravity — audit 7 localization formats and sync missing keys in `<1,500`-token glossary-locked batches with zero cloud LLM cost.**

![GlotGrid Demo](assets/demo-glotgrid-en.gif)

## Features

Before every multilingual release, three failures keep slipping through: silent missing or stale keys, broken `{count}` / `%s` / `<0>...</0>` placeholders, and tens of thousands of wasted tokens from pasting whole locale files into chat.

GlotGrid runs 100% locally on Node.js >= 22:

- **7 Localization Formats (Round-Trip Key-Order Preserving)**:
  - Nested & flat **JSON** (`locales/*.json`)
  - **YAML** (`locales/*.yml`, `locales/*.yaml`)
  - **VS Code** `package.nls.json` & `package.nls.*.json`
  - **DeepSeek Harness** `locale/*.json`
  - **Flutter** `.arb` (preserves `@@locale` and `@key` metadata)
  - **Apple Xcode** `.xcstrings` (preserves `sourceLanguage`, `comments`, and sibling locales)
  - **Android** `res/values*/strings.xml` (preserves XML escaping and ordering)
- **Hardcoded UI String Scanner**: Scans `.tsx`, `.jsx`, `.vue`, `.html`, and `.ts` visible UI text plus `title`, `placeholder`, `aria-label`, and `alt` attributes while filtering `import` paths, Tailwind classes, URLs, and `console.*` logs.
- **6 Deterministic Release Gates (`0–100` Score)**:
  1. `MISSING_KEY` — Base key missing or blank in target locale
  2. `ORPHAN_KEY` — Target key absent from base locale or unused in code
  3. `PLACEHOLDER_MISMATCH` — Verifies `{name}`, `{{count}}`, `%s`, `%d`, `$1`, `<0>...</0>`, `%KEY%`
  4. `LENGTH_BUDGET_OVERFLOW` — Enforces hard char caps (e.g. `<= 15`, `<= 30`) and flags `> 2.2x` expansion
  5. `GLOSSARY_VIOLATION` — Enforces locked brand/domain terms and forbidden translations
  6. `STALE_TRANSLATION` — Detects base string drift via SHA-256 fingerprints in `.glotgrid-lock.json`
- **`<1,500`-Token Glossary-Locked Batches**: Emits compact `<glotgrid_batch>` chunks and validates every placeholder, glossary lock, and char budget before writing back to disk.

## Install

### DeepSeek Harness (`dsh`)

```bash
dsh plugin --profile web add dsh-glotgrid
```

### Claude Code / Codex / Cursor / Antigravity (CLI + MCP)

```bash
npx -y glotgrid-mcp@latest install --hosts claude-code
npx -y glotgrid-mcp@latest install --hosts codex
npx -y glotgrid-mcp@latest install --hosts cursor
npx -y glotgrid-mcp@latest install --hosts antigravity
```

Or configure MCP directly:

```json
{
  "mcpServers": {
    "glotgrid": {
      "command": "npx",
      "args": ["-y", "glotgrid-mcp@latest", "mcp"]
    }
  }
}
```

### VS Code / Cursor / Windsurf / TRAE

Install **i18n Missing Keys & Locale Sync · GlotGrid** (`inkmap.glotgrid-vscode`) from the VS Code Marketplace or Open VSX.

## Example

Run a local 6-gate audit, scan UI components for hardcoded strings, or open the interactive Localization Studio:

```bash
npx glotgrid-mcp audit --workspace . --json
npx glotgrid-mcp scan --workspace .
npx glotgrid-mcp batch --workspace . --locales ja,de
npx glotgrid-mcp serve --open
```

When missing or stale translations are detected, GlotGrid generates a compact `<glotgrid_batch>` payload under 1,500 tokens with locked placeholder and brand constraints, then validates every translated string on writeback.

### Team Git `pre-commit` & Lefthook Gate

Drop this 5-line gate in `lefthook.yml` (or `.husky/pre-commit`) so broken `{placeholder}` variables or missing locale keys are blocked before commit:

```yaml
pre-commit:
  commands:
    glotgrid:
      run: npx -y glotgrid-mcp@latest audit --workspace .
```

```bash
# .husky/pre-commit
npx -y glotgrid-mcp@latest audit --workspace .
```

## Configuration

Optional workspace configuration and lock metadata:

- `.glotgrid-lock.json`: Tracks SHA-256 base string fingerprints so edits in the base locale automatically flag stale translations across all target locales.
- **Length Budgets & Glossary Locks**: Pass `budgets` (for example `{"red_skill_name": 15}`) and `glossary` rules (`mustKeep`, `forbidden`) via MCP tool arguments (`glotgrid_audit`, `glotgrid_prepare_batch`) or the Studio UI.
- **MCP Tools**: `glotgrid_audit`, `glotgrid_scan_hardcoded`, `glotgrid_prepare_batch`, `glotgrid_apply_translations`, and `glotgrid_open`.

## Pricing & Privacy

- 100% local processing; source code and locale bundles never leave your machine.
- Try before you subscribe: the built-in example in the Studio runs without Pro and without signing in, so you see the full 6-gate audit, coverage heatmap, translation matrix and hard-coded string scan first. Checking your own project, preparing batches and applying translations need Pro.
- Pro subscription: ¥3.9 / month in mainland China (WeChat Pay) or $19.9 / year elsewhere (card), renewing automatically. New subscribers get a 7-day free trial after signing in and subscribing (nothing is charged until day 7); cancel any time and keep access to the end of the paid period. Earlier one-time purchases remain valid forever.
- Homepage: https://zhiyuanv.com/glotgrid.html · Issues: https://github.com/gifts1912/GlotGrid/issues

---

## More Local-First Tools by Zhiyuan Vision

- **[AI Notes, Memo & Second Brain · NoteRecall](https://www.zhiyuanv.com/en/noterecall.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/NoteRecall)) — Native macOS, Windows & Linux desktop app + local `stdio` MCP server. Keep plain-text Markdown notes in `~/NoteRecall` and your own LLM API keys strictly in `~/.noterecall` (zero cloud upload, GDPR / UK-GDPR / PIPEDA / PDPA friendly), with confirm-before-filing capture, per-item TODO progress, and character-verified date-cited Q&A (`brew install --cask gifts1912/tap/noterecall`).
- **[Inkmap](https://www.zhiyuanv.com/en/inkmap.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/InkMap)) — Two-way editable Markdown mind map, logic chart & Mermaid visual canvas.
- **[ClaimDiff](https://www.zhiyuanv.com/en/claimdiff.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/ClaimDiff)) — Feature-grouped AI git diff verification & split-commit studio.
- **[WarmPass](https://www.zhiyuanv.com/en/warmpass.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/WarmPass)) — Cross-agent (<1,500-token) live coding session handoff across Cursor, Claude Code, Codex & Antigravity.

