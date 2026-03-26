# CFXDevKit — Migration Roadmap

> **Start date:** April 2026  
> Parallel tracks are shown — phases can run simultaneously where dependencies allow.

---

## Month-by-Month Calendar

```
APRIL 2026
  Phase 1  — Create cfxdevkit/chain; extract chain primitives from devkit
             (network configs · types · precompile ABIs · standard ABIs · constants)
  Phase 3  — (starts mid-April, parallel) Create cfxdevkit/contracts-factory;
             move devtools/contracts (Hardhat project)

MAY 2026
  Phase 1  — Publish @cfxdevkit/chain v1.0 ✓
  Phase 2  — Create cfxdevkit/sdk; rename core → @cfxdevkit/sdk; merge wallet + security + satochip
  Phase 3  — Run codegen; publish @cfxdevkit/contracts v2 ✓; archive hardhat templates
  Phase 2  — Publish @cfxdevkit/sdk v2 · @cfxdevkit/security v1 ✓
  Phase 2  — Archive: conflux-devkit · conflux-box · aiflux-starter · chainbraler_WIP

JUNE 2026
  Phase 4a — Create cfxdevkit/rest-clients; migrate all 4 data repos via hey-api codegen
             Publish @cfxdevkit/confluxscan-core|espace · geckoterminal · defillama v1 ✓
             Archive 4 standalone data repos
  Phase 4b — Create cfxdevkit/defi; extract Swappi + executor; extract CAS app
             Publish @cfxdevkit/defi v1 · @cfxdevkit/executor v1 ✓
  Phase 4c — Create cfxdevkit/compiler; move packages/compiler; add Fastify service
             Publish @cfxdevkit/compiler v2 ✓

JULY 2026
  Phase 5  — Create cfxdevkit/web; move all React packages; merge Privy adapter
             Publish @cfxdevkit/wallet-connect v2 + react + defi-react + theme ✓
  Phase 6  — Create cfxdevkit/devnode; migrate devtools → MCP server; move devkit-ui
             Publish @cfxdevkit/devnode · @cfxdevkit/mcp-devnode ✓
             Archive: devkit-connector · deno-cli · devkit-cli

AUGUST 2026
  Phase 7  — Update full-stack-template · refactor conflux-phaser · refactor chainbrawler
             Stabilisation + regression testing
             Documentation pass + compatibility matrix published
             ✅ Phases 1–7 complete — cfxdevkit ecosystem reorganised

SEPTEMBER 2026+ (Future)
  Phase 8  — Game Layer (deferred — starts when core SDK is stable)
             Create cfxdevkit/game; extract game-core from chainbrawler
             Build @cfxdevkit/phaser plugin + @cfxdevkit/react-phaser bridge
             Publish game-core · phaser · react-phaser v1 ✓
```

---

## Gantt View

