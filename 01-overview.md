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
    subgraph devkit["devkit (monorepo) — TOO BROAD"]
        dk_core["packages/core\n(RPC + wallet + contracts)"]
        dk_wallet["packages/wallet"]
        dk_services["packages/services\n(encryption + Swappi)"]
        dk_compiler["packages/compiler\n(solc-js runtime)"]
        dk_devnode["packages/devnode\n(node lifecycle)"]
        dk_contracts["packages/contracts\n(generated ABIs)"]
        dk_protocol["packages/protocol\n(raw ABIs)"]
        dk_executor["packages/executor\n(CAS keeper)"]
        dk_defi_react["packages/defi-react"]
        dk_react["packages/react"]
        dk_wc["packages/wallet-connect\n(wagmi+ConnectKit)"]
        dk_theme["packages/theme"]
        dk_devtools_contracts["devtools/contracts\n(Hardhat + codegen)"]
        dk_devtools_devkit["devtools/devkit\n(Express CLI)"]
        dk_devtools_ui["devtools/devkit-ui\n(Next.js UI)"]
        dk_app_cas["apps/cas"]
        dk_app_template["apps/template"]
    end

    subgraph standalone["Standalone repos — SCATTERED"]
        s_core_scanner["core-scanner"]
        s_espace_scanner["espace-scanner"]
        s_gecko["geckoterminal"]
        s_defillama["defillama"]
        s_core_hh["core-hardhat-template"]
        s_espace_hh["espace-hardhat-template"]
        s_old_devkit["conflux-devkit (old)"]
        s_satochip["satochip"]
    end

    subgraph apps["Application repos — MIXED QUALITY"]
        a_box["conflux-box"]
        a_phaser["conflux-phaser\n(no shared game layer)"]
        a_brawler["chainbrawler\n(own game layer, not shared)"]
        a_privy["privy-conflux"]
        a_fst["full-stack-template"]
        a_connector["devkit-connector (stale)"]
        a_cas["cas"]
    end

    subgraph workspace["devkit-workspace (OK scope)"]
        w_vscode["vscode-extension"]
        w_mcp["mcp-server"]
        w_shared["shared"]
    end

    style devkit fill:#ffcccc,stroke:#cc0000
    style standalone fill:#ffffcc,stroke:#cccc00
    style apps fill:#ccffcc,stroke:#00cc00
    style workspace fill:#ccccff,stroke:#0000cc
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
    subgraph L0["🔵 Layer 0 — Chain Primitives"]
        chain_repo["cfxdevkit/chain\n@cfxdevkit/chain"]
    end

    subgraph L1["🟢 Layer 1 — Core SDK"]
        sdk_repo["cfxdevkit/sdk\n@cfxdevkit/sdk · security"]
    end

    subgraph L2["🟡 Layer 2 — Specialized Services"]
        contracts_repo["cfxdevkit/contracts-factory\n@cfxdevkit/contracts · protocol"]
        compiler_repo["cfxdevkit/compiler\n@cfxdevkit/compiler"]
        data_repo["cfxdevkit/rest-clients\n@cfxdevkit/confluxscan-core|espace\n@cfxdevkit/geckoterminal|defillama"]
        defi_repo["cfxdevkit/defi\n@cfxdevkit/defi · executor"]
    end

    subgraph L3["🔴 Layer 3 — UI Integration"]
        web_repo["cfxdevkit/web\n@cfxdevkit/wallet-connect\n@cfxdevkit/react · defi-react · theme"]
        game_repo["cfxdevkit/game\n@cfxdevkit/game-core\n@cfxdevkit/phaser\n@cfxdevkit/react-phaser\n(future phase)"]
    end

    subgraph Tools["🟣 Developer Tooling"]
        devnode_repo["cfxdevkit/devnode\n@cfxdevkit/devnode + MCP server + devkit-ui"]
        workspace_repo["cfxdevkit/devkit-workspace\n(workspace template — clone to use)"]
    end

    subgraph Apps["⬛ Applications & Templates"]
        chainbrawler["chainbrawler"]
        cas_app["cas"]
        phaser_app["conflux-phaser"]
        fst["full-stack-template"]
        privy["privy-conflux"]
    end

    subgraph Archive["🗄️ Archive"]
        arch["conflux-box · aiflux-starter\nchainbraler_WIP · conflux-devkit\ncore-hardhat-template · espace-hardhat-template\ndevkit-connector · deno-cli · devkit-cli"]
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

    style L0 fill:#e3f2fd,stroke:#1565C0,stroke-width:2px
    style L1 fill:#e8f5e9,stroke:#2E7D32,stroke-width:2px
    style L2 fill:#fff8e1,stroke:#E65100,stroke-width:2px
    style L3 fill:#fce4ec,stroke:#880E4F,stroke-width:2px
    style Tools fill:#f3e5f5,stroke:#4A148C,stroke-width:2px
    style Apps fill:#efebe9,stroke:#3E2723,stroke-width:2px
```
