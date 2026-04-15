# Repository: cfxdevkit/devnode

Purpose
- Local Conflux development node tooling, MCP server to expose node/compiler tools, and internal Next.js `devkit-ui` dashboard.

Packages
- `@cfxdevkit/devnode`
- `@cfxdevkit/mcp-devnode` (MCP server)

Source locations (to extract)
- `devkit/packages/devnode`
- `devtools/devkit`
- `devtools/devkit-ui`

Tooling & CI
- Integration tests that start a devnode and run CLI flows; MCP contract tests for compile/deploy endpoints.

Acceptance criteria
- Devnode package can programmatically start/stop node; MCP endpoints pass smoke tests and UI hits endpoints successfully.

Migration notes
- Replace old `conflux-devkit` CLI usage with MCP endpoints; document transition for users.

Owner & estimate (solo dev)
- Owner: solo developer
- Effort: 4–6 days
