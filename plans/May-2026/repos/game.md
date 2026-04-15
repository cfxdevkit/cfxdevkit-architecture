# Repository: cfxdevkit/game (future)

Purpose
- Shared game integration layer: `game-core` (framework-agnostic), `phaser` plugin, and `react-phaser` bridge. Deferred to Phase 8 (Sep+), included here for completeness.

Packages
- `@cfxdevkit/game-core`
- `@cfxdevkit/phaser`
- `@cfxdevkit/react-phaser`

Source locations (to extract)
- `chainbrawler/packages/core`
- `chainbrawler/packages/react`
- `conflux-phaser` (wiring)

Tooling & CI
- Game-specific examples and CI for Phaser plugin (headless test harness where possible). Example apps for manual QA.

Acceptance criteria
- Example games can consume the game layer and replace local hooks with shared packages.

Owner & estimate (solo dev)
- Owner: solo developer
- Effort: deferred — plan for Sep 2026 (21–30 days depending on scope)
