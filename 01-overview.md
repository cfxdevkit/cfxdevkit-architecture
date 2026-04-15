# CFXDevKit — Current State vs Proposed State

## 1. Current State — What We Have

### Repository Inventory

| Repository | Type | Status | Problem |
|---|---|---|---|
| `devkit` | Monorepo (SDK + apps + devtools) | Active, recently refactored | Too broad — mixes base library, contract devtools, CLI apps, React UI layers, and CAS app |
| `devkit-workspace` | Monorepo (VSCode ext + MCP + devcontainer) | Active | Good scope, needs minor cleanup |
| `conflux-devkit` | Old SDK monorepo | Superseded | Duplicates `devkit`; needs full migration |
| `core-scanner` | Standalone package | Published | Should be merged with `espace-scanner` |
| `espace-scanner` | Standalone package | Published | Should be merged with `core-scanner` |
| `geckoterminal` | Standalone package | Published | Orphaned — belongs in a data layer |
| `defillama` | Standalone package | Published | Orphaned — belongs in a data layer |
| `core-hardhat-template` | Template repo | Stale | Superseded by `devtools/contracts` in `devkit` |
| `espace-hardhat-template` | Template repo | Stale | Superseded by `devtools/contracts` in `devkit` |
| `full-stack-template` | Template/tutorial | Educational | Needs to consume clean published packages |
| `devkit-connector` | Full-stack demo | Stale | Functionality absorbed in other repos |
| `conflux-box` | Demo frontend app | Archive | Was a prototype of conflux-devkit; superseded |
| `conflux-phaser` | Game + blockchain template | Active | Missing a proper game integration layer |
| `privy-conflux` | Auth template | Active | Good scope |
| `chainbrawler` | On-chain game | Active | Good scope, keep separate |
| `cas` | DeFi automation app | Active | App logic belongs in `defi` layer; app in own repo |
| `satochip` | Hardware wallet adapter | Prototype | Belongs in security layer |
| `deno-cli` | Deno CLI tool | Stale | Functionality covered by newer CLI tools |
| `devkit-cli` | Node CLI tool | Stale | Merge into `devnode` tooling |
| `aiflux-starter` | AI agent starter | Archive | MCP server in devkit-workspace is preferred AI integration path |
| `chainbraler_WIP` | Old game prototype | Archive | Typo-named dir; superseded by `chainbrawler_dev` (active) |

### Current Structural Problems

