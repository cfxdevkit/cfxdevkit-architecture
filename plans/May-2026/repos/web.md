# Repository: cfxdevkit/web

Purpose
- React + browser integration packages: wallet connectors, headless UI, DeFi hooks, and theme/design system.

Packages
- `@cfxdevkit/wallet-connect`
- `@cfxdevkit/react`
- `@cfxdevkit/defi-react`
- `@cfxdevkit/theme`

Source locations (to extract)
- `devkit/packages/wallet-connect`
- `devkit/packages/react`
- `devkit/packages/defi-react`
- `devkit/packages/theme`

Tooling & CI
- React-specific CI matrix (node + browser-like tests); ensure `peerDependencies` (`react`, `wagmi`, `viem`) are declared and tested via storybook/examples.

Acceptance criteria
- Packages publish correctly; examples (full-stack template, phaser template) build against new releases.

Migration notes
- Merge Privy adapter into `wallet-connect` and update example apps.

Rollback
- Keep monorepo build available; provide migration guide for replacing imports.

Owner & estimate (solo dev)
- Owner: solo developer
- Effort: 5–8 days
