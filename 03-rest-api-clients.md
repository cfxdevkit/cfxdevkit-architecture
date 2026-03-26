# CFXDevKit — REST API Clients Layer

## `cfxdevkit/rest-clients`

> **Scope:** A single monorepo containing all REST-based data fetching clients for the Conflux ecosystem — blockchain explorers, market data, DEX analytics, and any other HTTP API. All clients are **generated** from OpenAPI specs using `@hey-api/openapi-ts`, with a thin Conflux-specific wrapper layer on top.

> **Replaces:** `core-scanner` (standalone), `espace-scanner` (standalone), `geckoterminal` (standalone), `defillama` (standalone).

---

## Why `@hey-api/openapi-ts`?

The current standalone packages (`core-scanner`, `espace-scanner`, etc.) are **hand-written** HTTP wrappers. This means:

- Every API change requires manual updates to TypeScript types and request methods
- Formatting utilities drift between packages (same date/number logic copy-pasted 4 times)
- No guarantee of type-safety between spec and implementation
- High maintenance burden for each new API

`@hey-api/openapi-ts` solves this by **generating** the client from the OpenAPI spec:

| Feature | Manual (current) | Generated (@hey-api) |
|---|---|---|
| Type safety | Manual, can drift | Guaranteed — types from spec |
| API updates | Edit code by hand | Update spec → re-run codegen |
| Request/response types | Written manually | Auto-generated |
| Error models | Inconsistent | From spec `responses` |
| TanStack Query hooks | Not available | Via `@hey-api/tanstack-query-react` plugin |
| Zod schemas | Not available | Via `@hey-api/zod` plugin |
| Test mocks | Not available | Generated mock data |

---

## Repository Structure

```
cfxdevkit/rest-clients/
├── specs/                         OpenAPI specifications (source of truth)
│   ├── confluxscan-core.yaml      ConfluxScan Core Space API spec
│   ├── confluxscan-espace.yaml    ConfluxScan eSpace API spec
│   ├── geckoterminal.yaml         GeckoTerminal DEX API spec
│   ├── defillama.yaml             DeFi Llama API spec
│   ├── swappi.yaml                Swappi DEX REST API spec (if available)
│   └── _fetch-specs.ts            Script to pull latest specs from providers
│
├── packages/
│   ├── shared/                    @cfxdevkit/rest-shared
│   │   └── src/
│   │       ├── base-client.ts     Shared fetch client (auth, retry, timeout)
│   │       ├── formatters.ts      CFX amount · epoch · timestamp formatters
│   │       ├── pagination.ts      Cursor/page pagination helpers
│   │       ├── errors.ts          Typed API error classes
│   │       └── types.ts           Common cross-API types
│   │
│   ├── confluxscan-core/          @cfxdevkit/confluxscan-core
│   │   ├── openapi-ts.config.ts   hey-api codegen config for this package
│   │   └── src/
│   │       ├── generated/         ← OUTPUT of codegen (committed)
│   │       │   ├── types.gen.ts
│   │       │   ├── services.gen.ts
│   │       │   └── sdk.gen.ts
│   │       ├── client.ts          Thin wrapper: auth, base URL, CFX formatters
│   │       ├── formatters.ts      Domain-specific formatting (addresses, epochs)
│   │       └── index.ts           Public API re-exports
│   │
│   ├── confluxscan-espace/        @cfxdevkit/confluxscan-espace
│   │   └── src/                   (same structure as confluxscan-core)
│   │
│   ├── geckoterminal/             @cfxdevkit/geckoterminal
│   │   └── src/                   (same structure)
│   │
│   ├── defillama/                 @cfxdevkit/defillama
│   │   └── src/                   (same structure)
│   │
│   └── (future packages)
│       ├── swappi/                @cfxdevkit/swappi-rest  (if Swappi has REST API)
│       ├── chainlink/             @cfxdevkit/chainlink     (price feeds)
│       └── ...
│
├── scripts/
│   ├── fetch-specs.ts             Pull latest OpenAPI specs from providers
│   ├── validate-specs.ts          Validate all specs are valid OpenAPI 3.x
│   └── diff-specs.ts              Compare stored vs live spec (detect breaking changes)
│
├── openapi-ts.config.ts           Root codegen config (runs all packages)
├── package.json                   Workspace root
├── pnpm-workspace.yaml
├── turbo.json
├── biome.json
└── tsconfig.base.json
```

