# CFXDevKit — Layered Repository Specifications

## Layer 0 — Chain Primitives: `cfxdevkit/chain`

> **Scope:** Pure chain-level primitives — zero logic, zero side effects. The universal foundation every other package imports.

**Published:** `@cfxdevkit/chain`  
**Runtime deps:** none  
**Works in:** Node.js + Browser

**Currently scattered across:** `packages/core`, `packages/protocol`, `packages/contracts` in `devkit`

```mermaid
graph TD
    chain["@cfxdevkit/chain"]
    chain --> net["network-configs\n(chainId · rpcUrl · explorerUrl\nfor eSpace + Core, mainnet/testnet/local)"]
    chain --> types["type-definitions\n(Address · Hash · Hex · CFX amounts\nEpochNumber · StorageKey)"]
    chain --> precompile_abi["precompile-abis\n(AdminControl · Staking · CrossSpaceCall\nPoSRegister · ConfluxContext · ParamsControl\nSponsorWhitelistControl)"]
    chain --> std_abi["standard-abis\n(ERC20 · ERC721 · ERC1155 · WETH\nMulticall3)"]
    chain --> consts["constants\n(zero address · max uint · epoch intervals\ngenesis account list · system contract addresses)"]
```

---

## Layer 1 — Core SDK: `cfxdevkit/sdk`

> **Scope:** Low-level, isomorphic TypeScript SDK. Works in Node.js and browser. Only blockchain RPC and key management — no UI, no React, no Solidity.

**Published:**
- `@cfxdevkit/sdk` — RPC clients, contract I/O, HD wallet, tx batching, session keys, embedded wallet management. Use sub-path imports for tree-shaking: `@cfxdevkit/sdk/wallet`, `@cfxdevkit/sdk/clients`, etc.
- `@cfxdevkit/security` — AES-256 encryption, encrypted keystores, hardware wallet adapters

> **Note:** `@cfxdevkit/wallet` is **retired** — its code is merged into `@cfxdevkit/sdk`. Existing consumers should update their import path from `@cfxdevkit/wallet` to `@cfxdevkit/sdk/wallet`.

**Currently in:** `packages/core`, `packages/wallet`, `packages/services` (crypto parts) in `devkit`; `satochip` standalone repo

```mermaid
graph TD
    subgraph sdk_repo["cfxdevkit/sdk (pnpm monorepo)"]
        sdk["@cfxdevkit/sdk"]
        security["@cfxdevkit/security"]
    end

    sdk --> rpc_espace["EVM RPC Client\n(viem transport · eSpace)"]
    sdk --> rpc_core["Core Space RPC Client\n(cive transport)"]
    sdk --> contract_io["ContractReader\nContractWriter\nContractDeployer"]
    sdk --> hd_wallet["HD Wallet\n(mnemonic → accounts)"]
    sdk --> tx_batch["Tx Batching + gas estimation"]
    sdk --> client_mgr["ClientManager\n(network selector + fallback)"]
    sdk --> session_keys["sdk/wallet\n→ Session Keys\n→ EmbeddedWalletManager\n→ BatchExecutor"]

    security --> aes["AES-256-GCM Encryption"]
    security --> keystore_file["File Keystore\n(encrypted JSON, node-only)"]
    security --> keystore_mem["In-Memory Keystore\n(browser compatible)"]
    security --> hw_satochip["Satochip Adapter\n(hardware wallet)"]
    security --> hw_ledger["Ledger Adapter\n(future)"]

    chain_dep["@cfxdevkit/chain"] --> sdk
    chain_dep --> security
```

---

## Layer 2 — Contract Pipeline: `cfxdevkit/contracts-factory`

> **Scope:** The Solidity authoring and codegen pipeline. Contracts are written, tested, deployed, and type-generated here. Output is the published `@cfxdevkit/contracts` package.

**Published:**
- `@cfxdevkit/contracts` — Generated ABIs, bytecode, TypeScript bindings, deployed addresses
- `@cfxdevkit/protocol` — Raw Conflux precompile artifacts (low-level, for tooling scripts)

**Toolchain:** Hardhat + Ignition + `@wagmi/cli` codegen  
**Currently in:** `devtools/contracts` in `devkit`; replaces `core-hardhat-template` + `espace-hardhat-template`

