# Cloud identity for pipelines (OIDC)

A pipeline needs to act in AWS. The old way is an access key stored as a secret: it never expires, it leaks, and nobody knows who is using it. The modern way is **OpenID Connect (OIDC) federation**: GitHub gives each job a short-lived signed token that says exactly which repository, branch and environment is running, and AWS exchanges it for temporary credentials only if the role's trust policy accepts that identity.

```mermaid
sequenceDiagram
    participant Job as GitHub job
    participant GH as GitHub token service
    participant STS as AWS STS
    participant Role as IAM role in the platform account
    Job->>GH: Ask for an identity token (id-token: write)
    GH-->>Job: Signed token: repo, branch, environment
    Job->>STS: AssumeRoleWithWebIdentity(token, role)
    STS->>Role: Check trust policy conditions
    Role-->>STS: Match: allowed
    STS-->>Job: Credentials valid for about an hour
```

## The trust policy is the security boundary

A placeholder example for the role used to apply prod:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::333333333333:oidc-provider/token.actions.githubusercontent.com" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:YOUR_ORG/infra-live:environment:prod"
      }
    }
  }]
}
```

| Condition | Why |
|---|---|
| `aud` is `sts.amazonaws.com` | the token was issued for AWS |
| `sub` names **one repository and one environment** | a different repo, or a fork, cannot assume the role |
| `environment:prod` | the job passed the protected environment's reviewers |

## Mistakes to avoid

| Mistake | Result |
|---|---|
| `sub` with a wildcard like `repo:YOUR_ORG/*` | any repository in the organization can assume prod |
| Trust on branch only | a branch-protection mistake becomes a prod mistake |
| One role for every environment | dev pipeline can touch prod |
| Admin permissions on the pipeline role | a bad pull request becomes account takeover |
| Plan role with write access | "read-only" plans that can change things |

## Role design

| Role | Used by | Permissions |
|---|---|---|
| `TerraformPlanReadOnly` | pull-request plans | read the state, read resources, no writes |
| `TerraformPipeline` | apply jobs for one environment | what that stack manages, nothing more |
| `ImagePush-<service>` | build job | push to one repository |
| `ImageRead` | promote job | pull from the source registry |