---

## Codegen Pipeline

```mermaid
graph TD
    subgraph specs["specs/ — OpenAPI source of truth"]
        s1["confluxscan-core.yaml"]
        s2["confluxscan-espace.yaml"]
        s3["geckoterminal.yaml"]
        s4["defillama.yaml"]
    end

    subgraph codegen["pnpm codegen — @hey-api/openapi-ts"]
        cfg["openapi-ts.config.ts\n(per package or root config)"]
        types_plugin["@hey-api/typescript plugin\n→ types.gen.ts\n(request/response types)"]
        sdk_plugin["@hey-api/sdk plugin\n→ sdk.gen.ts\n(typed method stubs)"]
        zod_plugin["@hey-api/zod plugin\n→ schemas.gen.ts\n(runtime validation)"]
        tanstack_plugin["@hey-api/tanstack-query-react plugin\n→ hooks.gen.ts\n(useQuery / useMutation)"]
    end

    subgraph wrapper["Thin wrapper (hand-written)"]
        client["client.ts\n(auth headers · base URL · timeout)"]
        formatters["formatters.ts\n(CFX-specific formatting)"]
        index["index.ts\n(public surface — re-exports)"]
    end

    specs -->|"pnpm codegen"| codegen
    codegen --> types_plugin
    codegen --> sdk_plugin
    codegen --> zod_plugin
    codegen --> tanstack_plugin

    types_plugin -->|"generated/"| gen_types["src/generated/types.gen.ts"]
    sdk_plugin -->|"generated/"| gen_sdk["src/generated/sdk.gen.ts"]
    zod_plugin -->|"generated/"| gen_zod["src/generated/schemas.gen.ts"]
    tanstack_plugin -->|"generated/"| gen_hooks["src/generated/hooks.gen.ts"]

    gen_types --> index
    gen_sdk --> client
    client --> index
    formatters --> index
```

### Root `openapi-ts.config.ts`

```typescript
import { defineConfig } from '@hey-api/openapi-ts';

export default defineConfig([
  {
    input: './specs/confluxscan-core.yaml',
    output: './packages/confluxscan-core/src/generated',
    plugins: [
      '@hey-api/typescript',
      { name: '@hey-api/sdk', asClass: true },
      '@hey-api/zod',
      { name: '@hey-api/tanstack-query-react', infiniteScroll: true },
    ],
  },
  {
    input: './specs/confluxscan-espace.yaml',
    output: './packages/confluxscan-espace/src/generated',
    plugins: [
      '@hey-api/typescript',
      { name: '@hey-api/sdk', asClass: true },
      '@hey-api/zod',
      { name: '@hey-api/tanstack-query-react', infiniteScroll: true },
    ],
  },
  {
    input: './specs/geckoterminal.yaml',
    output: './packages/geckoterminal/src/generated',
    plugins: [
      '@hey-api/typescript',
      { name: '@hey-api/sdk', asClass: true },
      '@hey-api/zod',
      '@hey-api/tanstack-query-react',
    ],
  },
  {
    input: './specs/defillama.yaml',
    output: './packages/defillama/src/generated',
    plugins: [
      '@hey-api/typescript',
      { name: '@hey-api/sdk', asClass: true },
      '@hey-api/zod',
      '@hey-api/tanstack-query-react',
    ],
  },
]);
```

---

## Package: `@cfxdevkit/confluxscan-core`

> Typed client for the **Conflux Core Space** ConfluxScan API. Covers accounts, contracts, NFTs, tokens, epochs, and network statistics.

### Thin wrapper example

```typescript
// packages/confluxscan-core/src/client.ts
import { createClient } from '@hey-api/client-fetch';
import { ConfluxscanCoreService } from './generated/sdk.gen';
import type { NetworkType } from '@cfxdevkit/rest-shared';

const BASE_URLS: Record<NetworkType, string> = {
  mainnet: 'https://api.confluxscan.net',
  testnet: 'https://api-testnet.confluxscan.net',
};

export function createCoreScanner(options: {
  network: NetworkType;
  apiKey?: string;
}) {
  const client = createClient({
    baseUrl: BASE_URLS[options.network],
    headers: options.apiKey ? { authorization: options.apiKey } : {},
  });

  return new ConfluxscanCoreService({ client });
}
```

