# Product-boundary qualification plan

Status: in qualification; no repository or consumer migration is complete.

- [~] Record the current fork/product evidence, distinct consumers and consolidation options.
- [~] Place product implementation ownership in conductor-next and preserve the upstream fork.
- [ ] Independently review this exact documentation head and run the repository documentation validator.
- [ ] Review all 23 divergent baseline paths, provenance and package/licence/publisher identities.
- [ ] Qualify product CLI/GUI behaviour, generated output, native host interaction,
  running-child cancellation and supported-platform installed packages.
- [ ] Reconcile exact-head hosted CI/release ownership without taking over existing PRs.
- [ ] Inventory actual consumer pins and execute one reversible isolated trial.
- [ ] Agree any later reduction of duplicate release/maintenance duties separately.

## Evidence and limitations

AGENTS, Conductor workflow/index and open PR ownership were inspected at the
recorded default head. This change adds documentation only. The local executor
became unavailable before final persistence, so repository documentation hooks
and final-tree runtime checks were not executed. Ordinary GitHub source APIs
preserve the unchanged base tree; no workflow, package, source implementation,
upstream relationship or consumer pin is changed.

After restoration, this exact documentation source at `e8fa78a` was fetched into
a separate worktree. The repository documentation validator passed across 205
Markdown files with 1,339 warnings; new-track local links and the committed diff's
whitespace check passed. No runtime behaviour was changed or qualified in this
fork by those checks.

The product's six Node tests, 19 Python CLI tests and temporary-repository launcher
smoke passed again after restoration, and its tracked compiler output was
regenerated normally. Those results belong to product PR #48, now at source
`8a217630cdc1ba72504d2ca319efbab17d89af81`; they are not native GUI/package
acceptance or evidence that this fork's documentation phase is complete.
