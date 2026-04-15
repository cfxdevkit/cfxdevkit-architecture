# Repository: cfxdevkit/defi

Purpose
- Higher-level DeFi protocol integrations (Swappi), LP helpers, price adapters, and the automation `executor` (keeper runtime).

Packages
- `@cfxdevkit/defi`
- `@cfxdevkit/executor`

Source locations (to extract)
- `devkit/packages/services` (Swappi)
- `devkit/packages/executor`
- `apps/cas` (app logic to extract later)

Tooling & CI
- Standard library CI; additional integration tests which exercise on-chain strategies in a local devnode.

Acceptance criteria
- Defi packages pass unit tests and executor runs against devnode with smoke E2E scenarios.

Migration notes
- Extract CAS-specific code into a separate app repo (`cfxdevkit/cas`) and keep core protocol helpers here.

Rollback
- Revert consumers to monorepo artifacts or pin to last known good package.

Owner & estimate (solo dev)
- Owner: solo developer
- Effort: 4–6 days