### Generated types (example)

```typescript
// AUTO-GENERATED — do not edit (packages/confluxscan-core/src/generated/types.gen.ts)

export type AccountTransaction = {
  hash: string;
  from: string;
  to: string | null;
  value: string;           // in Drip (raw)
  gasPrice: string;
  gasUsed: string;
  status: 0 | 1;
  epochNumber: number;
  timestamp: number;
  contractCreated: string | null;
};

export type GetAccountTransactionsData = {
  query: {
    account: string;
    limit?: number;
    skip?: number;
    minEpoch?: number;
    maxEpoch?: number;
  };
};

export type GetAccountTransactionsResponse = {
  code: number;
  message: string;
  data: {
    total: number;
    list: AccountTransaction[];
  };
};
```

### Public API (index.ts)

```typescript
// packages/confluxscan-core/src/index.ts
export { createCoreScanner } from './client';
export { formatCfxAmount, formatEpoch, formatTimestamp } from './formatters';
// Re-export all generated types for consumers
export type * from './generated/types.gen';
// Re-export generated Zod schemas for runtime validation
export * from './generated/schemas.gen';
// Re-export TanStack Query hooks for React apps
export * from './generated/hooks.gen';
```

### Usage — Node.js

```typescript
import { createCoreScanner, formatCfxAmount } from '@cfxdevkit/confluxscan-core';

const scanner = createCoreScanner({ network: 'mainnet' });

// Fully typed — IDE autocomplete on all params and response
const result = await scanner.getAccountTransactions({
  query: { account: 'cfx:...', limit: 20 },
});

for (const tx of result.data.list) {
  console.log(`${tx.hash}: ${formatCfxAmount(tx.value)} CFX`);
}
```

### Usage — React with TanStack Query

```tsx
import { useGetAccountTransactionsQuery } from '@cfxdevkit/confluxscan-core';

function TxHistory({ address }: { address: string }) {
  const { data, isLoading, fetchNextPage } = useGetAccountTransactionsQuery({
    query: { account: address, limit: 20 },
  });

  // infinite scroll built-in via @hey-api/tanstack-query-react
  return <TxList rows={data?.pages.flatMap(p => p.data.list)} />;
}
```

---

## Package: `@cfxdevkit/confluxscan-espace`

> Same structure as `confluxscan-core` but for the **Conflux eSpace** (EVM-compatible) Scanner API. Different OpenAPI spec, different base URLs, same codegen pipeline.

Additional modules (eSpace-specific):
- `Block` — EVM block data
- `Token` — ERC-20/ERC-721/ERC-1155 transfers and balances
- `Transaction` — EVM transaction traces and receipts

---

## Package: `@cfxdevkit/geckoterminal`

> Typed client for the **GeckoTerminal** DEX analytics API. Covers pools, tokens, OHLCV, trending, and new listings across all supported chains.

### Conflux-specific helpers (wrapper layer)

```typescript
// packages/geckoterminal/src/client.ts
import { createGeckoTerminalService } from './generated/sdk.gen';

// Conflux eSpace network identifier on GeckoTerminal
export const CONFLUX_ESPACE_NETWORK = 'cfx';

export function createGeckoTerminal() {
  return createGeckoTerminalService({
    baseUrl: 'https://api.geckoterminal.com/api/v2',
    headers: { Accept: 'application/json;version=20230302' },
  });
}

// Convenience: pre-filter to Conflux eSpace
export function createConfluxGeckoTerminal() {
  const client = createGeckoTerminal();
  return {
    getPools: (params?: Omit<GetNetworkPoolsData['query'], 'network'>) =>
      client.getNetworkPools({ query: { network: CONFLUX_ESPACE_NETWORK, ...params } }),
    getTrendingPools: () =>
      client.getNetworkTrendingPools({ query: { network: CONFLUX_ESPACE_NETWORK } }),
    getToken: (address: string) =>
      client.getNetworkToken({ path: { network: CONFLUX_ESPACE_NETWORK, address } }),
    getTokenOHLCV: (address: string, timeframe: 'day' | 'hour' | 'minute') =>
      client.getNetworkTokenOHLCV({ path: { network: CONFLUX_ESPACE_NETWORK, address, timeframe } }),
  };
}
```

