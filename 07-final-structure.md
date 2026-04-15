# CFXDevKit — Final Repository Structure

> This document is the single authoritative reference for what the `cfxdevkit` GitHub organization looks like **after the reorganization is complete**. Use it as the target state to validate each phase of the migration.

---

## Complete Repository Map

```mermaid
graph TD
    classDef layer0 fill:#1565C0,color:#ffffff,stroke:#0d47a1,stroke-width:2px
    classDef layer1 fill:#2E7D32,color:#ffffff,stroke:#1b5e20,stroke-width:2px
    classDef layer2 fill:#E65100,color:#ffffff,stroke:#bf360c,stroke-width:2px
    classDef layer3 fill:#880E4F,color:#ffffff,stroke:#560027,stroke-width:2px
    classDef toolsCls fill:#4A148C,color:#ffffff,stroke:#311b92,stroke-width:2px
    classDef appsCls fill:#4e342e,color:#ffffff,stroke:#3e2723,stroke-width:1px
    classDef futureCls fill:#546e7a,color:#ffffff,stroke:#37474f,stroke-width:1px,stroke-dasharray:5

    subgraph L0["🔵 Layer 0 — Chain Primitives  (no deps)"]
        chain["cfxdevkit/chain\n@cfxdevkit/chain"]:::layer0
    end

    subgraph L1["🟢 Layer 1 — Core SDK  (chain only)"]
        sdk["cfxdevkit/sdk\n@cfxdevkit/sdk · @cfxdevkit/security"]:::layer1
    end

    subgraph L2["🟡 Layer 2 — Specialized Services"]
        contracts["cfxdevkit/contracts-factory\n@cfxdevkit/contracts · @cfxdevkit/protocol"]:::layer2
        compiler["cfxdevkit/compiler\n@cfxdevkit/compiler"]:::layer2
        rest["cfxdevkit/rest-clients\n@cfxdevkit/confluxscan-core\n@cfxdevkit/confluxscan-espace\n@cfxdevkit/geckoterminal\n@cfxdevkit/defillama"]:::layer2
        defi["cfxdevkit/defi\n@cfxdevkit/defi · @cfxdevkit/executor"]:::layer2
    end

    subgraph L3["🔴 Layer 3 — UI Integration"]
        web["cfxdevkit/web\n@cfxdevkit/wallet-connect\n@cfxdevkit/react\n@cfxdevkit/defi-react\n@cfxdevkit/theme"]:::layer3
    end

    subgraph Tools["🟣 Developer Tooling"]
        devnode["cfxdevkit/devnode\n@cfxdevkit/devnode\n@cfxdevkit/mcp-devnode\ndevkit-ui (internal)"]:::toolsCls
        workspace["cfxdevkit/devkit-workspace\n(template — clone to use)\nVSCode workspace · MCP · devcontainer"]:::toolsCls
    end

    subgraph Apps["⬛ Applications"]
        cas["cfxdevkit/cas\n(DeFi automation app)"]:::appsCls
        chainbrawler["cfxdevkit/chainbrawler\n(on-chain RPG)"]:::appsCls
        phaser["cfxdevkit/conflux-phaser\n(game template)"]:::appsCls
        fst["cfxdevkit/full-stack-template\n(educational template)"]:::appsCls
        privy["cfxdevkit/privy-conflux\n(auth template)"]:::appsCls
    end

    subgraph FutureL3["🔵 Layer 3 — Game (future)"]
        game["cfxdevkit/game\n@cfxdevkit/game-core\n@cfxdevkit/phaser\n@cfxdevkit/react-phaser"]:::futureCls
    end

    chain --> sdk
    chain --> contracts
    sdk --> compiler
    sdk --> defi
    sdk --> web
    contracts --> defi
    contracts --> web
    rest --> web
    defi --> web
    compiler --> devnode
    sdk --> devnode
    devnode --> workspace
    web --> cas
    web --> phaser
    web --> fst
    web --> privy
    defi --> cas
    rest --> cas
    web -.->|"future"| game
    chain -.->|"future"| game
    game -.->|"future"| chainbrawler
    game -.->|"future"| phaser

    style L0 fill:#e3f2fd,stroke:#1565C0,stroke-width:2px,color:#1a1a1a
    style L1 fill:#e8f5e9,stroke:#2E7D32,stroke-width:2px,color:#1a1a1a
    style L2 fill:#fff8e1,stroke:#E65100,stroke-width:2px,color:#1a1a1a
    style L3 fill:#fce4ec,stroke:#880E4F,stroke-width:2px,color:#1a1a1a
    style Tools fill:#f3e5f5,stroke:#4A148C,stroke-width:2px,color:#1a1a1a
    style Apps fill:#efebe9,stroke:#3E2723,stroke-width:2px,color:#1a1a1a
    style FutureL3 fill:#f5f5f5,stroke:#9E9E9E,stroke-width:1px,stroke-dasharray:5,color:#1a1a1a
```