```mermaid
graph TD
    classDef devkitCls fill:#b71c1c,color:#ffffff,stroke:#7f0000,stroke-width:1px
    classDef standaloneCls fill:#e65100,color:#ffffff,stroke:#bf360c,stroke-width:1px
    classDef appsCls fill:#1b5e20,color:#ffffff,stroke:#003300,stroke-width:1px
    classDef wsCls fill:#0d47a1,color:#ffffff,stroke:#002171,stroke-width:1px

    subgraph devkit["devkit (monorepo) — TOO BROAD"]
        dk_core["packages/core\n(RPC + wallet + contracts)"]:::devkitCls
        dk_wallet["packages/wallet"]:::devkitCls
        dk_services["packages/services\n(encryption + Swappi)"]:::devkitCls
        dk_compiler["packages/compiler\n(solc-js runtime)"]:::devkitCls
        dk_devnode["packages/devnode\n(node lifecycle)"]:::devkitCls
        dk_contracts["packages/contracts\n(generated ABIs)"]:::devkitCls
        dk_protocol["packages/protocol\n(raw ABIs)"]:::devkitCls
        dk_executor["packages/executor\n(CAS keeper)"]:::devkitCls
        dk_defi_react["packages/defi-react"]:::devkitCls
        dk_react["packages/react"]:::devkitCls
        dk_wc["packages/wallet-connect\n(wagmi+ConnectKit)"]:::devkitCls
        dk_theme["packages/theme"]:::devkitCls
        dk_devtools_contracts["devtools/contracts\n(Hardhat + codegen)"]:::devkitCls
        dk_devtools_devkit["devtools/devkit\n(Express CLI)"]:::devkitCls
        dk_devtools_ui["devtools/devkit-ui\n(Next.js UI)"]:::devkitCls
        dk_app_cas["apps/cas"]:::devkitCls
        dk_app_template["apps/template"]:::devkitCls
    end

    subgraph standalone["Standalone repos — SCATTERED"]
        s_core_scanner["core-scanner"]:::standaloneCls
        s_espace_scanner["espace-scanner"]:::standaloneCls
        s_gecko["geckoterminal"]:::standaloneCls
        s_defillama["defillama"]:::standaloneCls
        s_core_hh["core-hardhat-template"]:::standaloneCls
        s_espace_hh["espace-hardhat-template"]:::standaloneCls
        s_old_devkit["conflux-devkit (old)"]:::standaloneCls
        s_satochip["satochip"]:::standaloneCls
    end

    subgraph apps["Application repos — MIXED QUALITY"]
        a_box["conflux-box"]:::appsCls
        a_phaser["conflux-phaser\n(no shared game layer)"]:::appsCls
        a_brawler["chainbrawler\n(own game layer, not shared)"]:::appsCls
        a_privy["privy-conflux"]:::appsCls
        a_fst["full-stack-template"]:::appsCls
        a_connector["devkit-connector (stale)"]:::appsCls
        a_cas["cas"]:::appsCls
    end

    subgraph workspace["devkit-workspace (OK scope)"]
        w_vscode["vscode-extension"]:::wsCls
        w_mcp["mcp-server"]:::wsCls
        w_shared["shared"]:::wsCls
    end

    style devkit fill:#ffcccc,stroke:#cc0000,color:#1a1a1a
    style standalone fill:#ffffcc,stroke:#cccc00,color:#1a1a1a
    style apps fill:#ccffcc,stroke:#00cc00,color:#1a1a1a
    style workspace fill:#ccccff,stroke:#0000cc,color:#1a1a1a
```

### Core Problems

- `devkit` mixes **6 distinct concerns** in one monorepo: base RPC lib, security/keystore, DeFi services, contract factory/codegen, local dev node tooling, and React UI layers.
- Scanner libraries are **duplicated** (`core-scanner` + `espace-scanner`) with no shared base.
- Market data packages (`geckoterminal`, `defillama`) are **orphaned** — no clear home.
- Hardhat templates are **stale** — superseded by `devtools/contracts` but still published as separate repos.
- The `conflux-devkit` old SDK creates **confusion** about which SDK to use.
- `cas` app lives both as an `apps/` entry in `devkit` AND as a standalone repo.
- **No shared game integration layer** — `chainbrawler` built its own blockchain hooks from scratch; `conflux-phaser` uses RainbowKit with no shared abstractions. Every game dev starts from zero.

---

## 2. Proposed State — Target Architecture Overview