---

## Package: `@cfxdevkit/defillama`

> Typed client for the **DeFi Llama** TVL and protocol analytics API.

### Conflux-specific helpers (wrapper layer)

```typescript
// packages/defillama/src/client.ts
import { createDefiLlamaService } from './generated/sdk.gen';

export const CONFLUX_CHAIN_ID = 'Conflux';

export function createDefiLlama() {
  return createDefiLlamaService({ baseUrl: 'https://api.llama.fi' });
}

export function createConfluxDefiLlama() {
  const client = createDefiLlama();
  return {
    getChainTVL: () => client.getChainTVL({ path: { chain: CONFLUX_CHAIN_ID } }),
    getChainProtocols: async () => {
      const all = await client.getProtocols();
      return all.filter(p => p.chains?.includes(CONFLUX_CHAIN_ID));
    },
    getProtocolTVL: (protocol: string) => client.getProtocol({ path: { protocol } }),
  };
}
```

---

## Spec Management & CI

```mermaid
graph TD
    subgraph spec_management["Spec Management"]
        providers["External API providers\n(ConfluxScan · GeckoTerminal\nDefiLlama · Swappi)"]
        fetch_script["scripts/fetch-specs.ts\n(downloads latest specs)"]
        stored_specs["specs/*.yaml\n(committed to git)"]
        diff_check["scripts/diff-specs.ts\n(detect breaking changes)"]
    end

    subgraph ci_pipeline["CI Pipeline (.github/workflows)"]
        spec_sync["spec-sync.yml\n(weekly cron)\n→ fetch + diff + PR if changed"]
        codegen_ci["codegen.yml\n(on spec change PR merge)\n→ pnpm codegen + commit generated/"]
        publish_ci["release.yml\n(on version bump)\n→ publish to npm"]
        type_check["ci.yml\n(on every PR)\n→ type-check + tests"]
    end

    providers -->|"weekly"| fetch_script
    fetch_script --> diff_check
    diff_check -->|"breaking changes"| alert["⚠️ Breaking change alert\n(label PR, notify team)"]
    diff_check -->|"additive changes"| spec_sync
    spec_sync -->|"opens PR"| stored_specs
    stored_specs -->|"PR merged"| codegen_ci
    codegen_ci -->|"generates + commits"| gen_files["packages/*/src/generated/*.gen.ts"]
    gen_files --> publish_ci
    stored_specs --> type_check

    style alert fill:#ffcccc,stroke:#cc0000,color:#1a1a1a
```

### Weekly spec sync workflow

```yaml
# .github/workflows/spec-sync.yml
name: Sync OpenAPI Specs

on:
  schedule:
    - cron: '0 6 * * 1'   # every Monday at 06:00 UTC
  workflow_dispatch:

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - run: pnpm install
      - run: pnpm fetch-specs          # downloads latest specs
      - run: pnpm validate-specs       # ensures valid OpenAPI 3.x
      - run: pnpm diff-specs           # detect breaking changes
      - uses: peter-evans/create-pull-request@v6
        with:
          title: 'chore: sync OpenAPI specs'
          labels: |
            spec-update
            automated
```

---

## Shared Package: `@cfxdevkit/rest-shared`

> Internal package (not published separately, re-exported via each client) providing shared infrastructure.

