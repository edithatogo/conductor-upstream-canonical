# Upstream fork and product consolidation boundary

## Proposed ownership

Retain this repository's upstream fork relationship and source history. Prefer
[conductor-next](https://github.com/edithatogo/conductor-next) as the active product
implementation after package, consumer and release ownership are accepted.
This is a proposal under qualification; it does not rename repositories, detach
the fork, change visibility, disable workflows or move consumer pins.

Product CLI/GUI repair is owned by
[conductor-next PR #48](https://github.com/edithatogo/conductor-next/pull/48).
That draft restores the npm-to-Python bridge and fixes VS Code argument routing.
Its normal compiler output and focused tests were regenerated after the execution
environment returned; native/package/hosted qualification remains open. Duplicating
that source patch here would add another implementation owner before the boundary
is resolved.

## Evidence snapshot — 2026-11-29

- This fork: `e16dd372f442b3f843b5d9936aab39164b40effb`.
- Product: `35b87b3a15dea8e79b5db29cb6fd3d02caa23539`.
- Baseline trees: 415 identical common blob paths, 23 differing common paths,
  35 product-only paths and no fork-only paths.
- Both repositories were public and unarchived; neither had a GitHub release.
  Their root Apache-2.0 licence and npm MIT metadata need explicit reconciliation,
  along with package names/entrypoints, VS Code publisher and release credentials.
- `edithatogo/conductor` currently redirects to this fork. Historical rename
  prose does not prove that a consumer now reaches `conductor-next`.
- Existing sync automation contains placeholder PR/merge logging; its existence
  is not evidence of a functioning promotion/rollback pipeline.
- Current-head CI/release failures were observed in both repositories; historical
  completion statements do not qualify the current distribution.

PelicanBench's [integration record](https://github.com/edithatogo/PelicanBench/blob/7479829116a1c22e457ef72fb6de82023d7dec45/docs/ecosystem-integration.md)
describes a pinned canonical skill. RIOPA's
[workspace record](https://github.com/edithatogo/riopa-infrastructure/blob/cbb3c178902488b9b72aa9565e81b0eb99c071b5/config/workspace/repositories.json)
retains an optional canonical compatibility reference. These are identifiable
source consumers, not proof that all installed environments have migrated.

## Options

| Option | Maintenance benefit and boundary |
|---|---|
| Full merge | Would remove one repository boundary but does not resolve upstream provenance, differing paths, package identities or consumer compatibility. Not the first step. |
| Shared dependency / pinned upstream | Preferred: a reviewed upstream reference and one product implementation, with explicit pins and drift evidence. Existing product PR #22 owns its pin/CI prerequisites. |
| Keep separate | Appropriate during consumer/packaging qualification; duplicated active development and release duties should not become the permanent default without a distinct consumer need. |
| Retire only duplicate duties | Conditional endpoint: reduce duplicate implementation/release work after exact-head consumer and rollback proof, while preserving the upstream fork. |

## Full GUI-to-CLI gate

Every owned GUI interaction must have a real documented CLI equivalent, including
setup/configuration, track creation/selection, approvals, status, edits,
export/import, cancellation and recovery. Match literal inputs, outputs/errors,
exit status and state effects. API/MCP methods and skill prompts alone do not
satisfy this requirement. The product's existing Python core should own behaviour;
GUI and npm adapters should delegate to it.

No full parity claim is made: source command-mapping tests do not replace actual
VS Code interaction, packaged installs or running-child cancellation checks.
No GUI-only approval or recovery path should be added during consolidation.

## Migration and rollback

Review the 23 divergent paths and source provenance before any selective move.
Freeze source and artifact hashes, identify actual consumers/maintainers and
licensing obligations, then test a single consumer in an isolated environment.
Keep its previous lockfile, command/configuration and canonical pin for rollback.
A tested product release with one clear owner is a prerequisite for reducing
duplicate release duties; no published package or consumer is changed by this
documentation increment.

Existing security/dependency PRs keep their owners. The first reversible step is
this ownership/acceptance record plus the bounded product draft. Reverting these
documentation changes restores the prior planning record without changing code
or consumers. Retirement and publishing remain separately gated.

The [plan](plan.md) also records a bounded repair to the existing CSL documentation
workflow and validator. That repair restores a gate that could not parse; it
does not move product logic into this fork or change upstream/consumer pins.