```mermaid
gantt
    title CFXDevKit Ecosystem Reorganization — April to August 2026
    dateFormat  YYYY-MM-DD
    axisFormat  %b %d

    section April — Foundation
    Create cfxdevkit/chain                             :p1a, 2026-04-01, 5d
    Extract chain primitives (types · ABIs · configs)  :p1b, after p1a, 10d
    Publish @cfxdevkit/chain v1.0                      :milestone, p1d, after p1b, 0d

    section April–May — Contract Pipeline
    Create cfxdevkit/contracts-factory                 :p3a, 2026-04-14, 4d
    Move devtools/contracts (Hardhat project)          :p3b, after p3a, 7d
    Migrate game contracts + add Core Space config     :p3c, after p3b, 5d
    Run codegen → publish @cfxdevkit/contracts v2      :milestone, p3e, after p3c, 0d
    Archive hardhat templates                          :p3f, after p3e, 2d

    section May — SDK Refactor
    Create cfxdevkit/sdk                               :p2a, 2026-04-28, 3d
    Rename core → @cfxdevkit/sdk + merge wallet        :p2b, after p2a, 14d
    Merge services crypto + satochip → @cfxdevkit/security :p2d, after p2a, 10d
    Publish @cfxdevkit/sdk v2 · @cfxdevkit/security v1 :milestone, p2e, after p2b, 0d
    Archive conflux-devkit · conflux-box · aiflux-starter :p2f, after p2e, 3d

    section May–June — REST Clients
    Create cfxdevkit/rest-clients                      :p4a, 2026-05-19, 3d
    Migrate scanners (hey-api codegen)                 :p4b, after p4a, 10d
    Migrate geckoterminal + defillama                  :p4c, after p4a, 7d
    Publish all rest-clients packages v1               :milestone, p4d, after p4b, 0d
    Archive 4 standalone data repos                    :p4e, after p4d, 2d

    section May–June — DeFi Layer
    Create cfxdevkit/defi                              :p4f, 2026-05-19, 3d
    Extract Swappi + executor + CAS app                :p4g, after p4f, 10d
    Publish @cfxdevkit/defi v1 · executor v1           :milestone, p4j, after p4g, 0d

    section June — Compiler Service
    Create cfxdevkit/compiler                          :p4k, 2026-06-02, 3d
    Move packages/compiler + add Fastify service       :p4l, after p4k, 14d
    Publish @cfxdevkit/compiler v2                     :milestone, p4n, after p4l, 0d

    section June–July — Web Layer
    Create cfxdevkit/web                               :p5a, 2026-06-16, 3d
    Move wallet-connect · react · defi-react · theme   :p5b, after p5a, 10d
    Merge Privy adapter → wallet-connect               :p5c, after p5b, 7d
    Publish @cfxdevkit/web packages v2                 :milestone, p5d, after p5c, 0d

    section June–July — Dev Tooling
    Create cfxdevkit/devnode                           :p6a, 2026-06-16, 3d
    Move devtools/devkit → MCP server                  :p6b, after p6a, 10d
    Move packages/devnode + devkit-ui                  :p6c, after p6a, 7d
    Publish @cfxdevkit/devnode + mcp-devnode           :milestone, p6e, after p6b, 0d
    Archive devkit-connector · deno-cli · devkit-cli   :p6f, after p6e, 3d

    section July–August — App Updates
    Update full-stack-template                         :p7a, 2026-07-07, 7d
    Refactor conflux-phaser                            :p7b, 2026-07-07, 14d
    Refactor chainbrawler                              :p7c, 2026-07-14, 14d
    Stabilisation + regression testing                 :p7d, after p7c, 7d
    Documentation pass + compatibility matrix          :p7e, after p7d, 7d
    ✅ Reorganization complete                         :milestone, done, after p7e, 0d

    section September+ — Game Layer (future)
    Create cfxdevkit/game + extract game-core          :p8a, 2026-09-01, 21d
    Build @cfxdevkit/phaser + react-phaser             :p8b, after p8a, 28d
    Publish game layer v1                              :milestone, p8e, after p8b, 0d
```

---

## Phase Summary

| Phase | Month | Goal | Deliverable |
|---|---|---|---|
| **1 — Foundation** | April | Create `cfxdevkit/chain` — zero-dep primitives | `@cfxdevkit/chain` v1.0 |
| **2 — SDK Refactor** | May | Rename `core`→`sdk`; merge `wallet`; merge `security`+Satochip | `@cfxdevkit/sdk` v2 · `@cfxdevkit/security` v1 |
| **3 — Contracts** | April–May | Own repo for Solidity authoring + codegen | `@cfxdevkit/contracts` v2 · `@cfxdevkit/protocol` v2 |
| **4a — REST Clients** | May–June | Migrate 4 data repos to hey-api codegen pipeline | `@cfxdevkit/confluxscan-*` · `geckoterminal` · `defillama` v1 |
| **4b — DeFi** | May–June | Extract Swappi + executor + CAS app | `@cfxdevkit/defi` v1 · `executor` v1 |
| **4c — Compiler** | June | Own repo for runtime solc + Fastify API | `@cfxdevkit/compiler` v2 |
| **5 — Web Layer** | June–July | Move all React packages; merge Privy adapter | `@cfxdevkit/wallet-connect` v2 + others |
| **6 — Dev Tooling** | June–July | MCP-based devnode; clean workspace | `@cfxdevkit/devnode` · `mcp-devnode` |
| **7 — App Updates** | July–Aug | Update apps; archive stale repos | All apps on latest · stale repos archived |
| **8 — Game Layer** | Sep+ *(future)* | Shared Phaser+blockchain layer | `@cfxdevkit/game-core` · `phaser` · `react-phaser` v1 |

