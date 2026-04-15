# Canonical Inventory — extracted from workspace docs

Source: synthesized from `01-overview.md`, `02-layer-model.md`, `03-rest-api-clients.md`, `04-game-layer.md`, `05-migration-map.md`, `06-toolchain-standards.md`, `07-final-structure.md`, `08-roadmap.md`.

Summary findings
- This workspace contains architecture documentation only; no package manifests (no `package.json`, `pyproject.toml`, `go.mod`, etc.) were found in this repository. The real source code lives across multiple separate repositories (listed below).

Canonical repository inventory (names and short notes)
- `devkit` — current broad monorepo (contains `packages/*`, `devtools/*`, `apps/*`) — primary source to split.
- `devkit-workspace` — workspace template (VSCode extension, MCP, devcontainer)
- `conflux-devkit` — old SDK monorepo (archive / superseded)
- `core-scanner`, `espace-scanner` — standalone scanner packages → target: `cfxdevkit/rest-clients`
- `geckoterminal`, `defillama` — market-data clients → target: `cfxdevkit/rest-clients`
- `core-hardhat-template`, `espace-hardhat-template` — hardhat templates (archive; superseded by contracts-factory)
- `full-stack-template`, `devkit-connector`, `devkit-cli`, `deno-cli` — tooling & templates (some to archive or merge into `devnode`)
- `conflux-phaser`, `chainbrawler` — game projects; consumers of future `cfxdevkit/game` layer
- `cas`, `privy-conflux` — application/demo repos (to become `cfxdevkit/cas` and `cfxdevkit/privy-conflux`)
- `satochip` — hardware-wallet adapter → to merge into `@cfxdevkit/security` within `cfxdevkit/sdk`

Notes on manifests & code locations
- No local package manifests were discovered here; to build an executable inventory we must scan the actual code repositories referenced above (e.g., the `devkit` repo contents and the standalone repos). If you want, I can:
  1. Clone or inspect each code repository (if present locally or accessible via network) and scan for `package.json`, `pyproject.toml`, `pnpm-workspace.yaml`, `turbo.json`, CI workflows, and publish configs.
  2. Produce a machine-readable inventory (CSV/JSON) listing package name, path, manifest type, publish target, and top-level consumers.

Immediate recommendations (next steps)
1. Confirm where the actual code repos live (local clones, GitHub org, or other hosts) and provide access or paths. Without code access, we can only work from the documentation.
2. Run a scripted scan across the `devkit` repository and standalone repos to enumerate packages, manifests, and CI configs — I can run this if you give the repo paths or allow network access.
3. After the inventory is authoritative, run dependency mapping (static import scan + graph generation) to produce the dependency graph used by the May plan.

Inventory status
- Created: 2026-04-15
- Basis: documentation; not yet validated against source code manifests
