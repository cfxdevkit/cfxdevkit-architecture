# Repository: cfxdevkit/contracts-factory

Purpose
- Solidity authoring, compilation, and ABI/type generation pipeline. Produces `@cfxdevkit/contracts` (generated bindings) and `@cfxdevkit/protocol` (raw ABIs).

Packages
- `@cfxdevkit/contracts` (generated TS bindings)
- `@cfxdevkit/protocol` (raw ABIs)

Source locations (to extract)
- `devkit/devtools/contracts`
- `chainbrawler/packages/contract` (game contracts)

Tooling & CI
- Hardhat + Ignition for Solidity; `@wagmi/cli` for TS codegen. CI: `pnpm compile` → `pnpm codegen` → open PR with generated types.

Acceptance criteria
- Contracts compile across Node/browser targets; codegen produces typed bindings committed or produced by CI; published package consumers can import generated bindings.

Migration notes
- Preserve Solidity history; centralize deployment scripts and test suites. Ensure network configs (Core/eSpace) are present.

Rollback
- If regressions occur, revert to last published `@cfxdevkit/contracts` artifact and restore templates in consumers.

Owner & estimate (solo dev)
- Owner: solo developer
- Effort: 3–5 days (migration + codegen pipeline)
