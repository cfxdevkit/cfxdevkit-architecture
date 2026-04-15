# CFXDevKit — Ecosystem Architecture Docs

> Architecture and reorganization design for the `cfxdevkit` GitHub organization.  
> **Read in order** — each document builds on the previous.

---

## Reading Order

| # | Document | Purpose |
|---|---|---|
| [01](./01-overview.md) | **Overview** | Why the reorganization is needed — current problems, target architecture |
| [02](./02-layer-model.md) | **Layer Model** | Full spec for every new repository and its packages |
| [03](./03-rest-api-clients.md) | **REST API Clients** | Deep spec for the `cfxdevkit/rest-clients` monorepo (hey-api codegen) |
| [04](./04-game-layer.md) | **Game Layer** | Deep spec for `cfxdevkit/game` — Phaser + blockchain integration *(future phase)* |
| [05](./05-migration-map.md) | **Migration Map** | Where every current file, package, and repo goes in the new structure |
| [06](./06-toolchain-standards.md) | **Toolchain Standards** | Shared toolchain, naming conventions, CI/CD, release strategy |
| [07](./07-final-structure.md) | **Final Structure** | Complete map of the target state — all repos, packages, and their relationships |
| [08](./08-roadmap.md) | **Roadmap** | Month-by-month migration plan (April–August 2026) + decisions log |

---

## Target Repository Structure at a Glance

```
cfxdevkit/
│
│  LAYER 0 — Chain Primitives (zero dependencies)
├── chain                 @cfxdevkit/chain
│
│  LAYER 1 — Core SDK
├── sdk                   @cfxdevkit/sdk  @cfxdevkit/security
│
│  LAYER 2 — Specialized Services
├── contracts-factory     @cfxdevkit/contracts  @cfxdevkit/protocol
├── compiler              @cfxdevkit/compiler
├── rest-clients          @cfxdevkit/confluxscan-core  @cfxdevkit/confluxscan-espace
│                         @cfxdevkit/geckoterminal  @cfxdevkit/defillama
├── defi                  @cfxdevkit/defi  @cfxdevkit/executor
│
│  LAYER 3 — UI Integration
├── web                   @cfxdevkit/wallet-connect  @cfxdevkit/react
│                         @cfxdevkit/defi-react  @cfxdevkit/theme
├── game                  @cfxdevkit/game-core  @cfxdevkit/phaser        ← future (Phase 8)
│                         @cfxdevkit/react-phaser
│
│  DEVELOPER TOOLING
├── devnode               @cfxdevkit/devnode  @cfxdevkit/mcp-devnode  devkit-ui
├── devkit-workspace      (workspace template — clone to use)
│
│  APPLICATIONS
├── cas                   DeFi automation app
├── chainbrawler          On-chain RPG
├── conflux-phaser        Game template
├── full-stack-template   Educational template
└── privy-conflux         Auth template

ARCHIVE (read-only after migration)
  conflux-devkit · core-hardhat-template · espace-hardhat-template
  core-scanner · espace-scanner · geckoterminal · defillama · satochip
  devkit-connector · deno-cli · devkit-cli
  conflux-box · aiflux-starter · chainbraler_WIP
```
