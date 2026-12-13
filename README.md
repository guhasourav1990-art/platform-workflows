# platform-workflows

Reusable GitHub Actions workflows that give every team the **same two delivery paths**: one for infrastructure (Terraform) and one for applications (image to ECR to EKS through GitOps). Teams call the workflows; they do not copy or hand-write pipelines.

> Original and generic. Account ids such as `111111111111`, the organization `YOUR_ORG` and role names are placeholders. See [Verified status](#verified-status).

## Why central workflows

| Without | With |
|---|---|
| Every repo has its own pipeline, each slightly different | One reviewed pipeline, versioned like a library |
| A security fix means editing 200 repos | Fix once, move the `@v1` tag |
| Prod controls depend on each team's memory | Prod gates are inside the workflow and cannot be skipped by the caller |
| New product waits weeks for a pipeline | New product adds a ten-line caller file |

## Path 1: infrastructure (Terraform)

```mermaid
flowchart LR
    PR["Pull request"] --> CHK["fmt · validate · security scan"]
    CHK --> P1["Plan dev"] & P2["Plan stage"] & P3["Plan prod (read-only role)"]
    P1 & P2 & P3 --> REV{"Required review<br/>all three plans visible"}
    REV --> MRG["Merge to main"]
    MRG --> AD["Apply dev<br/>saved plan"] --> AS["Apply stage<br/>saved plan"]
    AS --> WAIT["Prod waits"]
    WAIT --> CR{"Change request<br/>approved?"}
    CR -- "yes: manual run with CR id" --> GATE{"Protected environment<br/>named reviewers"}
    GATE --> AP["Apply the reviewed prod plan"]
    AP -. "plan is stale if state moved" .-> REPLAN["Fails: re-plan and re-review"]
```

**The guarantee:** what a human reviewed is what gets applied. The plan is saved as an artifact; the apply step runs `terraform apply <saved plan>`, which Terraform refuses if the state changed since. Plans expire after a few days.

| Workflow | Does |
|---|---|
| [`terraform-plan.yml`](.github/workflows/terraform-plan.yml) | format, validate, scan, plan, save the plan, show it in the run summary |
| [`terraform-apply.yml`](.github/workflows/terraform-apply.yml) | check out the same commit, download the saved plan, apply it; one apply per environment at a time; prod needs a change request id |

## Path 2: applications (image to ECR to EKS)

```mermaid
flowchart LR
    MERGE["Merge to main<br/>in the app repo"] --> BUILD["Build once"]
    BUILD --> SCAN["Scan for vulnerabilities"]
    SCAN --> SIGN["Sign the digest<br/>(proof it passed)"]
    SIGN --> DEVECR[("Dev registry")]
    DEVECR --> BUMPD["PR sets the digest in<br/>overlays/dev"]
    BUMPD --> HUBD["Dev hub ArgoCD syncs"] --> EKSD["Dev EKS"]
    EKSD --> TEST{"Tested in dev"}
    TEST -- "manual promote" --> V1["Verify signature"] --> C1["Copy by digest"] --> STG[("Stage registry")]
    STG --> D1["Digest identical?"] --> BUMPS["PR sets digest in overlays/stage"] --> EKSS["Stage EKS"]
    EKSS --> TEST2{"Tested in stage"}
    TEST2 -- "manual promote + change request" --> V2["Verify signature"] --> C2["Copy by digest"] --> PRD[("Prod registry")]
    PRD --> BUMPP["PR sets digest in overlays/prod<br/>human merge"] --> HUBP["Prod hub: manual sync"] --> EKSP["Prod EKS"]
```

**Properties**
- **Build once.** The image is never rebuilt. Stage and prod run byte-for-byte what dev ran.
- **A registry per environment is a control.** Prod clusters pull only from the prod registry; an image gets there only by promotion.
- **Digests, not tags.** Tags can be moved; a digest cannot.
- **Unsigned images cannot be promoted.** Signing happens only after the scan passes, so the signature means "built here and scanned".
- **Git is the record.** The bump is a pull request to the GitOps repo, so rollback is a revert.

| Workflow | Does |
|---|---|
| [`image-build-push.yml`](.github/workflows/image-build-push.yml) | build, push to the dev registry with provenance and SBOM, scan, sign |
| [`image-promote.yml`](.github/workflows/image-promote.yml) | verify signature, copy by digest with signatures, prove digest equality, write a promotion record |
| [`gitops-bump.yml`](.github/workflows/gitops-bump.yml) | set the digest in one environment's overlay via a pull request, authenticated as a GitHub App |

## How a team uses them

Copy a file from [`examples/`](examples) into your repo and change the placeholders:

| Repo type | File | When it runs |
|---|---|---|
| Application | [`examples/app-repo/build.yml`](examples/app-repo/build.yml) | merge to main |
| Application | [`examples/app-repo/promote.yml`](examples/app-repo/promote.yml) | a person starts it |
| Infrastructure | [`examples/infra-repo/terraform.yml`](examples/infra-repo/terraform.yml) | PR and merge |
| Infrastructure | [`examples/infra-repo/terraform-prod.yml`](examples/infra-repo/terraform-prod.yml) | a person starts it, with a change request |

## Read next

| Page | Topic |
|---|---|
| [Cloud identity (OIDC)](docs/oidc-trust.md) | how pipelines get short-lived AWS access, and the trust policy that matters |
| [Hardening checklist](docs/hardening.md) | pinning, least privilege, injection, artifacts |

## Verified status

| Claim | Evidence | State |
|---|---|---|
| Workflow files are valid YAML | parsed locally | ✅ |
| Workflows lint clean with `actionlint` | [ci workflow](https://github.com/guhasourav1990-art/platform-workflows/actions/workflows/ci.yml) on every change | ✅ run locally (v1.7.4); in CI from this PR |
| Third-party actions pinned to real commit SHAs | resolved from the upstream tags | ✅ |
| Workflows have run on GitHub against a real AWS account | none | 🎯 not done, not claimed |
| Saved-plan apply, digest copy and signature verification work end to end | none | 🎯 designed, untested |

## Known gaps (on purpose, visible)

- **Never executed.** Expect small fixes on the first real run (registry auth, artifact paths, signer identity).
- **Signer identity** in `image-promote.yml` must match your actual reusable-workflow path and tag.
- **Prod reviewers** are a GitHub environment setting, not code; configure them in the repository settings.
- **Automatic rollback** on SLO burn is not included.

## License

MIT