---

## Repository Specifications

### Layer 0 — `cfxdevkit/chain`

| | |
|---|---|
| **Repo** | `cfxdevkit/chain` |
| **Packages** | `@cfxdevkit/chain` |
| **Runtime deps** | **none** |
| **Works in** | Node.js + Browser + any JS runtime |
| **Status** | 🆕 New repo |

**Contents:**
- Network configs (chainId, RPC URLs, explorer URLs — eSpace + Core, mainnet/testnet/local)
- Type definitions (`Address`, `Hash`, `Hex`, `CFXAmount`, `EpochNumber`, `StorageKey`)
- Precompile ABIs (AdminControl, Staking, CrossSpaceCall, PoSRegister, ConfluxContext, ParamsControl, SponsorWhitelistControl)
- Standard ABIs (ERC20, ERC721, ERC1155, WETH, Multicall3)
- Constants (zero address, max uint, system contract addresses, genesis accounts)

---

### Layer 1 — `cfxdevkit/sdk`

| | |
|---|---|
| **Repo** | `cfxdevkit/sdk` (current `devkit` repo, narrowed) |
| **Packages** | `@cfxdevkit/sdk` · `@cfxdevkit/security` |
| **Runtime deps** | `@cfxdevkit/chain` · `viem` · `cive` |
| **Works in** | Node.js + Browser |
| **Status** | 🔄 Refactored from `devkit` |

**`@cfxdevkit/sdk` exports:**

| Sub-path | Contents |
|---|---|
| `@cfxdevkit/sdk` | EVM RPC client, Core Space RPC client, ContractReader/Writer/Deployer, ClientManager, HD wallet |
| `@cfxdevkit/sdk/wallet` | SessionKeyManager, EmbeddedWalletManager, BatchExecutor |
| `@cfxdevkit/sdk/clients` | Typed viem + cive transport factories |
| `@cfxdevkit/sdk/contracts` | Contract I/O helpers |

**`@cfxdevkit/security` exports:** AES-256-GCM encryption, encrypted keystores (file + memory), Satochip hardware wallet adapter, Ledger adapter (future).

**Packages retired:** `@cfxdevkit/core` (renamed to `@cfxdevkit/sdk`), `@cfxdevkit/wallet` (merged into `@cfxdevkit/sdk/wallet`).

---

### Layer 2 — `cfxdevkit/contracts-factory`

| | |
|---|---|
| **Repo** | `cfxdevkit/contracts-factory` |
| **Packages** | `@cfxdevkit/contracts` · `@cfxdevkit/protocol` |
| **Toolchain** | Hardhat + Ignition + `@wagmi/cli` codegen |
| **Status** | 🆕 New repo (from `devkit/devtools/contracts`) |

**Purpose:** Solidity sources are authored here. `pnpm compile → pnpm codegen → pnpm publish` produces fully-typed TypeScript bindings. This is the only place Solidity is written for the shared contract catalog.

**Contract catalog:** ERC20Base, VestingSchedule, StakingRewards, AutomationManager, PermitHandler, GameRegistry, NFTItems.

---

### Layer 2 — `cfxdevkit/compiler`

| | |
|---|---|
| **Repo** | `cfxdevkit/compiler` |
| **Packages** | `@cfxdevkit/compiler` (npm) · `compiler-service` (Fastify, not npm) |
| **Status** | 🆕 New repo (from `devkit/packages/compiler`) |

**Purpose:** Runtime Solidity compilation (solc-js/WASM). The npm package works in Node + browser. The Fastify service exposes `POST /compile`, `POST /deploy`, `GET /templates` — used by devkit-ui, MCP tools, and third-party web apps.

