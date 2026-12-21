<!-- rishabh-ai-context:start -->
# rishabh-ai-context - AI working rules
Stack: Node.js, JavaScript. The codebase is pre-indexed in `.ai/`: use it instead of exploring the repo.
Tooling by **Rishabh Shah** — https://www.linkedin.com/in/rishabh-shah-ai-expert/

## Token-saving protocol
1. Read `.ai/context.md` first: modules, routes, concept flows (`.ai/flows/`), data models, env vars, conventions.
2. For a feature, read `.ai/flows/<topic>.md` if it exists, then only `.ai/modules/<module>.md`. Do not read other modules unless listed as a dependency.
3. Prefer the `ctx` MCP tools to grep or whole-file reads: `search_files`, `find_symbol`, `read_symbol`, `read_lines`, `explain_file`, `trace_deps`, `get_routes`, `db_schema`, `grep_code`.
4. Read symbols or line ranges, not whole files. Never open lockfiles, `node_modules`, build output (`dist`, `.next`) or generated code.
5. Copy the closest existing file's patterns. No new dependencies without asking.
6. After adding/moving files, routes or models: run `npx rishabh-ai-context update` (or MCP `refresh_index`).
7. Keep replies and diffs minimal; do not restate unchanged code.
8. Never read `.env` or credential files; env var *names* only (from context). Run `npx rishabh-ai-context doctor` if MCP/rules look broken.
Human notes: `.ai/notes.md` (never overwritten).

## Module map
- audit -> src/audit
- bin -> bin
- scripts -> scripts
- src-root -> src
<!-- rishabh-ai-context:end -->
