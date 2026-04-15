# Repository: cfxdevkit/chainbrawler

Purpose
- Consumer application (on-chain RPG). Remains a separate repo but refactors to consume `@cfxdevkit/game-core`, `@cfxdevkit/react-phaser` (future) and `@cfxdevkit/web`.

Migration notes
- Extract reusable code into `cfxdevkit/game` when Phase 8 begins; in the short term adapt imports to `@cfxdevkit/sdk` and `@cfxdevkit/contracts` as they publish.

Acceptance criteria
- Game builds and runs using the shared SDK and contract bindings with minimal local changes.

Owner & estimate (solo dev)
- Owner: solo developer
- Effort: 2–5 days (refactor + test)
