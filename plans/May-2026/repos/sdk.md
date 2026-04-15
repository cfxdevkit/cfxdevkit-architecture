# Repository: cfxdevkit/sdk

Purpose
- Narrowed core SDK: RPC clients, contract I/O, HD wallet, session keys, and security primitives (encryption + keystore). Merge `@cfxdevkit/wallet` and `satochip` adapters into `@cfxdevkit/sdk` / `@cfxdevkit/security`.

Packages
- `@cfxdevkit/sdk` (main)
- `@cfxdevkit/security` (keystores, AES, hardware adapters)

Source locations (to extract)
- `devkit/packages/core`
- `devkit/packages/wallet`
- `devkit/packages/services` (crypto parts)
- `satochip` standalone repo

Tooling & CI
- `pnpm` workspace with `turbo.json`; CI pipeline: lint → type-check → test → build; release via Changesets.

Acceptance criteria
- All public SDK APIs available with minimal surface changes; sub-path imports preserved (e.g., `@cfxdevkit/sdk/wallet`).
- Security package exposes keystore adapters and hardware wallet interfaces.

Migration notes
- Provide compatibility guide for consumers: how to update imports and pin versions.
- Add deprecation notices for retired packages.

Rollback
- Keep monorepo artifacts available and publish a compatibility shim package if immediate consumer updates are risky.

Owner & estimate (solo dev)
- Owner: solo developer
- Effort: 7–10 days (merge, test, CI updates, publishing)
