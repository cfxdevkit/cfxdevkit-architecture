# Repository: cfxdevkit/cas

Purpose
- Standalone DeFi automation application extracted from `devkit/apps/cas` and reconfigured to consume new packages (`web`, `defi`, `rest-clients`).

Contents
- App code, deployment manifests, E2E tests, and a README with migration steps for connecting to new packages.

Source locations (to extract)
- `devkit/apps/cas`

Tooling & CI
- App CI: build, type-check, E2E smoke tests using a devnode instance.

Acceptance criteria
- App builds against new packages and passes end-to-end smoke tests.

Owner & estimate (solo dev)
- Owner: solo developer
- Effort: 2–4 days