```mermaid
graph TD
    classDef layer0 fill:#1565C0,color:#ffffff,stroke:#0d47a1,stroke-width:2px
    classDef layer1 fill:#2E7D32,color:#ffffff,stroke:#1b5e20,stroke-width:2px
    classDef layer2 fill:#E65100,color:#ffffff,stroke:#bf360c,stroke-width:2px
    classDef layer3 fill:#880E4F,color:#ffffff,stroke:#560027,stroke-width:2px
    classDef toolsCls fill:#4A148C,color:#ffffff,stroke:#311b92,stroke-width:2px
    classDef appsCls fill:#4e342e,color:#ffffff,stroke:#3e2723,stroke-width:1px
    classDef archiveCls fill:#616161,color:#ffffff,stroke:#424242,stroke-width:1px
    classDef futureCls fill:#546e7a,color:#ffffff,stroke:#37474f,stroke-width:1px,stroke-dasharray:5

    subgraph L0["🔵 Layer 0 — Chain Primitives"]
        chain_repo["cfxdevkit/chain\n@cfxdevkit/chain"]:::layer0
    end

    subgraph L1["🟢 Layer 1 — Core SDK"]
        sdk_repo["cfxdevkit/sdk\n@cfxdevkit/sdk · security"]:::layer1
    end

    subgraph L2["🟡 Layer 2 — Specialized Services"]
        contracts_repo["cfxdevkit/contracts-factory\n@cfxdevkit/contracts · protocol"]:::layer2
        compiler_repo["cfxdevkit/compiler\n@cfxdevkit/compiler"]:::layer2
        data_repo["cfxdevkit/rest-clients\n@cfxdevkit/confluxscan-core|espace\n@cfxdevkit/geckoterminal|defillama"]:::layer2
        defi_repo["cfxdevkit/defi\n@cfxdevkit/defi · executor"]:::layer2
    end

    subgraph L3["🔴 Layer 3 — UI Integration"]
        web_repo["cfxdevkit/web\n@cfxdevkit/wallet-connect\n@cfxdevkit/react · defi-react · theme"]:::layer3
        game_repo["cfxdevkit/game\n@cfxdevkit/game-core\n@cfxdevkit/phaser\n@cfxdevkit/react-phaser\n(future phase)"]:::futureCls
    end

    subgraph Tools["🟣 Developer Tooling"]
        devnode_repo["cfxdevkit/devnode\n@cfxdevkit/devnode + MCP server + devkit-ui"]:::toolsCls
        workspace_repo["cfxdevkit/devkit-workspace\n(workspace template — clone to use)"]:::toolsCls
    end

    subgraph Apps["⬛ Applications & Templates"]
        chainbrawler["chainbrawler"]:::appsCls
        cas_app["cas"]:::appsCls
        phaser_app["conflux-phaser"]:::appsCls
        fst["full-stack-template"]:::appsCls
        privy["privy-conflux"]:::appsCls
    end

    subgraph Archive["🗄️ Archive"]
        arch["conflux-box · aiflux-starter\nchainbraler_WIP · conflux-devkit\ncore-hardhat-template · espace-hardhat-template\ndevkit-connector · deno-cli · devkit-cli"]:::archiveCls
    end

    chain_repo --> sdk_repo
    chain_repo --> data_repo
    chain_repo --> contracts_repo
    sdk_repo --> compiler_repo
    sdk_repo --> defi_repo
    sdk_repo --> web_repo
    sdk_repo --> game_repo
    contracts_repo --> defi_repo
    contracts_repo --> web_repo
    contracts_repo --> game_repo
    data_repo --> web_repo
    data_repo --> game_repo
    defi_repo --> web_repo
    sdk_repo --> devnode_repo
    compiler_repo --> devnode_repo
    contracts_repo --> devnode_repo
    devnode_repo --> workspace_repo
    web_repo --> cas_app
    web_repo --> fst
    web_repo --> privy
    game_repo --> chainbrawler
    game_repo --> phaser_app
    defi_repo --> cas_app
    data_repo --> cas_app

    style L0 fill:#e3f2fd,stroke:#1565C0,stroke-width:2px,color:#1a1a1a
    style L1 fill:#e8f5e9,stroke:#2E7D32,stroke-width:2px,color:#1a1a1a
    style L2 fill:#fff8e1,stroke:#E65100,stroke-width:2px,color:#1a1a1a
    style L3 fill:#fce4ec,stroke:#880E4F,stroke-width:2px,color:#1a1a1a
    style Tools fill:#f3e5f5,stroke:#4A148C,stroke-width:2px,color:#1a1a1a
    style Apps fill:#efebe9,stroke:#3E2723,stroke-width:2px,color:#1a1a1a
    style Archive fill:#f5f5f5,stroke:#9E9E9E,stroke-width:1px,color:#1a1a1a
```
