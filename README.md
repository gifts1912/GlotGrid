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
- Free: Audits, hardcoded-string scans and translation batches are free, without sign-in and without a usage limit. Writing translations back is free for 20 per project (counted per key and language; rewriting one is free). The built-in example in the Studio is always free.
- Pro: writing back more than 20 translations per project needs Pro. ¥19.9 one-time lifetime in mainland China (WeChat Pay; the payment code is shown at once and Pro unlocks on payment) or $5 one-time lifetime elsewhere (card), both. Earlier purchases remain valid forever.
- Homepage: https://zhiyuanv.com/glotgrid.html · Issues: https://github.com/gifts1912/GlotGrid/issues

<!-- related-plugins:start (generated by scripts/sync-related-plugins.mjs; edit scripts/related-plugins.json instead) -->
## More plugins from Zhiyuan Vision · 同作者的其他插件

Free and paid DeepSeek Harness / VS Code / Cursor / Claude Code plugins from the same team. If this one helps, a ⭐ on its repository helps others find it. 同一团队的其他插件，觉得有用欢迎到仓库点个 ⭐。

- **[AI Notes & To-Do for Focus · NoteHandoff](https://github.com/gifts1912/ai-notes-memo-todo-agent-task-manager-notehandoff)** — AI笔记·待办·任务交接 · NoteHandoff
- **[Markdown Mindmap · Inkmap](https://github.com/gifts1912/markdown-mindmap-inkmap)** — Markdown 思维导图 · Inkmap
- **[AI Humanizer & Chinese Rewrite · PlainTone](https://github.com/gifts1912/ai-humanizer-chinese-rewrite-plaintone)** — 去AI味改写与文章润色 · PlainTone
- **[AI Slop UI Linter & WCAG Contrast · DomCraft](https://github.com/gifts1912/frontend-ui-design-linter-domcraft)** — 前端去AI味与UI规范检查 · DomCraft
- **[Git Diff Review & Split Commit · ClaimDiff](https://github.com/gifts1912/ClaimDiff)** — AI代码审查与Git拆分提交 · ClaimDiff
- **[AI Chat History & Session Handoff · WarmPass](https://github.com/gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass)** — AI 对话历史续聊与会话迁移 · WarmPass

<details>
<summary>All 64 plugins · 全部 64 个插件</summary>

- **[Visual Regression & E2E Testing · ProofStage](https://github.com/gifts1912/ProofStage)** — 视觉回归测试与截图对比 · ProofStage
- **[Visual Data Pipeline & DAG Workflow · WireDag](https://github.com/gifts1912/WireDag)** — 可视化工作流与数据管道增量重跑 · WireDag
- **[Token Cost Estimate & Budget Limit · TokenLid](https://github.com/gifts1912/token-cost-budget-limit-tokenlid)** — Token费用预估与预算止损 · TokenLid
- **[Undo Delete & File Snapshot · UndoVault](https://github.com/gifts1912/undo-delete-file-snapshot-undovault)** — AI误删恢复与文件快照回滚 · UndoVault
- **[Secret Scan & SBOM License Check · ShipShield](https://github.com/gifts1912/ShipShield)** — 密钥泄露检查与代码安全扫描 · ShipShield
- **[Codebase Graph & Blast Radius · ArchLens](https://github.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens)** — 代码依赖图与改动影响分析 · ArchLens
- **[ER Diagram & SQL Migration Risk · SchemaDock](https://github.com/gifts1912/SchemaDock)** — 数据库ER图与SQL迁移风险检查 · SchemaDock
- **[Citation & Reference Checker · CiteProof](https://github.com/gifts1912/citation-reference-checker-citeproof)** — 参考文献核查与虚假引用检查 · CiteProof
- **[Duplicate Invoice & Expense Report · InvoSift](https://github.com/gifts1912/invoice-duplicate-expense-report-invosift)** — 电子发票查重与报销表 · InvoSift
- **[Thesis Defense PPT & Slides · DefenseDeck](https://github.com/gifts1912/thesis-defense-ppt-defensedeck)** — 论文答辩PPT与开题报告PPT · DefenseDeck
- **[Research Paper & PDF Translator · PaperLucid](https://github.com/gifts1912/pdf-translator-research-paper-translation-bilingual-paperlucid)** — 英文论文翻译与PDF文献翻译 · PaperLucid
- **[Journal Figure & Three-Line Table · PaperPlot](https://github.com/gifts1912/scientific-figure-three-line-table-paperplot)** — 论文作图与三线表 · PaperPlot
- **[Thesis Format & Word Template · ThesisFit](https://github.com/gifts1912/thesis-format-word-template-thesisfit)** — 毕业论文排版与论文格式调整 · ThesisFit
- **[Resume Optimizer & JD Match · CVTailor](https://github.com/gifts1912/resume-optimizer-jd-match-cvtailor)** — 简历优化与JD岗位匹配 · CVTailor
- **[Payslip Generator & Payroll Split · PaySlice](https://github.com/gifts1912/payslip-payroll-split-payslice)** — 工资条拆分与工资表加密 · PaySlice
- **[Exam Paper Maker & Quiz Builder · ExamPress](https://github.com/gifts1912/exam-paper-quiz-builder-exampress)** — 试卷排版与题库组卷 · ExamPress
- **[Official Document Format & Gongwen · RedMast](https://github.com/gifts1912/gongwen-official-document-format-redmast)** — 公文排版与公文格式检查 · RedMast
- **[Tender Compliance & Bid Checker · BidMatch](https://github.com/gifts1912/tender-bid-checker-bidmatch)** — 标书检查与投标文件响应核对 · BidMatch
- **[Grade Analysis & Student Comments · GradeNote](https://github.com/gifts1912/grade-analysis-student-comments-gradenote)** — 成绩分析与学生评语生成 · GradeNote
- **[Shenlun Essay Grading & Feedback · ScoreLens](https://github.com/gifts1912/shenlun-essay-grading-scorelens)** — 申论批改与采分点分析 · ScoreLens
- **[WeChat Markdown & Article Format · WeLayout](https://github.com/gifts1912/wechat-markdown-article-format-welayout)** — 公众号排版与Markdown转公众号 · WeLayout
- **[Content Repurpose & Cross-Post · CrossPost](https://github.com/gifts1912/multi-platform-content-repurpose-crosspost)** — 一稿多发与公众号转小红书 · CrossPost
- **[Banned Words & Ad Compliance · PostGuard](https://github.com/gifts1912/banned-words-ad-compliance-postguard)** — 违禁词检测与广告法极限词 · PostGuard
- **[Writing Style & Content Analytics · PenPrint](https://github.com/gifts1912/writing-style-content-analytics-penprint)** — 写作风格学习与账号复盘 · PenPrint
- **[Sponsored Script & Brief Checker · BriefCheck](https://github.com/gifts1912/sponsored-script-brief-checker-briefcheck)** — 商单脚本检查与Brief核对 · BriefCheck
- **[Video to Notes & Lecture Notes · LectureTrace](https://github.com/gifts1912/video-to-notes-lecture-notes-course-summary-lecturetrace)** — 网课笔记与视频转讲义 · LectureTrace
- **[PDF, Word, Excel & PPT Viewer · DocPeek](https://github.com/gifts1912/pdf-word-excel-ppt-docx-wps-office-document-viewer-preview-docpeek)** — Office文档预览与PDF预览 · DocPeek
- **[Image Viewer & GIF Player · PixPeek](https://github.com/gifts1912/image-photo-viewer-gif-player-psd-raw-pixpeek)** — 图片查看器与动图播放 · PixPeek
- **[Video Player & Audio Player · PlayPeek](https://github.com/gifts1912/video-audio-music-media-player-preview-playpeek)** — 视频播放器与音乐播放器 · PlayPeek
- **[Excel Data Cleaning & Pivot · SheetForge](https://github.com/gifts1912/SheetForge)** — Excel表格数据清洗与数据透视表 · SheetForge
- **[API Contract Drift & OpenAPI Mock · PactPulse](https://github.com/gifts1912/PactPulse)** — 接口调试与前后端联调 · PactPulse
- **[AI Refactor & Regression Guard · KeepFix](https://github.com/gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix)** — AI代码重构防回归与Bug修复保护 · KeepFix
- **[Software Copyright & Source Code · CopyReg](https://github.com/gifts1912/software-copyright-ruanzhu-copyreg)** — 软著申请材料与软著源代码整理 · CopyReg
- **[Figma to Code & Design QA · MockMend](https://github.com/gifts1912/figma-to-code-design-qa-mockmend)** — 设计稿还原度检查与Figma转代码 · MockMend
- **[PDF Binder & Bookmarks · DossierKit](https://github.com/gifts1912/pdf-binder-bookmarks-dossierkit)** — 职称评审材料组卷与PDF合并 · DossierKit
- **[Grant Proposal & Checklist · GrantProof](https://github.com/gifts1912/grant-proposal-review-grantproof)** — 基金申请书检查与形式审查 · GrantProof
- **[Research Flowchart & PPTX · ResearchMap](https://github.com/gifts1912/research-flowchart-pptx-researchmap)** — 科研技术路线图与可编辑PPT · ResearchMap
- **[Manuscript Data & Excel Check · DataProof](https://github.com/gifts1912/manuscript-data-check-dataproof)** — 论文数据核对与表文一致性检查 · DataProof
- **[Grant Budget & Justification · GrantBudget](https://github.com/gifts1912/grant-budget-calculator-grantbudget)** — 科研经费预算与预算说明 · GrantBudget
- **[Grant Number & Funding Check · GrantTrack](https://github.com/gifts1912/grant-number-funding-check-granttrack)** — 基金号核对与科研成果核验 · GrantTrack
- **[Statistics Check & P-value Review · StatProof](https://github.com/gifts1912/p-value-statistics-check-statproof)** — 论文统计复核与p值复算 · StatProof
- **[Scheduled Task Monitor · RunWatch](https://github.com/gifts1912/runwatch)** — 定时任务巡检 · RunWatch
- **[Word Mail Merge · BatchDoc](https://github.com/gifts1912/batchdoc)** — Word 批量套打 · BatchDoc
- **[Disk Space Monitor · DiskRadar](https://github.com/gifts1912/diskradar)** — 磁盘空间监控 · DiskRadar
- **[Assignment Submission Tracker · CollectCheck](https://github.com/gifts1912/collectcheck)** — 作业收交统计 · CollectCheck
- **[Manuscript Revision Review · RevisionCheck](https://github.com/gifts1912/revisioncheck)** — 论文返修核查 · RevisionCheck
- **[MCP Configuration Audit · ToolScope](https://github.com/gifts1912/toolscope)** — MCP 工具配置诊断 · ToolScope
- **[Agent Approval Inbox · ActionInbox](https://github.com/gifts1912/actioninbox)** — 智能体审批收件箱 · ActionInbox
- **[Demo Video Maker & Screen Recorder · DemoRedo](https://github.com/gifts1912/product-demo-video-maker-screen-recorder-demoredo)** — 产品演示视频制作与自动录屏 · DemoRedo
- **[Citation Impact Report · CiteFolio](https://github.com/gifts1912/citation-impact-report-citefolio)** — 论文查引与引用报告 · 引证簿 CiteFolio
- **[Next Prompt & Tab Completion · PromptWake](https://github.com/gifts1912/next-prompt-prediction-tab-completion-promptwake)** — 提示词预测与Tab补全 · PromptWake
- **[Lab Reports & Word Templates · LabReport](https://github.com/gifts1912/labreport)** — 实验报告整理与Word模板回填 · LabReport
- **[Equation Numbers & References · FormulaCheck](https://github.com/gifts1912/formulacheck)** — 公式编号与交叉引用检查 · FormulaCheck
- **[Thesis Consistency & Abstracts · ThesisSync](https://github.com/gifts1912/thesissync)** — 论文一致性检查与中英文摘要核对 · ThesisSync
- **[Mermaid to PPT & SVG · FigureBridge](https://github.com/gifts1912/figurebridge)** — Mermaid转PPT与流程图 · FigureBridge
- **[Project Defense & Code Map · ProjectDefense](https://github.com/gifts1912/projectdefense)** — 毕业设计答辩与源码核对 · ProjectDefense
- **[Reviewer Replies & Revisions · TutorReply](https://github.com/gifts1912/tutorreply)** — 盲审意见回复与论文修改说明 · TutorReply
- **[Research Code Packaging · ReproPack](https://github.com/gifts1912/repropack)** — 数学建模提交与科研代码打包 · ReproPack

</details>
<!-- related-plugins:end -->
