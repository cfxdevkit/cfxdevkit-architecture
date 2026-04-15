# Repository: cfxdevkit/rest-clients

Purpose
- Centralized, generated REST API clients produced from OpenAPI specs (ConfluxScan core/espace, GeckoTerminal, DeFiLlama). Thin wrappers provide CFX-friendly helpers and TanStack Query hooks.

Packages
- `@cfxdevkit/rest-shared`
- `@cfxdevkit/confluxscan-core`
- `@cfxdevkit/confluxscan-espace`
- `@cfxdevkit/geckoterminal`
- `@cfxdevkit/defillama`

Source locations (to extract)
- `core-scanner`, `espace-scanner`, `geckoterminal`, `defillama` standalone repos

Tooling & CI
- `@hey-api/openapi-ts` codegen pipeline; scripts: `fetch-specs.ts`, `validate-specs.ts`, `diff-specs.ts`. CI: weekly spec-sync cron + codegen PR + type-check/tests.

Acceptance criteria
- All four generated packages build and provide typed SDK + Zod schemas + TanStack hooks; spec-sync automation opens PRs on spec changes.

Migration notes
- Commit source OpenAPI specs; prefer codegen run in CI to avoid committing large generated output unless needed for consumers.

Rollback
- Consumers can pin to previous published versions; maintain compatibility via semantic versioning.

Owner & estimate (solo dev)
- Owner: solo developer
- Effort: 4–7 days (reading specs, wiring codegen, CI)
