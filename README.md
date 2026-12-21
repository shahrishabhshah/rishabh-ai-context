# rishabh-ai-context

[![npm version](https://img.shields.io/npm/v/rishabh-ai-context.svg)](https://www.npmjs.com/package/rishabh-ai-context)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node](https://img.shields.io/badge/node-%3E%3D18-brightgreen)](package.json)

**One command** to index your Node / Express / React / Next.js / NestJS app and give every AI IDE **token-efficient context**, a built-in **`ctx` MCP server**, concept **flows**, and **8 security audit** packs.

> Built by **[Rishabh Shah](https://www.linkedin.com/in/rishabh-shah-ai-expert/)** · MIT License · [npm](https://www.npmjs.com/package/rishabh-ai-context) · **Star this repo** if it saves you tokens on real projects

One command that reads a Node / Express / EJS / React / Next.js / NestJS project and generates a **token-efficient AI context layer** shared by Cursor, Claude Code, Antigravity, Copilot, Windsurf and any `AGENTS.md` tool.

```bash
cd /path/to/your-app
npm install rishabh-ai-context --save-dev
npm exec -- rishabh-ai-context init    # adds npm run ai:* scripts to package.json
npm run ai:doctor
npm run ai:update                      # after code changes
npm run ai:audit
npm exec -- rishabh-ai-context hook     # optional git pre-commit
```

**Prefer npm over npx:** after install use `npm exec -- rishabh-ai-context <cmd>` or `npm run ai:init|update|doctor|audit|security`. MCP in IDEs defaults to `npm exec` (use `--npx` on init to force npx).

**All commands (plain English + flow diagrams):** [docs/COMMANDS.md](docs/COMMANDS.md) · Terminal: `npm exec -- rishabh-ai-context help`  
**“How many tokens saved?” / “Was it useful?”** → [FAQ in docs/COMMANDS.md](docs/COMMANDS.md#faq-how-many-tokens-did-you-save) · shown after `update` (`Tokens:` + `stats` + `doctor`)

### Verify npm install

After publish, confirm the registry and your local install (from any folder):

```bash
npm view rishabh-ai-context version
npm install rishabh-ai-context --save-dev
npm exec -- rishabh-ai-context help
```

To pin a specific release: `npm install rishabh-ai-context@0.1.6 --save-dev` (replace with the version from `npm view`).

### Upgrade from an old version

`npm run ai:update` rebuilds **your app’s** `.ai/` — it does **not** update the npm package. To get a newer **tool** release:

```bash
npm view rishabh-ai-context version
npm install rishabh-ai-context@latest --save-dev
npm exec -- rishabh-ai-context update
npm run ai:doctor
```

### `npm error could not determine executable to run`

Your log shows `npm exec -- rishabh-ai-context`. The `--` tells npm to run a **local binary** from `node_modules/.bin`. If the package is not installed there, npm cannot find an executable.

| Use | Avoid |
|-----|--------|
| `npm i rishabh-ai-context` then `npm exec -- rishabh-ai-context init` | `npm exec -- rishabh-ai-context` with wrong `--` placement |
| `npm run ai:init` after first init | Bare `npx` when install/network is broken — use npm scripts |
| `npm exec -y --package=rishabh-ai-context -- rishabh-ai-context init` (no install) | `npm exec -- rishabh-ai-context` before `npm i` in that folder |

## What it generates

```
.ai/                      single source of truth (commit it)
  context.md              project map: stack, commands, modules, routes, models, env, conventions (~1-3k tokens)
  modules/<name>.md       one file per module/feature: files, symbols+lines, routes, deps, used-by
  flows/                  concept traces: route → controller → service → model (import-following)
  routes.md  db-schema.md parsed from code (Express, Nest, Next app/pages; Prisma, TypeORM, Mongoose, Sequelize)
  security-report.md      secret scan + .env deny checks for agents
  audits/                 8 read-only security audits (prompts + static findings)
    prompts/              full agent prompts (secrets, OWASP, infra, IAM, API, files, fintech, LLM)
    reports/              masked findings with file:line, severity, remediation
  index.json              machine index used by the MCP server
  notes.md                YOUR notes - never overwritten, inlined into context.md
  mcp.md                  installed + recommended MCP servers
AGENTS.md                 core rules + module map   (Antigravity, Codex, Cursor, others)
CLAUDE.md                 imports AGENTS.md + .ai/context.md
.claude/                  skills/, commands/, settings.json (denies node_modules/lockfiles/.env reads)
.cursor/                  rules/ (glob-scoped per module + per stack), mcp.json, .cursorignore
.agents/                  skills/, workflows/, mcp_config.json           (Antigravity)
.github/copilot-instructions.md   .vscode/mcp.json   .windsurf/rules/
.mcp.json                 Claude Code MCP config
```
Existing files are never clobbered: `AGENTS.md`, `CLAUDE.md`, `copilot-instructions.md`, `.cursorignore` get a marked `rishabh-ai-context` block; JSON configs are merged (your other MCP servers stay).

## Built-in MCP server `ctx` (zero dependencies)

| tool | purpose |
|---|---|
| `get_context` | project map or one module file |
| `search_files` | ranked search over paths, symbols, summaries, routes |
| `find_symbol` / `read_symbol` | locate and read ONE function/class/method |
| `read_lines` | capped line range |
| `explain_file` | exports, symbols+lines, imports, importers, routes, env, models |
| `trace_deps` | imports / importers graph, depth 1-3 (impact analysis) |
| `get_routes`, `db_schema` | routes and models parsed from code |
| `grep_code` | literal/regex search (last resort) |
| `refresh_index` | rebuild `.ai/` |

Also auto-installed: `context7` (live library docs). Opt-in catalog (`npx rishabh-ai-context mcp list|add <name>`): `db-postgres`, `db-mysql`, `db-sqlite`, `db-mongodb`, `db-prisma`, `playwright`, `sequential-thinking`, `filesystem`. DB servers ship with `EDIT_ME` placeholders: use a read-only DB user.

## Security audits (prompts 1–8)

`init` / `update` generate `.ai/audits/` and IDE skills `audit-secrets` … `audit-llm` with your eight read-only audit prompts. Static regex scanning fills `reports/*-findings.md` (masked secrets, file:line, severity). Agents complete the review using the matching `prompts/*.md`.

```bash
npx rishabh-ai-context audit list              # show all 8 audits
npx rishabh-ai-context audit all                 # run every pack
npx rishabh-ai-context audit secrets,owasp,api   # subset
```

Does **not** exploit live systems, read `.env` contents, or modify the project. Owner: **Rishabh Shah**.

## Measuring savings & usefulness

After `update`, the **`Tokens:`** line compares **indexed source ~X** to **always-on rules ~350**, **context.md**, and **one module ~W**. Run `stats` for per-file detail. There is no single “% saved” for every repo — use that line plus one real task; see **[docs/COMMANDS.md — FAQ](docs/COMMANDS.md#faq-how-many-tokens-did-you-save)** for scripts to answer “how many tokens?” and “was it useful?”.

## Why it saves tokens
1. Always-on rules are ~350 tokens (protocol + module map), not the whole context.
2. Cursor loads `mod-<name>.mdc` / `stack-*.mdc` only when matching files are in play.
3. Agents read one module file (~100-300 tokens) instead of crawling the repo.
4. MCP returns symbols/line ranges, not whole files.
5. Lockfiles, build output, `.env` are denied/ignored; `doctor` / `security` catch misconfiguration early.

`npm exec -- rishabh-ai-context stats` prints per-file token estimates (chars/4).

## Command reference

| Goal | Command |
|------|---------|
| First setup | `npm exec -- rishabh-ai-context init` |
| Refresh after edits | `npm run ai:update` |
| Health check | `npm run ai:doctor` |
| Token budget per file | `npm exec -- rishabh-ai-context stats` |
| Secret scan | `npm run ai:security` |
| Security audits | `npm run ai:audit` or `audit list` |
| Optional MCP servers | `mcp list` · `mcp add <name>` |
| Auto-refresh on commit | `npm exec -- rishabh-ai-context hook` |
| Full guide + flows | [docs/COMMANDS.md](docs/COMMANDS.md) |

## Switching IDEs mid-project
Everything is generated for all IDEs at once from `.ai/`, so Cursor -> Antigravity -> Claude Code needs no migration. `--ide cursor,claude` limits output; the choice is stored in `.ai/config.json`.

## Verify before relying on it
- **Antigravity** layout is based on public docs/community sources: `AGENTS.md`, `.agents/skills|workflows|rules`, `.agents/mcp_config.json` (older builds used `.agent/`). If your build ignores the project-level MCP file, paste `.ai/mcp-global-snippet.json` into Agent pane -> MCP Servers -> Manage -> View raw config. Same for Windsurf (global MCP only).
- Third-party MCP package names/flags in `src/mcp-config.js` can change; check them before use.
- Analysis is regex-based (no AST), so dynamic patterns can be missed. For deeper accuracy swap `src/analyzers.js` for ts-morph / tree-sitter; the rest of the pipeline stays the same.
- Monorepos: run inside each package (`--root packages/api`).

## Publish

npm rejects publish if the version already exists — **bump first**, then publish:

```bash
npm test
npm version patch          # bumps package.json (required before every publish)
npm publish
# optional: commit, tag v0.1.6, push to GitHub
```
Test locally with `node bin/rishabh-ai-context.js --root <project> --local`.

### GitHub Topics (for discoverability)

Add on the repo **About** settings: `mcp`, `cursor`, `claude`, `ai`, `developer-tools`, `nextjs`, `nestjs`, `react`, `express`, `context`, `llm`, `token-optimization`, `security-audit`

## Author

**Rishabh Shah** - [linkedin.com/in/rishabh-shah-ai-expert](https://www.linkedin.com/in/rishabh-shah-ai-expert/)

MIT licensed. Contributions and issues welcome.
