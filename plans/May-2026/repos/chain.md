# Repository: cfxdevkit/chain

Purpose
- Zero-dependency chain primitives: network configs, type definitions, precompile ABIs, standard ABIs, and constants.

Packages
- `@cfxdevkit/chain`

Source locations (to extract)
- `devkit/packages/contracts` (ABIs, addresses)
- `devkit/packages/protocol` (precompile artifacts)

Tooling & CI
- `pnpm` workspace, `tsup` build, `vitest` tests, `biome` lint. Reusable CI template: `ci.yml` + `release.yml`.

Acceptance criteria
- Package builds and type-checks in CI.
- Exports types used by `@cfxdevkit/sdk` without runtime deps.
- Documentation: compatibility matrix and README with exported constants and ABI list.

Migration notes
- Preserve ABI JSON and history where possible (git subtree or filter-repo). Create migration README with exact extraction commands.

Rollback
- Keep last working tag in `devkit` until consumers point to `@cfxdevkit/chain` stable release.

Owner & estimate (solo dev)
- Owner: solo developer
- Effort: 1–2 days
