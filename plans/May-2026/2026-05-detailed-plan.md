# May 2026 — Action Plan (concise)

Goal
- Split the oversized `devkit` monorepo into focused repositories during May, ship a pilot split with CI/publish, and provide migration guides so consumers can adopt changes incrementally. Solo-developer plan.

Quick inventory (from docs)
- Source repos to split or absorb: `devkit` (primary), `core-scanner`, `espace-scanner`, `geckoterminal`, `defillama`, `satochip`, `conflux-devkit` (archive), `conflux-phaser`, `chainbrawler`, `devkit-workspace`, `full-stack-template`, `cas`, `privy-conflux`.
- Target repositories (specs exist under `plans/May-2026/repos/`): `cfxdevkit/chain`, `/sdk`, `/contracts-factory`, `/compiler`, `/rest-clients`, `/defi`, `/web`, `/devnode`, `/devkit-workspace`, `/cas`, `/chainbrawler`, `/conflux-phaser`, `/full-stack-template`, `/privy-conflux`, and future `/game`.

May timeline — week-by-week actions

Week 1 (Apr 15–Apr 30): Inventory & plan
- Verify inventory (scan `devkit` and any local clones). Produce a machine-readable list (CSV/JSON) of packages and manifests. Output: `plans/May-2026/inventory.md` (done) + `plans/May-2026/packages.csv` (if code access).
- Produce a dependency graph (Mermaid/DOT) showing internal imports.

Week 2 (May 1–7): Topology & templates
- Decide final repo boundaries and versioning policy (independent via Changesets recommended).
- Create repo templates: `package.json` baseline, `tsconfig`, `tsup`, `vitest`, `biome`, `ci.yml` workflow, `release.yml` changesets workflow, `README.md`, `CODEOWNERS`.
- Implement a simple extraction script that can perform `git subtree split` or `git filter-repo` for a package.

Week 3 (May 8–14): Pilot split
- Choose pilot package: pick a small, well-tested package (recommend: `@cfxdevkit/chain` or a single `packages/*` with few consumers).
- Extract into new repo using scripted method; preserve history (subtree/filter-repo); add template files and CI.
- Publish pilot to registry (GitHub Packages or npm scoped private) and validate a consumer can install it.

Week 4 (May 15): Migrate priority packages
- Migrate 1–3 higher-priority packages (SDK, contracts-factory, rest-clients) using the pilot process.
- Publish packages, update consumer repos with migration PRs (automated where possible), and finalize migration guides.

Minimal deliverables by May 15
- Machine-readable inventory, dependency graph, and repo boundary decisions.
- Repo templates and extraction scripts.
- At least one pilot repo with CI and a published package consumers can use.
- Migration guide(s) and rollback instructions.

Risks & mitigations (short)
- Broken consumers: pilot + automated consumer PRs + CI contract tests.
- History loss: use `git filter-repo` or `git subtree` and keep archive refs.
- Release overhead: reuse CI templates and Changesets automation.

Acceptance Criteria (for the month)
- Inventory + dependency graph completed.
- Templates + extraction scripts available in `plans/May-2026/repos/`.
- Pilot repo builds in CI, publishes, and at least one consumer test passes.

Immediate next steps (today)
1. Confirm whether I should attempt to scan local repositories or only work from docs.
2. If code access allowed: I will run the scan and generate `packages.csv` and a dependency graph.
3. If no code access: approve the repo boundaries and I will generate templates and extraction scripts for manual use.

Links
- Repo specs: see `plans/May-2026/repos/` for per-repo notes and minimal estimates.

Owner & estimates
- Solo developer; estimated effort: Week1: 3–4 days, Week2: 5–7 days, Week3: 7–12 days, Week4: 6–10 days.

Contact & communication
- Weekly status update (Monday). Keep backups and tags for any subtree/filter-repo operations.

