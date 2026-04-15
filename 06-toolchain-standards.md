# CFXDevKit — Toolchain Standards & Naming Conventions

## Shared Toolchain

Every repository in the ecosystem follows these standards.

| Concern | Tool | Notes |
|---|---|---|
| Package manager | `pnpm` + workspaces | Lockfile always committed |
| Build | `tsup` | ESM + CJS dual output; `.d.ts` included |
| Monorepo orchestration | `Turborepo` | Shared `turbo.json` base config |
| TypeScript | `TypeScript 5` strict mode | Shared `tsconfig.base.json` |
| Linting + formatting | `Biome` | Single config, no ESLint/Prettier |
| Testing | `Vitest` + v8 coverage | Replaces Jest everywhere |
| Solidity compilation | `Hardhat` + `Ignition` | In `contracts-factory` only |
| ABI codegen | `@wagmi/cli` | Triggered by `pnpm codegen` |
| Versioning | Changesets | Conventional commits; `pnpm release` |
| CI/CD | GitHub Actions | Shared reusable workflow templates |
| Devcontainer | `.devcontainer/` | All SDK/library repos ship one |
| Node version | `>=22` | LTS, enforced via `.nvmrc` + `engines` field |

---

## Package Naming Convention

```
@cfxdevkit/<name>          Published npm packages (libraries)
conflux-devkit             npx CLI (published to npm, no scope)
cfxdevkit-workspace-ext    VSCode extension (no scope — marketplace convention)
```

Repository name matches the dominant package or concern:

```
cfxdevkit/chain            → @cfxdevkit/chain
cfxdevkit/sdk              → @cfxdevkit/sdk, @cfxdevkit/security
cfxdevkit/contracts-factory → @cfxdevkit/contracts, @cfxdevkit/protocol
cfxdevkit/compiler         → @cfxdevkit/compiler
cfxdevkit/rest-clients     → @cfxdevkit/confluxscan-core, @cfxdevkit/confluxscan-espace,
                              @cfxdevkit/geckoterminal, @cfxdevkit/defillama
cfxdevkit/defi             → @cfxdevkit/defi, @cfxdevkit/executor
cfxdevkit/web              → @cfxdevkit/wallet-connect, @cfxdevkit/react,
                              @cfxdevkit/defi-react, @cfxdevkit/theme
cfxdevkit/game             → @cfxdevkit/game-core, @cfxdevkit/phaser,
                              @cfxdevkit/react-phaser  (future phase)
cfxdevkit/devnode          → @cfxdevkit/devnode (npm), @cfxdevkit/mcp-devnode (MCP server)
cfxdevkit/devkit-workspace → workspace template — clone to use
```

---

## Repository Structure Template

Every publishable library repo uses this layout:

```
cfxdevkit/<repo-name>/
├── packages/
│   └── <package-name>/
│       ├── src/
│       │   └── index.ts
│       ├── package.json
│       ├── tsconfig.json
│       └── tsup.config.ts
├── .devcontainer/
│   └── devcontainer.json
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── release.yml
├── biome.json
├── package.json               (workspace root)
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── turbo.json
├── .changeset/
│   └── config.json
└── README.md
```

---

## Standard `package.json` Fields

```json
{
  "name": "@cfxdevkit/<name>",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs",
      "types": "./dist/index.d.ts"
    }
  },
  "main": "./dist/index.cjs",
  "module": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "files": ["dist"],
  "engines": { "node": ">=22" },
  "scripts": {
    "build": "tsup",
    "dev": "tsup --watch",
    "test": "vitest run",
    "test:coverage": "vitest run --coverage",
    "type-check": "tsc --noEmit",
    "check": "biome check .",
    "format": "biome format --write ."
  },
  "publishConfig": { "access": "public" }
}
```

---

## Shared GitHub Actions Workflows

All repositories use these reusable workflows from `cfxdevkit/.github`:

```mermaid
graph TD
    subgraph ci["ci.yml (on: push + PR)"]
        install["pnpm install"]
        typecheck["pnpm type-check"]
        lint["pnpm check (Biome)"]
        test["pnpm test"]
        build["pnpm build"]
        install --> typecheck
        typecheck --> lint
        lint --> test
        test --> build
    end

    subgraph release["release.yml (on: push to main)"]
        changeset_check["changeset status"]
        version_bump["changeset version"]
        publish["pnpm publish -r"]
        github_release["gh release create"]
        changeset_check --> version_bump
        version_bump --> publish
        publish --> github_release
    end

    subgraph codegen["codegen.yml (contracts-factory only)"]
        compile_sol["pnpm compile (Hardhat)"]
        run_codegen["pnpm codegen (@wagmi/cli)"]
        pr_create["Create PR with generated types"]
        compile_sol --> run_codegen
        run_codegen --> pr_create
    end
```

---

## Dependency Rules (Enforced by Layer)

```
RULE: Packages only import from LOWER layers — never sideways, never upward.

Layer 3 (web / game)   ← may import from 0, 1, 2
Layer 2 (services)     ← may import from 0, 1
Layer 1 (sdk)          ← may import from 0
Layer 0 (chain)        ← no internal deps

Tooling (devnode, workspace) ← may import from 0, 1, 2, 3
Applications           ← may import from any layer
```

**Enforced via:**
- Biome import ordering rules
- Turborepo `dependsOn` pipeline config
- PR review checklist item

---

## Versioning & Release Strategy

All library packages use **independent versioning** via Changesets:

1. Developer opens PR, runs `pnpm changeset` to record the change type (patch / minor / major)
2. CI validates changeset is present for code changes to `packages/`
3. On merge to `main`, the "Version Packages" PR is opened automatically
4. On merge of version PR, packages are published to npm and a GitHub Release is created

**Compatibility matrix** — maintained in `cfxdevkit/chain` README:

```
@cfxdevkit/chain   1.x  →  compatible with sdk 2.x, web 3.x, game 1.x
@cfxdevkit/sdk     2.x  →  compatible with web 3.x, defi 2.x, game 1.x
(etc.)
```
