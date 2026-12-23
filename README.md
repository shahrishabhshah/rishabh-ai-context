# rishabh-ai-context

### Stop making AI understand your codebase from scratch.

A token-efficient AI context engine that indexes your Node.js, Express, EJS, React, Next.js and NestJS applications and creates a reusable context layer for Cursor, Claude Code, GitHub Copilot, Windsurf, Antigravity and other AI coding agents.

[![npm version](https://img.shields.io/npm/v/rishabh-ai-context.svg)](https://www.npmjs.com/package/rishabh-ai-context)
[![npm downloads](https://img.shields.io/npm/dm/rishabh-ai-context.svg)](https://www.npmjs.com/package/rishabh-ai-context)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18-brightgreen)
![MCP](https://img.shields.io/badge/MCP-Ready-purple)

**One codebase. One shared context layer. Multiple AI coding agents.**

| Feature | What it does |
|---|---|
| AI Context Engine | Generates structured project understanding |
| Token Efficiency | Provides relevant module context instead of repeatedly exploring the repository |
| Built-in MCP Server | Gives AI agents structured access to files, symbols and dependencies |
| Codebase Intelligence | Maps routes, controllers, services, models and dependencies |
| Concept Flows | Traces how application features connect |
| 8 Security Audits | Generates security audit prompts and reports |
| Multi-IDE Support | Shares project context across AI coding environments |
| Context Refresh | Updates generated context after code changes |

**Get started in minutes:**

```bash
npm install rishabh-ai-context --save-dev
npm exec -- rishabh-ai-context init
npm run ai:update
npm run ai:doctor
```

📦 [Install from npm](https://www.npmjs.com/package/rishabh-ai-context) · ⭐ [Star on GitHub](https://github.com/shahrishabhshah/rishabh-ai-context) · 📖 [Documentation](docs/COMMANDS.md) · 🐛 [Report an issue](https://github.com/shahrishabhshah/rishabh-ai-context/issues)

**Built by [Rishabh Shah](https://www.linkedin.com/in/rishabh-shah-ai-expert/) · MIT License**

---

## 1. The problem: Your AI doesn't understand your entire codebase

Every time you start a new AI coding session, your AI assistant needs to understand your project.

It explores files, searches for functions, follows imports, reads configurations and tries to understand how everything connects.

This creates:

- Repeated codebase exploration.
- Unnecessary context consumption.
- Repeated discovery of functions and dependencies.
- Difficulty understanding complex application architecture.
- Different project understanding across AI coding environments.

**What if your codebase could explain itself to AI?**

That's what `rishabh-ai-context` does.

It indexes your application and generates a reusable AI context layer that helps coding agents understand your architecture, modules, routes, database models and dependencies without repeatedly exploring the entire repository.

## 2. How it works

```mermaid
flowchart TD
    A["Your Application Codebase"] --> B["rishabh-ai-context"]
    B --> C["Codebase Indexing"]
    C --> D["Project Context"]
    C --> E["Module Documentation"]
    C --> F["Concept Flows"]
    C --> G["Security Reports"]
    D --> H["Shared AI Context Layer"]
    E --> H
    F --> H
    G --> H
    H --> I["Built-in MCP Server"]
    I --> J["Cursor"]
    I --> K["Claude Code"]
    I --> L["GitHub Copilot"]
    I --> M["Windsurf"]
    I --> N["Antigravity"]
    I --> O["Other MCP-compatible Agents"]
```

**One codebase. One reusable context layer. Multiple AI coding environments.**

## 3. Before vs. after

| Traditional AI coding workflow | With rishabh-ai-context |
|---|---|
| Repeatedly explores the repository | Uses an indexed project map |
| Reads multiple files to locate functionality | Searches relevant modules and symbols |
| Repeatedly discovers dependencies | Uses dependency and importer information |
| Loads unnecessary source files | Retrieves targeted context |
| Rebuilds project understanding across IDEs | Shares a common generated context layer |
| Security instructions need to be assembled manually | Generates reusable audit prompts and reports |

The objective isn't to promise a fixed percentage of token savings.

The objective is to reduce unnecessary codebase exploration and provide AI with the right context for the task.

---

## 4. Quick start

**Requirements:** Node.js 18 or later.

### Step 1: Install

From your existing Node.js project:

```bash
npm install rishabh-ai-context --save-dev
```

### Step 2: Initialize

```bash
npm exec -- rishabh-ai-context init
```

This generates your AI context layer and adds convenient `ai:*` scripts to your `package.json`.

### Step 3: Generate context

```bash
npm run ai:update
```

### Step 4: Check your project

```bash
npm run ai:doctor
```

### Step 5: Run security audits

```bash
npm run ai:audit
```

Your project now has a reusable AI context layer for supported coding environments.

### Verify npm installation

```bash
npm view rishabh-ai-context version

npm install rishabh-ai-context --save-dev

npm exec -- rishabh-ai-context help
```

### Prefer npm over npx

After installation, use:

```bash
npm exec -- rishabh-ai-context init
```

Or use the generated npm scripts:

```bash
npm run ai:init
npm run ai:update
npm run ai:doctor
npm run ai:audit
npm run ai:security
```

For one-time execution without installing the package into your project:

```bash
npm exec -y --package=rishabh-ai-context -- rishabh-ai-context init
```

MCP configuration defaults to `npm exec`. Use `--npx` during initialization to force npx.

---

## 5. What gets generated?

The tool creates a structured context directory inside your project.

```text
your-project/
│
├── .ai/
│   ├── context.md
│   ├── notes.md
│   ├── mcp.md
│   ├── index.json
│   ├── routes.md
│   ├── db-schema.md
│   ├── security-report.md
│   │
│   ├── modules/
│   │   └── <module-name>.md
│   │
│   ├── flows/
│   │   └── <concept-flow>.md
│   │
│   └── audits/
│       ├── prompts/
│       └── reports/
│
├── AGENTS.md
├── CLAUDE.md
│
├── .claude/
│   ├── skills/
│   ├── commands/
│   └── settings.json
│
├── .cursor/
│   ├── rules/
│   ├── mcp.json
│   └── .cursorignore
│
├── .agents/
│   ├── skills/
│   ├── workflows/
│   └── mcp_config.json
│
├── .github/
│   └── copilot-instructions.md
│
├── .vscode/
│   └── mcp.json
│
├── .windsurf/
│   └── rules/
│
└── .mcp.json
```

### Understanding the generated files

| File / Directory | Purpose |
|---|---|
| `.ai/context.md` | Main project map: stack, commands, modules, routes, models, environment and conventions |
| `.ai/modules/` | Individual module documentation containing files, symbols, routes, dependencies and usage |
| `.ai/flows/` | Concept traces connecting routes, controllers, services and models |
| `.ai/routes.md` | Application route information |
| `.ai/db-schema.md` | Database model information |
| `.ai/index.json` | Machine-readable index used by the MCP server |
| `.ai/security-report.md` | Secret scanning and security configuration information |
| `.ai/audits/` | Eight security audit prompts and reports |
| `.ai/notes.md` | Your own project notes, which are never overwritten |
| `.ai/mcp.md` | Installed and recommended MCP servers |

### Existing file protection

Existing user files are not blindly overwritten.

Supported instruction files such as:

- `AGENTS.md`
- `CLAUDE.md`
- `copilot-instructions.md`
- `.cursorignore`

Receive marked `rishabh-ai-context` sections.

JSON configurations are merged so your existing MCP server configurations can be retained.

**Recommendation:** Commit `.ai/` and your generated instruction files to Git so your entire team can share the same project context.

---

## 6. Built-in MCP server: `ctx`

One of the core features is the built-in MCP server.

Instead of asking an AI agent to read multiple files manually, it can request specific project information through MCP tools.

The built-in `ctx` MCP server requires no additional runtime dependencies.

### Available MCP tools

| Tool | Purpose |
|---|---|
| `get_context` | Retrieve project-wide or module-specific context |
| `search_files` | Ranked search over paths, symbols, summaries and routes |
| `find_symbol` | Locate functions, classes and methods |
| `read_symbol` | Read a specific code symbol |
| `read_lines` | Read a capped range of source lines |
| `explain_file` | Understand exports, symbols, imports, importers, routes, environment variables and models |
| `trace_deps` | Explore imports and importers graph with depth 1–3 |
| `get_routes` | Retrieve application routes |
| `db_schema` | Retrieve indexed database schema |
| `grep_code` | Literal or regex code search |
| `refresh_index` | Rebuild the `.ai/` index |

### Example MCP workflow

```mermaid
flowchart TD
    A["Developer asks AI a question"] --> B["AI calls ctx MCP"]
    B --> C["Search relevant module"]
    C --> D["Find required function"]
    D --> E["Read targeted source lines"]
    E --> F["Trace dependencies if needed"]
    F --> G["AI receives relevant context"]
    G --> H["AI works on requested task"]
```

This helps agents retrieve relevant information instead of repeatedly loading entire source files.

### Additional MCP integrations

The package also provides an optional MCP server catalog.

List available integrations:

```bash
npx rishabh-ai-context mcp list
```

Add an integration:

```bash
npx rishabh-ai-context mcp add <name>
```

Available catalog options:

| MCP integration | Purpose |
|---|---|
| PostgreSQL | Database connectivity |
| MySQL | Database connectivity |
| SQLite | Local database connectivity |
| MongoDB | Document database connectivity |
| Prisma | Prisma database integration |
| Playwright | Browser automation |
| Sequential Thinking | Structured reasoning workflows |
| Filesystem | File system access |

Context7 is also configured for live library documentation.

**Database security:** Database configurations ship with `EDIT_ME` placeholders. Configure credentials carefully and use read-only database accounts wherever possible.

---

## 7. Eight security audit packs

Codebase understanding is only one part of AI-assisted development.

Security matters too.

`rishabh-ai-context` generates eight reusable security audit packs with prompts and static findings.

### Audit coverage

| # | Audit area | Focus |
|---|---|---|
| 1 | Secrets | Exposed credentials and secret handling |
| 2 | OWASP | Common application security risks |
| 3 | Infrastructure | Infrastructure and configuration risks |
| 4 | IAM | Identity and access management |
| 5 | API | API security and access controls |
| 6 | Files | File handling and access risks |
| 7 | Fintech | Financial application security considerations |
| 8 | LLM | AI and LLM application security |

### Run audits

List all available audits:

```bash
npx rishabh-ai-context audit list
```

Run every audit:

```bash
npx rishabh-ai-context audit all
```

Run selected audits:

```bash
npx rishabh-ai-context audit secrets,owasp,api
```

### How security auditing works

The package generates:

- Read-only audit prompts.
- Static regex-based findings.
- Masked secret-related findings.
- File and line references.
- Severity information.
- Suggested remediation.

AI agents can use the generated prompts to conduct deeper reviews.

### Security limitations

- Static regex scanning is not a complete vulnerability scanner.
- AI-assisted reviews are not guarantees that vulnerabilities will be found.
- The tool does not exploit live systems.
- The tool does not read `.env` file contents.
- Security audits do not modify application source code.

Always review findings and validate security changes before deployment.

---

## 8. Token efficiency: Measure it, don't guess it

Token savings depend on the size of your project, the task, the AI model and the context already available to your coding environment.

There is no universal percentage of token reduction.

The tool helps by:

1. Keeping always-on instructions relatively small.
2. Loading module-specific context when relevant.
3. Providing symbol-level information instead of entire files.
4. Avoiding unnecessary exploration of lockfiles and build outputs.
5. Reusing the generated project map across AI coding sessions.

### How the context is structured

| Context component | Approximate size / behaviour |
|---|---|
| Always-on rules | Approximately 350 tokens |
| Main context | Project-specific, generally around 1–3k tokens |
| Module context | Loaded when relevant, approximately 100–300 tokens in typical examples |
| MCP responses | Targeted symbols, lines and module information |

These are indicative design targets, not guaranteed sizes for every project.

### See your token statistics

```bash
npm exec -- rishabh-ai-context stats
```

After updating the context:

```bash
npm run ai:update
```

The `Tokens:` output compares:

- Indexed source estimate.
- Always-on instructions.
- Main context.
- Relevant module context.

The estimates use characters divided by four as an approximation, not exact model-tokenizer counts.

Use the statistics alongside a real development task to understand the actual benefit.

For more information:

[Token savings and usefulness FAQ](docs/COMMANDS.md#faq-how-many-tokens-did-you-save)

---

## 9. Supported technologies

### Project stacks

The indexing pipeline supports the following project types and framework patterns:

| Technology | Support |
|---|---|
| Node.js | Yes |
| Express.js | Yes |
| EJS | Yes |
| React | Yes |
| Next.js App Router | Yes |
| Next.js Pages Router | Yes |
| NestJS | Yes |
| Prisma | Yes |
| TypeORM | Yes |
| Mongoose | Yes |
| Sequelize | Yes |

### AI coding environments

The generated context and configuration target:

| AI coding environment | Generated integration |
|---|---|
| Cursor | Rules and MCP configuration |
| Claude Code | CLAUDE.md, skills and MCP configuration |
| GitHub Copilot | Copilot instructions |
| Windsurf | Rules and MCP configuration |
| Antigravity | Agent instructions, skills and workflows |
| Other compatible tools | AGENTS.md and MCP-based access |

The same `.ai/` context layer is used as the common source of project information.

### Switching AI IDEs

Moving from Cursor to Claude Code or Antigravity doesn't require rebuilding your context manually.

```text
                  .ai/
                   |
          Shared Context Layer
                   |
       ---------------------------
       |           |             |
     Cursor      Claude      Antigravity
       |           |             |
       ---------------------------
                   |
              Same Project
```

You can also limit generated output to selected environments:

```bash
--ide cursor,claude
```

The selected configuration is stored in `.ai/config.json`.

---

## 10. Keep your context updated

Your application changes every day. Your AI context should change with it.

After modifying your source code:

```bash
npm run ai:update
```

For automatic refresh during Git commits, install the optional hook:

```bash
npm exec -- rishabh-ai-context hook
```

This provides a convenient way to refresh the index as part of your development workflow.

---

## 11. Troubleshooting

### npm error: could not determine executable to run

If you encounter:

```text
npm error could not determine executable to run
```

Check whether the package is installed locally.

Correct workflow:

```bash
npm install rishabh-ai-context --save-dev

npm exec -- rishabh-ai-context init
```

Alternatively, use:

```bash
npm exec -y --package=rishabh-ai-context -- rishabh-ai-context init
```

| Use | Avoid |
|---|---|
| Install package locally before executing its binary | Running a local binary before installing it |
| `npm run ai:init` after initialization | Bare npx when installation or network access is broken |
| `npm exec -y --package=... -- ...` for one-time execution | Incorrect `npm exec` argument placement |

### Updating the package

Refreshing your `.ai/` context does not upgrade the npm package.

To upgrade the tool:

```bash
npm view rishabh-ai-context version

npm install rishabh-ai-context@latest --save-dev

npm exec -- rishabh-ai-context update

npm run ai:doctor
```

To pin a particular version:

```bash
npm install rishabh-ai-context@0.1.6 --save-dev
```

Replace `0.1.6` with the version you want to install.

### Working with monorepos

Run the tool inside the relevant package or specify the project root:

```bash
npm exec -- rishabh-ai-context init --root packages/api
```

### Antigravity and Windsurf MCP configuration

Some versions of these tools may rely on global MCP configuration rather than project-level configuration.

If the generated project-level MCP configuration isn't detected, use the generated `.ai/mcp-global-snippet.json` and add it through the relevant IDE's MCP configuration interface.

---

## 12. Important implementation notes

The indexing pipeline currently uses regex-based analysis rather than a full AST parser.

This means:

- Dynamic code patterns may not always be detected.
- Complex import resolution may require manual verification.
- Security findings are limited by the static detection approach.
- Framework-specific conventions can affect indexing results.

For deeper static analysis, the analyzer layer can be extended with tools such as `ts-morph` or `tree-sitter`.

Third-party MCP package names and configuration flags may also change over time. Verify their current documentation before relying on them.

---

## 13. Frequently asked questions

### Is this another AI coding assistant?

No. It is a context-generation and codebase-indexing utility designed to work alongside existing AI coding assistants.

### Does it work only with Cursor?

No. It generates shared context and configuration for multiple AI coding environments, including Cursor, Claude Code, Copilot, Windsurf and Antigravity.

### Does it replace MCP servers?

No. It includes its own `ctx` MCP server and can also configure additional optional MCP integrations.

### Will it reduce token usage?

It is designed to reduce unnecessary codebase exploration and repeated context loading. Actual savings depend on your project, task and AI environment.

### Does it modify my application code?

Its primary purpose is to generate context, instructions, indexes and reports. Its security audits are read-only. Review generated configuration and files before committing them.

### Can my entire team use the same context?

Yes. You can commit the generated `.ai/` directory and supported instruction files so team members can share project context.

### Is it free?

The package is released under the MIT License.

### Can I use it with an existing project?

Yes. Install it as a development dependency and initialize it from your existing project.

---

## 14. Contributing

Contributions, bug reports, feature requests and improvements are welcome.

If you find a problem or have an idea:

1. Open an issue.
2. Describe the problem or proposed feature.
3. Include reproduction steps where applicable.
4. Submit a pull request for improvements.

[Open an issue](https://github.com/shahrishabhshah/rishabh-ai-context/issues)

### Development setup

```bash
git clone https://github.com/shahrishabhshah/rishabh-ai-context.git

cd rishabh-ai-context

npm install

npm test
```

### Publishing a new version

```bash
npm test

npm version patch

npm publish
```

The npm version must be incremented before publishing a new release.

---

## 15. GitHub discoverability

If you are searching for tools related to AI coding context, MCP integration, codebase indexing or token-efficient development, these are the main topics associated with this project.

**Suggested GitHub repository topics:**

`ai-coding` `ai-agents` `mcp-server` `cursor` `claude-code` `github-copilot` `windsurf` `antigravity` `codebase-indexing` `llm-context` `token-optimization` `developer-tools` `nodejs` `security-audit`

Add these through the repository's **About → Topics** settings.

---

## 16. License

MIT License.

See [LICENSE](LICENSE).

---

## 17. About the project

**Built by Rishabh Shah**

AI Automation & Technology | Developer Tools | AI Agents | MCP | LLM Context Engineering

- LinkedIn: [Rishabh Shah](https://www.linkedin.com/in/rishabh-shah-ai-expert/)
- GitHub: [shahrishabhshah](https://github.com/shahrishabhshah)
- npm: [rishabh-ai-context](https://www.npmjs.com/package/rishabh-ai-context)

---

## Support the project

If `rishabh-ai-context` helps you build better software, saves unnecessary context consumption or improves your AI development workflow:

- ⭐ Star this repository.
- Share it with other developers.
- Report bugs and suggest improvements.
- Contribute to the project.

**Give your AI coding agents the context they need.**

[⭐ Star rishabh-ai-context on GitHub](https://github.com/shahrishabhshah/rishabh-ai-context)

