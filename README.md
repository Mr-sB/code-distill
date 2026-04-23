# code-distill

> Deep codebase distillation into a layered `.distill/` knowledge base for AI cold-start context.

**Pure LLM analysis. Zero external dependencies. For Claude Code.**

## What it does

Distills any codebase into an **INDEX.md cold-start router + domain-organized detail files**, structured around the project's own natural module boundaries.

```
.distill/
├── INDEX.md                         ← Cold-start router (< 2000 tokens)
├── [domain1]/                       ← Mirrors the project's real module boundaries
│   ├── [topic-a].md                 ← One focused topic per file
│   └── [topic-b].md
├── [domain2]/
│   ├── [topic-c].md
│   └── ...
└── ...
```

Domains emerge from the codebase itself — not a fixed template. Example mappings:

| Project type | Typical domains |
|---|---|
| Unity game | 架构/, 框架/, UI/, 网络/, 业务/, SDK/, 编码规范/ |
| Web fullstack | architecture/, frontend/, backend/, api/, database/ |
| Microservices | one subdirectory per service |
| SDK / library | core/, api/, integrations/, examples/ |

### Key differentiators

- **Zero dependencies** — pure LLM analysis, no Python/tree-sitter/AST tools needed
- **Domain-based structure** — directories mirror the project's own module boundaries, not a generic 8-file template
- **On-demand loading** — INDEX.md routing table tells AI exactly which files to load per task type
- **Provenance tracking** — every claim traces back to source file + line number
- **Real code examples** — extracted from actual source, never invented
- **Atomic writes** — all-or-nothing output, no half-baked results

## Install

### As a Claude Code plugin

```bash
git clone https://github.com/[your-org]/code-distill.git ~/.claude/plugins/code-distill
```

### Personal skill (manual)

```bash
git clone https://github.com/[your-org]/code-distill.git /tmp/code-distill

# Copy skill
cp -r /tmp/code-distill/skills/code-distill ~/.claude/skills/

# Copy slash command (optional)
mkdir -p ~/.claude/commands
cp /tmp/code-distill/commands/distill.md ~/.claude/commands/
```

### Per-project install

```bash
# From your project root
mkdir -p .claude/skills .claude/commands
cp -r /path/to/code-distill/skills/code-distill .claude/skills/
cp /path/to/code-distill/commands/distill.md .claude/commands/
```

## Usage

### Full distillation

```
/distill
```

Analyzes the entire codebase and generates `.distill/` with INDEX.md and domain subdirectories.

### Distill a specific directory

```
/distill src/core
```

### Incremental update

```
/distill --update
```

Only regenerates files affected by recent git changes.

### Manual activation

If the slash command isn't available:

```
Please use the code-distill skill to distill this project.
```

## How it works

### Four-phase protocol

```
SCAN ──→ ANALYZE ──→ SYNTHESIZE ──→ EMIT
```

1. **SCAN** — Quick survey: tech stack, directory skeleton, entry points. Core output: **domain split plan** — determines `.distill/` subdirectory structure from the project's own boundaries.
2. **ANALYZE** — Deep reading domain by domain, extracting real code examples, API signatures, and design decisions with source references.
3. **SYNTHESIZE** — Cross-validate across domains, resolve contradictions, draft final content and INDEX.md routing table.
4. **EMIT** — Atomic write to `.distill/` via staging in `.distill/.tmp/`.

### Domain-based organization

The SCAN phase determines the domain split — it is never a preset template. Each domain maps to one subdirectory. Each file within a domain covers a single focused topic (framework mechanism, business flow, coding convention, etc.) and stays under 300 lines.

### INDEX.md routing table

The generated INDEX.md includes a task-type routing table derived from the project's actual development scenarios:

```markdown
## AI 冷启动路由表

| 任务类型 | 加载文件 |
|---------|---------|
| 新增业务模块 | 架构/分层架构.md, 框架/事件系统.md, 编码规范/命名规范.md |
| 排查网络问题 | 网络/协议栈.md, 网络/消息格式.md |
| 新增 UI 界面 | UI/组件系统.md, UI/布局规范.md |
```

Task types are inferred from the codebase — not copied from a generic template.

## After distillation

Add this to your `CLAUDE.md` or `AGENTS.md`:

```markdown
如果仓库中存在 .distill/INDEX.md，每次会话开始时先阅读它。
INDEX.md 末尾的路由表会指引你按任务类型加载所需的详细蒸馏文件。
不要以"任务简单"为由跳过 — 蒸馏文件的存在就是为了避免重复探索。
```

## Project structure

```
code-distill/
├── .claude-plugin/
│   └── plugin.json              ← Plugin metadata
├── skills/
│   └── code-distill/
│       ├── SKILL.md             ← Main skill definition
│       └── references/
│           ├── phase-protocol.md    ← 4-phase execution blueprint
│           └── output-schema.md     ← Output file schemas + validation
├── commands/
│   └── distill.md               ← /distill slash command
├── README.md
└── .gitignore
```

## Design inspiration

This skill draws design ideas from:

- [Nexus-skills](https://github.com/Haaaiawd/Nexus-skills) — PROBE protocol, INDEX.md as cold-start router, provenance tracking
- [Graphify](https://github.com/safishamsi/graphify) — knowledge graph approach to codebase understanding
- [Codemap](https://github.com/JordanCoin/codemap) — project brain concept, context delivery

Key differences from Nexus: zero dependencies (no Python/tree-sitter), domain-based directory structure (not fixed 8 files), deeper semantic analysis (usage examples + best practices), pure concern-dimension splitting.

## License

MIT