```typescript
// packages/shared/src/base-client.ts
import { createClient, type CreateClientConfig } from '@hey-api/client-fetch';

export function createBaseClient(config: CreateClientConfig & {
  apiKey?: string;
  timeout?: number;
  retries?: number;
}) {
  return createClient({
    ...config,
    headers: {
      ...config.headers,
      ...(config.apiKey && { authorization: `Bearer ${config.apiKey}` }),
    },
    // interceptors
  });
}

// packages/shared/src/formatters.ts
export const formatCfxAmount = (drip: string | bigint): string => { ... };
export const formatEpochNumber = (epoch: number): string => { ... };
export const formatTimestamp = (ts: number): string => { ... };
export const formatTokenBalance = (raw: string, decimals: number): string => { ... };

// packages/shared/src/pagination.ts
export interface PaginationParams { limit?: number; skip?: number; }
export interface PaginatedResult<T> { total: number; list: T[]; hasMore: boolean; }
export function paginationHelper<T>(result: { total: number; list: T[] }, params: PaginationParams): PaginatedResult<T> { ... }

// packages/shared/src/errors.ts
export class ApiError extends Error {
  constructor(
    public readonly status: number,
    public readonly code: number,
    message: string,
    public readonly url: string,
  ) { super(message); }
}
export class RateLimitError extends ApiError { ... }
export class NotFoundError extends ApiError { ... }
```

---

## Published Packages Summary

| Package | Covers | Generated from |
|---|---|---|
| `@cfxdevkit/confluxscan-core` | Conflux Core Space block explorer API | `specs/confluxscan-core.yaml` |
| `@cfxdevkit/confluxscan-espace` | Conflux eSpace block explorer API | `specs/confluxscan-espace.yaml` |
| `@cfxdevkit/geckoterminal` | GeckoTerminal DEX analytics | `specs/geckoterminal.yaml` |
| `@cfxdevkit/defillama` | DeFi Llama TVL + protocol data | `specs/defillama.yaml` |
| `@cfxdevkit/swappi-rest` _(future)_ | Swappi DEX REST API | `specs/swappi.yaml` |
| `@cfxdevkit/chainlink` _(future)_ | Chainlink price feed API | `specs/chainlink.yaml` |

All packages include:
- ✅ Fully typed request/response models (from spec)
- ✅ Generated SDK class with typed methods
- ✅ Zod runtime validation schemas
- ✅ TanStack Query React hooks (for browser apps)
- ✅ Conflux-specific thin wrapper (formatting, auth, network presets)

---

## Migration from Current Standalone Repos

| Old package | Old approach | New approach |
|---|---|---|
| `@cfxdevkit/confluxscan-core` v0.5.x | Hand-written HTTP methods, manual types | Generated from `confluxscan-core.yaml` via hey-api |
| `@cfxdevkit/confluxscan-espace` v0.4.x | Hand-written HTTP methods, manual types | Generated from `confluxscan-espace.yaml` via hey-api |
| `@cfxdevkit/geckoterminal` v0.2.x | Hand-written HTTP methods | Generated from `geckoterminal.yaml` via hey-api |
| `@cfxdevkit/defillama` | Hand-written HTTP methods | Generated from `defillama.yaml` via hey-api |

### Breaking changes in v1.0

The package names stay the same to ease migration, but the import structure changes:

```typescript
// OLD (hand-written)
import { ConfluxScanCore } from '@cfxdevkit/confluxscan-core';
const scanner = new ConfluxScanCore({ target: 'mainnet' });
const txs = await scanner.account.getTransactions({ account: 'cfx:...' });

// NEW (generated + thin wrapper)
import { createCoreScanner } from '@cfxdevkit/confluxscan-core';
const scanner = createCoreScanner({ network: 'mainnet' });
const txs = await scanner.getAccountTransactions({ query: { account: 'cfx:...' } });

// NEW with TanStack Query (bonus — no manual useEffect needed)
import { useGetAccountTransactionsQuery } from '@cfxdevkit/confluxscan-core';
const { data } = useGetAccountTransactionsQuery({ query: { account: 'cfx:...' } });
```

---

## Future API Additions

Adding a new API to the monorepo is now a 4-step process:

```
1. Obtain or write the OpenAPI spec → specs/<api-name>.yaml
2. Add entry to openapi-ts.config.ts
3. Run pnpm codegen
4. Write thin wrapper (client.ts + formatters.ts + index.ts)
```

Candidate future APIs:

| API | Description |
|---|---|
| Swappi REST | Swappi DEX REST endpoints (quotes, routes, farm APRs) |
| Chainlink Feeds | Price oracle REST API |
| Conflux Bridge | Cross-chain bridge status and history |
| ConfluxHub | Governance proposals, PoS validator data |
| Covalent | Multi-chain portfolio data (includes Conflux) |
| 1inch | DEX aggregator API (if Conflux is added) |