```mermaid
graph LR
    subgraph factory["cfxdevkit/contracts-factory (monorepo)"]
        direction TB
        solidity["contracts/\nSolidity Sources\n(AutomationManager · SwappiPriceAdapter\nPermitHandler · ERC20Base\nVestingSchedule · StakingRewards\nGameRegistry · NFTItems · etc.)"]
        tests["test/\nHardhat tests\n(Core + eSpace suites)"]
        scripts["scripts/\nIgnition deploy modules\n(testnet + mainnet)"]
        codegen_cfg["codegen/\n@wagmi/cli config\n→ generates TypeScript bindings"]
    end

    solidity -->|"pnpm compile"| artifacts["artifacts/\n(ABI JSON + bytecode)"]
    artifacts -->|"pnpm codegen"| generated["packages/contracts/src/generated.ts\n(fully typed, tree-shakeable)"]
    generated -->|"pnpm build + publish"| npm_contracts["@cfxdevkit/contracts (npm)"]
    solidity -->|"low-level artifacts"| npm_protocol["@cfxdevkit/protocol (npm)"]

    subgraph bootstrap["Built-in catalog (npx conflux-devkit bootstrap)"]
        t1["ERC20Base"]
        t2["VestingSchedule"]
        t3["StakingRewards"]
        t4["AutomationManager"]
        t5["PermitHandler"]
        t6["GameRegistry"]
        t7["NFTItems"]
    end
    npm_contracts --> bootstrap
```

---

## Layer 2 — Runtime Compiler: `cfxdevkit/compiler`

> **Scope:** Runtime Solidity compilation and live contract deployment. Powers devkit-ui, MCP tools, and web-embedded compilers.

**Published:** `@cfxdevkit/compiler`  
**Service (not npm):** REST/WS API for compile + deploy

**Currently in:** `packages/compiler` + parts of `devtools/devkit` in `devkit`

```mermaid
graph TD
    subgraph compiler_repo["cfxdevkit/compiler"]
        pkg["@cfxdevkit/compiler\n(npm — browser + Node)"]
        service["compiler-service\n(Fastify API — server only)"]
    end

    pkg --> solcjs["solc-js runtime\n(WASM, browser+Node compatible)"]
    pkg --> templates["Contract Templates\n(pre-built contract snippets)"]
    pkg --> pipeline["Compile Pipeline\nsource → ABI + bytecode + errors"]
    pkg --> deployer["ContractDeployer\n(compile + deploy in one call)"]

    service --> rest_api["REST API\nPOST /compile\nPOST /deploy\nGET /templates\nGET /solc-versions"]
    service --> ws_api["WebSocket\nlive compilation diagnostics\n(errors · warnings · gas estimate)"]

    rest_api -->|"used by"| devnode_ui["conflux-devkit UI\n(Contracts tab)"]
    rest_api -->|"used by"| mcp_tools["MCP server tools\n(AI agent compile+deploy)"]
    rest_api -->|"used by"| third_party["3rd-party web apps\n(embed compiler)"]
    pkg -->|"direct usage in"| devnode_pkg["@cfxdevkit/devnode\n(local tests)"]
```

---

## Layer 2 — REST API Clients: `cfxdevkit/rest-clients`

> **Scope:** All REST-based, read-only data fetching from external services. No signing, no wallet. All clients are **generated** from OpenAPI specs using `@hey-api/openapi-ts` — types, SDK methods, Zod schemas, and TanStack Query hooks are all produced automatically from the spec.

> See **[03-rest-api-clients.md](./03-rest-api-clients.md)** for the full specification.

**Published:**
- `@cfxdevkit/confluxscan-core` — ConfluxScan Core Space API (accounts, contracts, NFT, epochs)
- `@cfxdevkit/confluxscan-espace` — ConfluxScan eSpace API (accounts, tokens, blocks, traces)
- `@cfxdevkit/geckoterminal` — GeckoTerminal DEX analytics (pools, OHLCV, trending)
- `@cfxdevkit/defillama` — DeFi Llama TVL and protocol data

**Currently in:** `core-scanner`, `espace-scanner`, `geckoterminal`, `defillama` standalone repos (hand-written; to be replaced by generated clients)

```mermaid
graph TD
    subgraph rest_repo["cfxdevkit/rest-clients (monorepo)"]
        specs["specs/\n(OpenAPI YAML — source of truth)\nconfluxscan-core · espace\ngeckoterminal · defillama"]
        codegen["@hey-api/openapi-ts\n(codegen pipeline)"]
        core_pkg["@cfxdevkit/confluxscan-core\n= generated types + SDK\n+ Zod schemas\n+ TanStack Query hooks\n+ thin CFX wrapper"]
        espace_pkg["@cfxdevkit/confluxscan-espace\n(same structure)"]
        gecko_pkg["@cfxdevkit/geckoterminal\n(same structure)"]
        llama_pkg["@cfxdevkit/defillama\n(same structure)"]
        shared["@cfxdevkit/rest-shared\n(base client · formatters\nerror classes · pagination)"]
    end

    specs -->|"pnpm codegen"| codegen
    codegen --> core_pkg
    codegen --> espace_pkg
    codegen --> gecko_pkg
    codegen --> llama_pkg
    shared --> core_pkg
    shared --> espace_pkg
    shared --> gecko_pkg
    shared --> llama_pkg

    core_pkg -->|"queries"| api_core["https://api.confluxscan.net"]
    espace_pkg -->|"queries"| api_espace["https://evmapi.confluxscan.net"]
    gecko_pkg -->|"queries"| api_gecko["https://api.geckoterminal.com"]
    llama_pkg -->|"queries"| api_llama["https://api.llama.fi"]
```

