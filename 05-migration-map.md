# CFXDevKit — Migration Map

## Where Does Every Current Package / File Go?

```mermaid
flowchart LR
    subgraph current["CURRENT LOCATION"]
        c1["devkit/packages/core"]
        c2["devkit/packages/wallet"]
        c3["devkit/packages/services\n(crypto/keystore)"]
        c4["devkit/packages/services\n(Swappi DEX)"]
        c5["devkit/packages/compiler"]
        c6["devkit/packages/devnode"]
        c7["devkit/packages/contracts"]
        c8["devkit/packages/protocol"]
        c9["devkit/packages/executor"]
        c10["devkit/packages/defi-react"]
        c11["devkit/packages/react"]
        c12["devkit/packages/wallet-connect"]
        c13["devkit/packages/theme"]
        c14["devkit/devtools/contracts\n(Hardhat project)"]
        c15["devkit/devtools/devkit\n(Express CLI)"]
        c16["devkit/devtools/devkit-ui\n(Next.js UI)"]
        c17["devkit/apps/cas"]
        c18["core-scanner (standalone)"]
        c19["espace-scanner (standalone)"]
        c20["geckoterminal (standalone)"]
        c21["defillama (standalone)"]
        c22["satochip (standalone)"]
        c23["core-hardhat-template"]
        c24["espace-hardhat-template"]
        c25["conflux-devkit (old SDK)"]
        c26["chainbrawler/packages/core"]
        c27["chainbrawler/packages/react"]
        c28["chainbrawler/packages/contract"]
        c29["conflux-phaser (wiring)"]
        c30["devkit-connector"]
        c31["deno-cli"]
        c32["devkit-cli"]
    end

    subgraph target["NEW HOME"]
        t_chain["cfxdevkit/chain"]
        t_sdk["cfxdevkit/sdk"]
        t_contracts["cfxdevkit/contracts-factory"]
        t_compiler["cfxdevkit/compiler"]
        t_data["cfxdevkit/rest-clients"]
        t_defi["cfxdevkit/defi"]
        t_web["cfxdevkit/web"]
        t_game["cfxdevkit/game"]
        t_devnode["cfxdevkit/devnode"]
        t_cas_app["cfxdevkit/cas (own app repo)"]
        t_chainbrawler["cfxdevkit/chainbrawler\n(stays, consumes game layer)"]
        t_phaser_app["cfxdevkit/conflux-phaser\n(stays, refactored)"]
        t_retire["ARCHIVE / RETIRE"]
    end

    c1 --> t_sdk
    c2 --> t_sdk
    c3 --> t_sdk
    c4 --> t_defi
    c5 --> t_compiler
    c6 --> t_devnode
    c7 --> t_chain
    c8 --> t_chain
    c9 --> t_defi
    c10 --> t_web
    c11 --> t_web
    c12 --> t_web
    c13 --> t_web
    c14 --> t_contracts
    c15 --> t_devnode
    c16 --> t_devnode
    c17 --> t_cas_app
    c18 --> t_data
    c19 --> t_data
    c20 --> t_data
    c21 --> t_data
    c22 --> t_sdk
    c23 --> t_retire
    c24 --> t_retire
    c25 --> t_retire
    c26 --> t_game
    c27 --> t_game
    c28 --> t_contracts
    c29 --> t_game
    c30 --> t_retire
    c31 --> t_retire
    c32 --> t_retire
```

---

## Detailed Migration Table

### From `devkit` (current monorepo)

| Current path | New repository | New package | Notes |
|---|---|---|---|
| `packages/core` | `cfxdevkit/sdk` | `@cfxdevkit/sdk` | Renamed from `@cfxdevkit/core`; extract chain configs to `chain` |
| `packages/wallet` | `cfxdevkit/sdk` | `@cfxdevkit/sdk/wallet` | **Merged into sdk** — retire `@cfxdevkit/wallet` package |
| `packages/services` (crypto) | `cfxdevkit/sdk` | `@cfxdevkit/security` | Rename; add Satochip adapter |
| `packages/services` (Swappi) | `cfxdevkit/defi` | `@cfxdevkit/defi` | Extract DeFi logic |
| `packages/compiler` | `cfxdevkit/compiler` | `@cfxdevkit/compiler` | Move as-is + add service layer |
| `packages/devnode` | `cfxdevkit/devnode` | `@cfxdevkit/devnode` | Move as-is |
| `packages/contracts` | `cfxdevkit/chain` | `@cfxdevkit/chain` (partial) | Static ABIs + addresses → chain; generated types from codegen → contracts |
| `packages/protocol` | `cfxdevkit/chain` | `@cfxdevkit/chain` | Precompile ABIs become part of chain |
| `packages/executor` | `cfxdevkit/defi` | `@cfxdevkit/executor` | Move as-is |
| `packages/defi-react` | `cfxdevkit/web` | `@cfxdevkit/defi-react` | Move as-is |
| `packages/react` | `cfxdevkit/web` | `@cfxdevkit/react` | Move as-is |
| `packages/wallet-connect` | `cfxdevkit/web` | `@cfxdevkit/wallet-connect` | Add Privy adapter |
| `packages/theme` | `cfxdevkit/web` | `@cfxdevkit/theme` | Move as-is |
| `devtools/contracts` | `cfxdevkit/contracts-factory` | `@cfxdevkit/contracts` + `@cfxdevkit/protocol` | Becomes own repo; Solidity sources stay here |
| `devtools/devkit` | `cfxdevkit/devnode` | `@cfxdevkit/mcp-devnode` | Migrate to MCP server (old CLI deprecated) |
| `devtools/devkit-ui` | `cfxdevkit/devnode` | (internal Next.js app) | Move as-is |
| `apps/cas` | `cfxdevkit/cas` | (standalone app) | Extract to own repo |
| `apps/template` | `cfxdevkit/full-stack-template` | (template update) | Update to consume new packages |

