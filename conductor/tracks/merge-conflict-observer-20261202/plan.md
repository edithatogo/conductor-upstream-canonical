---
title: Source-only merge-conflict observer adoption
date: 2026-12-02
status: pending-native-acceptance
---

# Source-only merge-conflict observer adoption

## Scope and source

This task applies to edithatogo/conductor-upstream-canonical, default branch main, starting from:

- Commit: `e16dd372f442b3f843b5d9936aab39164b40effb`
- Tree: `b50280e434f3bb31444f0e7a7ced06fab811138f`

This standalone maintenance plan records one source-only GitHub observer task in this fork. It changes no
Conductor core, adapter, command, prompt, generated manifest, runtime, marketplace version or product workflow
state. Existing open PRs own the shared track registry and product-boundary work; this plan does not mark
those tracks complete or duplicate their status. No upstream submission, Google CLA acceptance, model/agent
invocation or installation is asserted.

## Acceptance contract

The caller selects edithatogo/repository-standards at the same exact revision in its reusable workflow
reference and standards_revision input:

`815472862ddc38564816363f1d7d98a9a83306dd`

The reviewed shared workflow has Git blob 8f05c4e0f48445c1c45da0027a9f3541a2dd49f2. It runs at most two
bounded public proposals in 12 minutes, checks out only the fixed central source without persisted
credentials, and grants contents: read and pull-requests: read. The caller has one reusable job, no local
steps/checkout and no inherited secrets. It grants no repository write, PR publication, merge, model execution
or consumer acceptance authority.

PR changes, default-branch pushes, eligible workflow wake-ups, daily checks and manual invocation request
reconciliation. The three reconciliation workflow names are excluded from self-triggering. Serial concurrency
may coalesce pending events; it does not promise one run per event.

## Ownership and validation

Complete current open-PR file inventories were inspected. None owns either prepared path. Their source heads
are:

- PR #38: `fc53a71705063192ef65fa824db14046b8004cd8`
- PR #37: `134ef6a25ec03a456ffaa3c6c3ff92e58e490d3f`
- PR #35: `76bb12cd378c422734c808db674318366f1fdf89`
- PR #34: `b963ff60742eed2ff1137e288c7fc5f1edf69c8e`
- PR #33: `fe88087fa542c354351008884543153c46d5cf9d`
- PR #32: `a36032867a590b5eac12edad8c4abd4c1dc015fe`
- PR #31: `bafbba5966b31729a1b444f5a0f3edd9c936bf50`
- PR #30: `f23b275d476c33967a439321725a276b1a5f0c16`
- PR #29: `914ed09f93b170ce925db7fda5696338bd77996e`
- PR #26: `098d48ebe299fe7119f52fc930c113f8241a98d7`
- PR #23: `eee3c69d3dc1c3cde2723d6a221b58e81f6e1ce5`
- PR #22: `573a89ea3954a56fc0a91263aad1b5cd4b5ffdaf`
- PR #21: `320100fcfcfa9b5ff820df3b65750461d2e52206`
- PR #20: `07e6f49d3c4cc7f3d27242e98d1735c97d4bec6f`
- PR #19: `c18b1018164f45d2bbe4277f53b4a373f41758e9`
- PR #18: `7ecc83c9d6959168bd5cc7f064b260627b905716`
- PR #12: `6351251e0f252cb9d5fb54a22bab1362bff6d6a3`
- PR #11: `71c77250abb3c02b2f2014a87582f8b2acc78fd5`
- PR #9: `b234ec0656c6620916b4f1aa872b64bec4b30820`
- PR #8: `633c63d09eac344349214f8dc44712691550f439`
- PR #6: `fbd7e71461bdfb4e8dbf6da563d7efdebe810f1c`
- PR #5: `b80527c49942a9bd5ee60cafd1f2b3f0ab73415f`
- PR #4: `42254f67aab738a61c47051ae00ca204e629a601`

Preparation reconstructed the exact changed Git ancestor trees from complete nonrecursive tree metadata,
retaining unchanged object identities. The source view is explicitly partial. Actual
canonical-caller/shared-source validation, actionlint 1.7.12 and offline/pedantic Zizmor 1.31.1 passed. The
same immutable P8 source retains the previously exercised 16 negative controls covering pins, permissions,
execution, secrets, checkout, deadlines and event boundaries. Prepared files passed the unchanged pinned
Gitleaks 8.30.1 staged scanner; repository ignore files and inline allowances cannot waive that check. This is
not full-history privacy or native application-suite qualification.

The exact native python scripts/validate_docs.py command was run on the complete pinned checkout before and
after this change. Baseline warnings remain recorded separately; the new plan contributes no warnings. The
pre-commit executable/hooks and application dependency environments are not installed here, so mandatory local
pre-commit and the core/adapter coverage, ruff/mypy, VS Code, smoke/build/package checks remain unverified.
This source proposal stays draft pending those applicable native gates; no task/phase completion or fabricated
Git notes are claimed.

## Plan and remaining gates

- [~] Prepare the caller and exact source evidence for native acceptance.
- [ ] Refresh default heads and complete open-PR ownership before publication.
- [ ] Pass applicable native checks and integrate through the normal repository process.
- [ ] Verify a receiving-default-branch observer run before claiming deployment.

Rollback removes the caller. No product release, upstream transfer, local-computer installation, data
publication or additional authority is implied.

## Reviewed source context

- `README.md`
- `CONTRIBUTING.md`
- `CLAUDE.md`
- `GEMINI.md`
- `package.json`
- `conductor/tracks.md`
- `.github/workflows/ci.yml`
- `.github/workflows/docs-lint.yml`
- `conductor/index.md`
- `conductor/workflow.md`
- `conductor/product-guidelines.md`
- `.pre-commit-config.yaml`
- `.markdownlint.json`
- `conductor/product.md`
- `conductor/tech-stack.md`
- `AGENTS.md`