---

## Layer 2 — DeFi Protocols: `cfxdevkit/defi`

> **Scope:** Higher-level DeFi protocol integrations and on-chain automation strategies.

**Published:**
- `@cfxdevkit/defi` — Swappi DEX, LP helpers, price adapters, staking helpers
- `@cfxdevkit/executor` — Automation keeper (Limit Orders, DCA, TWAP)

**Currently in:** `packages/services` (Swappi), `packages/executor` in `devkit`; `cas` standalone

```mermaid
graph TD
    subgraph defi_repo["cfxdevkit/defi (monorepo)"]
        defi_pkg["@cfxdevkit/defi"]
        exec_pkg["@cfxdevkit/executor"]
    end

    defi_pkg --> swappi["SwappiService\n(swap · quote · price)"]
    defi_pkg --> lp["LP Helpers\n(pool resolution · pair data)"]
    defi_pkg --> price["PriceAdapters\n(SwappiPriceAdapter\nChainlink future)"]
    defi_pkg --> staking["StakingHelpers\n(PoS staking · rewards)"]
    defi_pkg --> cross_space["CrossSpaceHelpers\n(eSpace ↔ Core bridging)"]

    exec_pkg --> automation["AutomationManager\n(on-chain strategy registry)"]
    exec_pkg --> limit["LimitOrderExecutor"]
    exec_pkg --> dca["DCAExecutor\n(Dollar Cost Averaging)"]
    exec_pkg --> twap["TWAPExecutor"]
    exec_pkg --> keeper["KeeperRuntime\n(off-chain execution loop\npoll · check · execute)"]

    core_dep["@cfxdevkit/sdk"] --> defi_pkg
    contracts_dep["@cfxdevkit/contracts"] --> exec_pkg
    defi_pkg --> exec_pkg
```

---

## Layer 3 — Web / React: `cfxdevkit/web`

> **Scope:** Everything React + browser wallet. Requires `react` as a peer dep. wagmi config, ConnectKit/Privy wrappers, headless components, DeFi hooks, design system.

**Published:**
- `@cfxdevkit/wallet-connect` — wagmi v2 + ConnectKit + SIWE + Privy adapters
- `@cfxdevkit/react` — Headless render-prop components
- `@cfxdevkit/defi-react` — DeFi-specific React hooks
- `@cfxdevkit/theme` — Design system (Mantine config, CSS variables, tokens)

**Currently in:** `packages/wallet-connect`, `packages/react`, `packages/defi-react`, `packages/theme` in `devkit`

```mermaid
graph TD
    subgraph web_repo["cfxdevkit/web (monorepo)"]
        theme["@cfxdevkit/theme\n(zero React deps)"]
        wc["@cfxdevkit/wallet-connect"]
        react_pkg["@cfxdevkit/react"]
        defi_react["@cfxdevkit/defi-react"]
    end

    theme --> tokens["Design tokens\n(colors · spacing · radii)"]
    theme --> mantine_cfg["Mantine theme config"]
    theme --> css_vars["CSS custom properties"]

    wc --> wagmi_cfg["wagmiConfig\n(Conflux chains preset)"]
    wc --> connect_kit["ConnectKit provider"]
    wc --> privy_adapter["Privy adapter\n(embedded wallet)"]
    wc --> siwe["SIWE\n(Sign-In With Ethereum)"]
    wc --> auth_provider["AuthProvider (React context)"]
    wc --> wallet_connect_btn["<WalletConnect />"]

    react_pkg --> connect_btn["<ConnectButton />"]
    react_pkg --> account_card["<AccountCard />"]
    react_pkg --> contract_reader["<ContractReader />"]
    react_pkg --> contract_writer["<ContractWriter />"]
    react_pkg --> swap_widget["<SwapWidget />"]
    react_pkg --> network_badge["<NetworkBadge />"]

    defi_react --> pool_hooks["usePoolTokens\nuseBalanceEnriched"]
    defi_react --> swap_hooks["useSwapQuote\nuseSwapExecute"]
    defi_react --> price_hooks["useTokenPrice\nuseHistoricalPrice"]
    defi_react --> scanner_hooks["useScannerAccount\nuseScannerTxHistory"]

    theme --> react_pkg
    wc --> react_pkg
    react_pkg --> defi_react

    core_dep["@cfxdevkit/sdk"] --> wc
    defi_dep["@cfxdevkit/defi"] --> defi_react
    data_dep["@cfxdevkit/confluxscan-*"] --> defi_react
```