---

### Layer 2 — `cfxdevkit/rest-clients`

| | |
|---|---|
| **Repo** | `cfxdevkit/rest-clients` |
| **Packages** | `@cfxdevkit/confluxscan-core` · `@cfxdevkit/confluxscan-espace` · `@cfxdevkit/geckoterminal` · `@cfxdevkit/defillama` · `@cfxdevkit/rest-shared` |
| **Toolchain** | `@hey-api/openapi-ts` codegen from OpenAPI YAML specs |
| **Status** | 🆕 New repo (replaces 4 standalone repos) |

**Purpose:** All read-only REST data fetching. OpenAPI specs are the source of truth. Codegen produces: TypeScript types, SDK methods, Zod schemas, TanStack Query hooks. Thin hand-written wrappers add CFX-specific formatting and network presets. See [03-rest-api-clients.md](./03-rest-api-clients.md).

---

### Layer 2 — `cfxdevkit/defi`

| | |
|---|---|
| **Repo** | `cfxdevkit/defi` |
| **Packages** | `@cfxdevkit/defi` · `@cfxdevkit/executor` |
| **Status** | 🆕 New repo (from `devkit/packages/services` + `packages/executor`) |

**`@cfxdevkit/defi`:** Swappi DEX (swap, quote, price), LP helpers, price adapters, staking helpers, CrossSpace bridging.

**`@cfxdevkit/executor`:** AutomationManager, LimitOrderExecutor, DCAExecutor, TWAPExecutor, KeeperRuntime (off-chain execution loop).

---

### Layer 3 — `cfxdevkit/web`

| | |
|---|---|
| **Repo** | `cfxdevkit/web` |
| **Packages** | `@cfxdevkit/wallet-connect` · `@cfxdevkit/react` · `@cfxdevkit/defi-react` · `@cfxdevkit/theme` |
| **Peer deps** | `react` ≥ 18 · `wagmi` v2 · `viem` v2 |
| **Status** | 🆕 New repo (from `devkit/packages/wallet-connect|react|defi-react|theme`) |

**`@cfxdevkit/wallet-connect`:** wagmi v2 config (Conflux chain presets), ConnectKit provider, Privy embedded wallet adapter, SIWE, AuthProvider React context.

**`@cfxdevkit/react`:** Headless render-prop components — `<ConnectButton>`, `<AccountCard>`, `<ContractReader>`, `<ContractWriter>`, `<SwapWidget>`, `<NetworkBadge>`.

**`@cfxdevkit/defi-react`:** DeFi hooks — `usePoolTokens`, `useSwapQuote`, `useSwapExecute`, `useTokenPrice`, `useScannerAccount`.

**`@cfxdevkit/theme`:** Design system — Mantine theme config, CSS custom properties, design tokens.

---

### Layer 3 — `cfxdevkit/game` *(future)*

| | |
|---|---|
| **Repo** | `cfxdevkit/game` |
| **Packages** | `@cfxdevkit/game-core` · `@cfxdevkit/phaser` · `@cfxdevkit/react-phaser` |
| **Status** | 🔮 Future — Phase 8 (Sep 2026+) |

**Purpose:** Shared game layer for all on-chain games. `game-core` is framework-agnostic; `@cfxdevkit/phaser` is the Phaser 3 plugin (`BlockchainSceneMixin`, NFT resolver, session key integration); `@cfxdevkit/react-phaser` bridges React + Phaser via an EventBus. See [04-game-layer.md](./04-game-layer.md).

---

### Tooling — `cfxdevkit/devnode`

| | |
|---|---|
| **Repo** | `cfxdevkit/devnode` |
| **Packages** | `@cfxdevkit/devnode` (npm) · `@cfxdevkit/mcp-devnode` (MCP server) |
| **Status** | 🆕 New repo (from `devkit/packages/devnode` + `devtools/devkit` + `devtools/devkit-ui`) |

**Purpose:** Local Conflux node management. The npm package wraps `@xcfx/node` for programmatic use. The MCP server exposes blockchain, compiler, and devnode tools to AI coding assistants (opencode, Claude Desktop, etc.). The Next.js `devkit-ui` provides a browser dashboard for non-AI users. The old `conflux-devkit` CLI is deprecated.