---

## Dependency Order (what must be done before what)

```mermaid
graph TD
    P1["Phase 1\n@cfxdevkit/chain v1.0\n(April)"]
    P2["Phase 2\n@cfxdevkit/sdk v2\n(May)"]
    P3["Phase 3\n@cfxdevkit/contracts v2\n(April–May)"]
    P4a["Phase 4a\nrest-clients v1\n(May–June)"]
    P4b["Phase 4b\ndefi v1\n(May–June)"]
    P4c["Phase 4c\ncompiler v2\n(June)"]
    P5["Phase 5\nweb v2\n(June–July)"]
    P6["Phase 6\ndevnode v2\n(June–July)"]
    P7["Phase 7\nApp Updates\n(July–Aug)"]
    P8["Phase 8\ngame v1\n(Sep+)"]

    P1 --> P2
    P1 --> P3
    P2 --> P4a
    P2 --> P4b
    P2 --> P4c
    P3 --> P4b
    P4a --> P5
    P4b --> P5
    P4c --> P6
    P5 --> P7
    P6 --> P7
    P2 --> P8
    P3 --> P8
    P7 -.->|"future"| P8

    style P1 fill:#e3f2fd,stroke:#1565C0,color:#1a1a1a
    style P2 fill:#e8f5e9,stroke:#2E7D32,color:#1a1a1a
    style P3 fill:#e8f5e9,stroke:#2E7D32,color:#1a1a1a
    style P4a fill:#fff8e1,stroke:#E65100,color:#1a1a1a
    style P4b fill:#fff8e1,stroke:#E65100,color:#1a1a1a
    style P4c fill:#fff8e1,stroke:#E65100,color:#1a1a1a
    style P5 fill:#fce4ec,stroke:#880E4F,color:#1a1a1a
    style P6 fill:#f3e5f5,stroke:#4A148C,color:#1a1a1a
    style P7 fill:#efebe9,stroke:#3E2723,color:#1a1a1a
    style P8 fill:#f5f5f5,stroke:#9E9E9E,stroke-dasharray:5,color:#1a1a1a
```

---

## Archive Actions Checklist

The following repositories must be **archived (set read-only)** during or after the relevant phase:

| Repository | Archived during | Reason |
|---|---|---|
| `conflux-devkit` (old SDK) | Phase 2 | Superseded by `cfxdevkit/sdk` |
| `conflux-box` | Phase 2 | Prototype of conflux-devkit; superseded |
| `aiflux-starter` | Phase 2 | MCP server in devkit-workspace is preferred AI path |
| `chainbraler_WIP` | Phase 2 | Typo-named old prototype; superseded by `chainbrawler_dev` |
| `core-hardhat-template` | Phase 3 | Superseded by `cfxdevkit/contracts-factory` |
| `espace-hardhat-template` | Phase 3 | Superseded by `cfxdevkit/contracts-factory` |
| `core-scanner` | Phase 4a | Merged into `cfxdevkit/rest-clients` |
| `espace-scanner` | Phase 4a | Merged into `cfxdevkit/rest-clients` |
| `geckoterminal` | Phase 4a | Merged into `cfxdevkit/rest-clients` |
| `defillama` | Phase 4a | Merged into `cfxdevkit/rest-clients` |
| `satochip` | Phase 2 | Merged into `@cfxdevkit/security` |
| `devkit-connector` | Phase 6 | Functionality absorbed |
| `deno-cli` | Phase 6 | Covered by devnode tooling |
| `devkit-cli` | Phase 6 | Merged into devnode |