---

## Layer 3 — Game Engine Integration: `cfxdevkit/game`

> See **[04-game-layer.md](./04-game-layer.md)** for the full specification.

**Published:**
- `@cfxdevkit/game-core` — Framework-agnostic on-chain game state hooks and contract bindings
- `@cfxdevkit/phaser` — Phaser 3 plugin for blockchain connectivity
- `@cfxdevkit/react-phaser` — React bridge for embedding Phaser + wallet in a React app

---

## Tooling: `cfxdevkit/devnode`

> **Scope:** Local Conflux development node — programmatic node lifecycle management, Express management API, MCP server, and Next.js dashboard. The old `conflux-devkit` CLI is **deprecated**; the preferred integration pattern is MCP tools consumed by AI coding assistants (e.g. opencode) or direct API calls.

**Published:**
- `@cfxdevkit/devnode` — `@xcfx/node` lifecycle management (dev/test only)
- `@cfxdevkit/mcp-devnode` — MCP server exposing node + compiler + scanner tools to AI agents

**Currently in:** `packages/devnode`, `devtools/devkit`, `devtools/devkit-ui` in `devkit`

```mermaid
graph LR
    subgraph devnode_repo["cfxdevkit/devnode (monorepo)"]
        devnode_pkg["@cfxdevkit/devnode\n(npm, peerDep: dev only)"]
        mcp_devnode["@cfxdevkit/mcp-devnode\n(MCP server — AI agent tools)"]
        api_server["Express API server"]
        ui["devkit-ui\n(Next.js dashboard)"]
    end

    devnode_pkg --> xcfx["@xcfx/node\n(native: Linux x64/ARM64\nmacOS ARM64 · Windows x64)"]
    devnode_pkg --> ServerManager["ServerManager\n(start · stop · mine · faucet)"]

    mcp_devnode --> blockchain_tools["blockchain tools\n(query · read contracts)"]
    mcp_devnode --> compiler_tools["compiler tools\n(compile Solidity · deploy)"]
    mcp_devnode --> devnode_tools["devnode tools\n(mine · faucet · lifecycle)"]

    api_server --> devnode_pkg
    api_server --> compiler_svc["@cfxdevkit/compiler"]
    ui -->|"HTTP + WebSocket"| api_server

    ui --> node_tab["Node\n(start/stop/mine/network)"]
    ui --> accounts_tab["Accounts\n(genesis · faucet · fund)"]
    ui --> contracts_tab["Contracts\n(compile · deploy · templates)"]
    ui --> bootstrap_tab["Bootstrap\n(deploy catalog)"]
    ui --> wallet_tab["Wallet\n(setup wizard · keystore)"]
```

---

## Tooling: `cfxdevkit/devkit-workspace`

> **Scope:** Generic developer workspace template. Users **clone this repo** to get a pre-configured development environment. No Conflux app logic — pure tooling layer. Structure and features are actively evolving.

**How to use:** `git clone https://github.com/cfxdevkit/devkit-workspace my-project`

```mermaid
graph TD
    subgraph workspace_repo["cfxdevkit/devkit-workspace (template repo)"]
        vscode_ext["cfxdevkit-workspace-ext\n(VSCode/VSCodium extension — built locally or installed from VSIX)"]
        mcp_srv["@cfxdevkit/mcp-server\n(AI agent MCP tools — started locally)"]
        devcontainer[".devcontainer/\n(Codespaces + DooD + sshd :2222)"]
    end

    vscode_ext --> docker_cmds["Docker stack\n(up · down · restart · logs · ps)"]
    vscode_ext --> settings_sync["Workspace settings sync"]

    mcp_srv --> blockchain_tools["Blockchain tools\n(query chain · read contracts)"]
    mcp_srv --> compiler_tools["Compiler tools\n(compile Solidity · deploy)"]
    mcp_srv --> devnode_tools["DevNode tools\n(mine · faucet · node lifecycle)"]
    mcp_srv --> scanner_tools["Scanner tools\n(tx history · token balances)"]

    devcontainer --> dood["DooD (Docker-outside-of-Docker)"]
    devcontainer --> sshd["sshd :2222 (VSCodium Remote SSH)"]
    devcontainer --> opencode["OpenCode AI (free Zen tier)"]
```
