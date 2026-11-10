# Hardening checklist for pipelines

Pipelines are privileged code that anyone with write access can change. Treat them like production.

| # | Rule | Why |
|---|---|---|
| 1 | **Pin third-party actions to a commit SHA**, keep the version in a comment | A moved tag can ship malicious code to every pipeline that uses it |
| 2 | **`permissions: {}` at workflow level**, grant per job | A compromised step gets nothing by default |
| 3 | **Never put `${{ inputs.x }}` or event text straight into a `run:` line.** Pass it as `env:` first | Prevents script injection through input and branch names |
| 4 | **Avoid `pull_request_target`** with checked-out pull-request code | It runs untrusted code with trusted secrets |
| 5 | **OIDC, no stored cloud keys** | Short-lived, scoped, auditable ([oidc-trust](oidc-trust.md)) |
| 6 | **One role per environment and purpose** | Limits blast radius |
| 7 | **Protected environments with named reviewers** for prod | A person, not a bot, decides |
| 8 | **`persist-credentials: false`** on checkout unless a later step must push | Token does not linger in the workspace |
| 9 | **Short artifact retention** for saved plans | Plans may hold sensitive values; old plans must not be applied |
| 10 | **`concurrency` per environment, no cancel** on apply | Two applies at once corrupt state |
| 11 | **Tag releases of this repo** (`v1`, `v1.2.0`) and let callers pin | Consumers choose when to upgrade |
| 12 | **Review workflow changes like production changes** with CODEOWNERS on `.github/workflows/` | The pipeline is the control plane |

## Linting

Run `actionlint` locally or in CI (`brew install actionlint`, then `actionlint`). It catches expression mistakes, missing permissions and shell issues.

## Rollout of a new workflow version

1. Change on a branch; call it from a sandbox repository with `@branch`.
2. Merge and tag `v1.x.0`.
3. Move the major tag `v1` only after the sandbox passes.
4. Announce breaking changes as `v2` and let teams migrate.