---

## Architecture Decisions Log

### Decision 1 — `chain` as separate repo
`chain` is a separate repo from `sdk`. The zero-dependency guarantee is architecturally significant and enforced at the repo boundary. Any tool needing only types/ABIs (e.g. a Rust address generator, a subgraph) can depend on `@cfxdevkit/chain` without pulling in viem or cive.

### Decision 2 — `@cfxdevkit/core` renamed to `@cfxdevkit/sdk`
The name `core` was too generic and gave no signal about the package's purpose. `sdk` communicates "this is the main Conflux SDK". The `devkit` repo is **narrowed** (not absorbed) — only `@cfxdevkit/sdk` and `@cfxdevkit/security` remain in it.

### Decision 3 — `@cfxdevkit/wallet` retired
`@cfxdevkit/wallet` was a thin re-export facade over `@cfxdevkit/core/wallet`. It is retired as a separate npm package. Consumers migrate to `@cfxdevkit/sdk/wallet` sub-path imports. This reduces the public API surface and removes a confusing "is this different from core?" question.

### Decision 4 — `cas` app extraction
`apps/cas` in devkit and the standalone `cfxdevkit/cas` repo are different: the standalone was the initial implementation, `apps/cas` is the WIP integration with the new stack. Both converge → one new `cfxdevkit/cas` repo built on the new packages.

### Decision 5 — Old CLI deprecated, MCP approach adopted
The `conflux-devkit` CLI is deprecated. Future direction: `@cfxdevkit/mcp-devnode` (MCP server) that integrates with AI coding CLIs (e.g. opencode, Claude Desktop). The package name will differ from `conflux-devkit` to avoid confusion with the archived old SDK. Direct API (`devkit-ui`) remains for non-AI users.

### Decision 6 — `conflux-box` archived
`conflux-box` was an early prototype of what became `conflux-devkit`. It is superseded and has no ongoing role. `full-stack-template` remains as the educational entry point; `privy-conflux` remains as the auth template.

### Decision 7 — Game layer deferred to Phase 8
`cfxdevkit/game` (`@cfxdevkit/game-core`, `@cfxdevkit/phaser`, `@cfxdevkit/react-phaser`) is a future phase. `chainbrawler_dev` and `conflux-phaser` continue independently until the shared layer is ready. Game work starts when the core SDK (`@cfxdevkit/sdk`, `@cfxdevkit/chain`) is stable.

### Decision 8 — `devkit-workspace` is a template, not a published tool
Users clone `cfxdevkit/devkit-workspace` to get a pre-configured developer environment. Not published to npm or the VSCode Marketplace. Structure is actively evolving.

### Decision 9 — REST clients via `@hey-api/openapi-ts`
All 4 data packages (`core-scanner`, `espace-scanner`, `geckoterminal`, `defillama`) are replaced by generated clients in a single `cfxdevkit/rest-clients` monorepo. OpenAPI specs are the source of truth; `@hey-api/openapi-ts` generates types, SDK methods, Zod schemas, and TanStack Query hooks. Thin hand-written wrappers add CFX-specific formatting.

---

## Versioning Compatibility Matrix

Published in `cfxdevkit/chain` README and org profile after Phase 7 completion:

```
| chain | sdk  | contracts | rest-clients | compiler | defi | web  | game (future) |
|-------|------|-----------|--------------|----------|------|------|---------------|
| 1.x   | 2.x  | 2.x       | 1.x          | 2.x      | 1.x  | 2.x  | 1.x           |
```
