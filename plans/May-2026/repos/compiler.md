# Repository: cfxdevkit/compiler

Purpose
- Runtime Solidity compilation package plus a Fastify compilation service used by devkit-ui and MCP tools.

Packages
- `@cfxdevkit/compiler` (npm; solc-js runtime)
- `compiler-service` (Fastify REST/WS API)

Source locations (to extract)
- `devkit/packages/compiler`
- `devtools/devkit` (service wiring)

Tooling & CI
- `pnpm` workspace; test harness for compilation results; CI jobs for compile service integration tests.

Acceptance criteria
- `@cfxdevkit/compiler` runs in Node and browser; `compiler-service` responds to `/compile` and `/deploy` and passes smoke tests.

Migration notes
- Migrate templates and ensure versioned solc lists and WASM assets are included in CI artifacts.

Rollback
- Consumers can remain pointed at the monorepo package or the previous service endpoint until stable.

Owner & estimate (solo dev)
- Owner: solo developer
- Effort: 2–3 days