---

### Tooling — `cfxdevkit/devkit-workspace`

| | |
|---|---|
| **Repo** | `cfxdevkit/devkit-workspace` |
| **How to use** | `git clone https://github.com/cfxdevkit/devkit-workspace` |
| **Status** | 🔄 Template (actively evolving) |

**Purpose:** Pre-configured developer workspace. Contains VSCode extension (built locally from source), MCP server configuration, and devcontainer setup (DooD, sshd, opencode). Users clone the repo to get a ready-made environment — nothing is published to npm or the VSCode Marketplace.

---

## Application Repositories

| Repo | Type | Dependencies | Notes |
|---|---|---|---|
| `cfxdevkit/cas` | DeFi automation app | `@cfxdevkit/web` · `@cfxdevkit/defi` · `rest-clients` | Extracted from `devkit/apps/cas`; own repo |
| `cfxdevkit/chainbrawler` | On-chain RPG | `@cfxdevkit/web` (Phase 7); `@cfxdevkit/game` (Phase 8) | Stays as own repo; consumes shared layers |
| `cfxdevkit/conflux-phaser` | Game template | `@cfxdevkit/web` | Refactored to use web layer; thin example |
| `cfxdevkit/full-stack-template` | Educational template | `@cfxdevkit/sdk` · `@cfxdevkit/chain` | Beginner entry point |
| `cfxdevkit/privy-conflux` | Auth template | `@cfxdevkit/wallet-connect` | Privy embedded wallet example |

---

## Archived Repositories

All archived repos are set to **read-only** on GitHub. They remain accessible for historical reference but receive no further updates.

| Repository | Archived in Phase | Superseded by |
|---|---|---|
| `conflux-devkit` (old SDK) | Phase 2 | `cfxdevkit/sdk` |
| `conflux-box` | Phase 2 | — (prototype, superseded) |
| `aiflux-starter` | Phase 2 | `devkit-workspace` MCP server |
| `chainbraler_WIP` | Phase 2 | `chainbrawler_dev` (active) |
| `satochip` | Phase 2 | `@cfxdevkit/security` in `cfxdevkit/sdk` |
| `core-hardhat-template` | Phase 3 | `cfxdevkit/contracts-factory` |
| `espace-hardhat-template` | Phase 3 | `cfxdevkit/contracts-factory` |
| `core-scanner` | Phase 4a | `@cfxdevkit/confluxscan-core` |
| `espace-scanner` | Phase 4a | `@cfxdevkit/confluxscan-espace` |
| `geckoterminal` | Phase 4a | `@cfxdevkit/geckoterminal` |
| `defillama` | Phase 4a | `@cfxdevkit/defillama` |
| `devkit-connector` | Phase 6 | `cfxdevkit/devnode` |
| `deno-cli` | Phase 6 | `cfxdevkit/devnode` |
| `devkit-cli` | Phase 6 | `cfxdevkit/devnode` |

---

## Package Name Quick Reference

| Old name | New name | Status |
|---|---|---|
| `@cfxdevkit/core` | `@cfxdevkit/sdk` | Renamed |
| `@cfxdevkit/wallet` | `@cfxdevkit/sdk/wallet` | Merged (sub-path import) |
| `@cfxdevkit/services` (crypto) | `@cfxdevkit/security` | Renamed + satochip added |
| `@cfxdevkit/services` (Swappi) | `@cfxdevkit/defi` | Extracted to new repo |
| `@cfxdevkit/protocol` | `@cfxdevkit/protocol` | Moved to contracts-factory |
| `@cfxdevkit/contracts` | `@cfxdevkit/contracts` | Moved to contracts-factory |
| `core-scanner` npm package | `@cfxdevkit/confluxscan-core` | Regenerated via hey-api |
| `espace-scanner` npm package | `@cfxdevkit/confluxscan-espace` | Regenerated via hey-api |
| `geckoterminal` npm package | `@cfxdevkit/geckoterminal` | Regenerated via hey-api |
| `defillama` npm package | `@cfxdevkit/defillama` | Regenerated via hey-api |
| `conflux-devkit` CLI | *(deprecated)* | No replacement CLI; use MCP server |