### From standalone repositories

| Current repo | New repository | Action |
|---|---|---|
| `core-scanner` | `cfxdevkit/rest-clients` | Merge → `@cfxdevkit/confluxscan-core` (generated via hey-api) |
| `espace-scanner` | `cfxdevkit/rest-clients` | Merge → `@cfxdevkit/confluxscan-espace` (generated via hey-api) |
| `geckoterminal` | `cfxdevkit/rest-clients` | Merge → `@cfxdevkit/geckoterminal` (generated via hey-api) |
| `defillama` | `cfxdevkit/rest-clients` | Merge → `@cfxdevkit/defillama` (generated via hey-api) |
| `satochip` | `cfxdevkit/sdk` | Merge → `@cfxdevkit/security` (hardware wallet adapter) |
| `conflux-devkit` | — | **ARCHIVE** (replaced by `cfxdevkit/sdk` + MCP-based devnode) |
| `core-hardhat-template` | — | **ARCHIVE** (replaced by `cfxdevkit/contracts-factory`) |
| `espace-hardhat-template` | — | **ARCHIVE** (replaced by `cfxdevkit/contracts-factory`) |
| `devkit-connector` | — | **ARCHIVE** (functionality absorbed) |
| `deno-cli` | — | **ARCHIVE** (Node CLI covers same ground) |
| `devkit-cli` | `cfxdevkit/devnode` | Merge useful parts into devnode tooling |
| `conflux-box` | — | **ARCHIVE** (was prototype of conflux-devkit; superseded) |
| `aiflux-starter` | — | **ARCHIVE** (MCP server in devkit-workspace is preferred AI path) |
| `privy-conflux` | `cfxdevkit/web` | Privy adapter moves to `@cfxdevkit/wallet-connect`; starter template stays as own repo |

### From game repositories

| Current location | New repository | Action |
|---|---|---|
| `chainbrawler/packages/core` (reusable game types + hooks) | `cfxdevkit/game` | Extract reusable parts → `@cfxdevkit/game-core` |
| `chainbrawler/packages/react` (React providers/hooks) | `cfxdevkit/game` | Extract reusable parts → `@cfxdevkit/react-phaser` |
| `chainbrawler/packages/contract` (game Solidity) | `cfxdevkit/contracts-factory` | Move Solidity → `contracts/game/` |
| `chainbrawler` (game-specific code) | `cfxdevkit/chainbrawler` | Stays — just becomes a consumer of game layer |
| `conflux-phaser` (Phaser + RainbowKit wiring) | `cfxdevkit/game` | Extract bridge → `@cfxdevkit/phaser`; `conflux-phaser` becomes thin example |

---

## Repositories to Archive

After migration is complete, archive (make read-only) these repositories:

| Repository | Reason |
|---|---|
| `conflux-devkit` | Superseded by `cfxdevkit/sdk` + MCP-based devnode |
| `core-hardhat-template` | Superseded by `cfxdevkit/contracts-factory` |
| `espace-hardhat-template` | Superseded by `cfxdevkit/contracts-factory` |
| `devkit-connector` | Functionality absorbed across `devnode` + `web` |
| `deno-cli` | Functionality covered by Node-based devnode tooling |
| `devkit-cli` | Merged into `devnode` tooling |
| `core-scanner` | Merged into `cfxdevkit/rest-clients` as `@cfxdevkit/confluxscan-core` |
| `espace-scanner` | Merged into `cfxdevkit/rest-clients` as `@cfxdevkit/confluxscan-espace` |
| `geckoterminal` | Merged into `cfxdevkit/rest-clients` as `@cfxdevkit/geckoterminal` |
| `defillama` | Merged into `cfxdevkit/rest-clients` as `@cfxdevkit/defillama` |
| `satochip` | Merged into `@cfxdevkit/security` in `cfxdevkit/sdk` |
| `conflux-box` | Prototype of conflux-devkit; superseded |
| `aiflux-starter` | MCP server in devkit-workspace is the preferred AI integration path |
| `chainbraler_WIP` | Typo-named old prototype of chainbrawler; superseded by `chainbrawler_dev` |
