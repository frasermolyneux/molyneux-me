# Development Workflows

Target: Engineers working on molyneux-me (Azure Static Web App built with Jekyll). Covers branch strategy, CI/CD triggers, and typical development flows.

## Branch Strategy & Triggers

### Feature branches

On pushes to `feature/**`, `bugfix/**` and `hotfix/**`, **build-and-test.yml** runs `branch-build` for `src/**` changes and plans Dev for `terraform/**` changes. A branch build does not replace PR validation, and no push or dispatch workflow reports a check named `build-and-test`.

### PR Verify event matrix

**pr-verify.yml** (PR Verify) accepts source validation only on its own `opened`, `synchronize`, `reopened` and `ready_for_review` events. Its required `build-and-test` builds Jekyll and uploads `static-site`. Each source run is named `PR Verify #<PR> <action> <merge SHA>`.

**pr-controls.yml** (PR Controls) runs only on `labeled`. It never reports `build-and-test`; when a control is eligible it calls PR Verify as a reusable workflow, so those checks are prefixed with the control name. PR Verify checks the caller's workflow path and the label just added before accepting a control.

| Non-draft PR event | Workflow | Build or verification | Development | Production |
| --- | --- | --- | --- | --- |
| Source, no controls | PR Verify | `build-and-test` | Plan | None |
| Source, `run-prd-plan` present | PR Verify | `build-and-test` | Plan | Plan |
| Source, `deploy-dev` present | PR Verify | `build-and-test` | Plan, apply and deploy | Plan only if `run-prd-plan` also present |
| Add `deploy-dev` | PR Controls | `deploy-dev / build-dev-artifact` in this run | Plan, apply and deploy | None, even with `run-prd-plan` present |
| Add `run-prd-plan` | PR Controls | `verify-pr-validation`, no rebuild | None, even with `deploy-dev` present | Plan only after verification |
| Add any other label | PR Controls | None (skipped jobs only) | None | None |
| Remove any label | None | None | None | None |

Drafts do no work. Dependabot PRs cannot apply or deploy to Dev; adding `deploy-dev` to one does nothing. Terraform Dependabot PRs receive `run-prd-plan` automatically, usually while the opening source run is still building; the verifier waits for that run. Label runs cannot replace, rename or leave pending the required source check. Running Terraform is not cancelled by a new PR event: a newer source run waits for the previous one, and stateful jobs queue in the repository's environment concurrency groups.

For a production plan, `verify-pr-validation` ([`verify-pr-validation/v1.0.0`](https://github.com/frasermolyneux/actions/tree/27c65180a89e03e6b5a763e7857feb56de1faa83/verify-pr-validation)) has only `actions: read` and does not check out PR code. It waits up to 15 minutes for the latest attempt of the latest non-draft PR Verify source run on this PR's exact head and tested merge commit, identified by its run name, and only a successful `build-and-test` in that attempt authorises the plan. A missing, failed, cancelled, skipped or stale result, or a timeout, stops the plan; there is no fallback to an older run. The verifier passes its PR Controls run attempt to the plan, which stops before Terraform unless that receipt matches the current attempt. Re-running only failed jobs keeps the earlier verifier result, so it cannot authorise a plan. To retry, re-run **all** PR Controls jobs, or remove `run-prd-plan` and add it again once a source run has succeeded. Do not push an empty commit or request a Dev deployment.

After it acquires the Production queue slot, every production plan, from a source run or a label, rereads the PR with the job's existing token. It stops before Terraform unless the PR is still open, non-draft and labelled `run-prd-plan`, with the same head and tested merge commit as the run. A plan that waited while the PR changed, its base moved or the label was removed, or whose PR read failed, therefore never plans an obsolete revision. If the PR or its tested merge has changed, add `run-prd-plan` again after the new source run succeeds; re-running the old run cannot pass. The plan keeps its usual PR comment and evidence.

### Main branch

**deploy-prd.yml** runs on pushes to `main` touching `src/**` or `terraform/**`. CI-only and documentation-only pushes do not queue a deployment. Workload changes promote through Dev to Production, with builds, Terraform operations and site uploads selected by changed paths and Dev state.

### Scheduled & On-Demand

- **codequality.yml**: Monday 07:30 UTC, manual dispatch, push to `main` and non-draft source PR events targeting `main`. Runs SonarCloud, CodeQL (Actions) and DevOps Secure Scanning; dependency review is PR-only.
- **deploy-dev.yml**: Manual Dev `build-site`, plan/apply and deployment.
- **deploy-prd.yml**: Manual dispatch promotes through Dev and Production. Friday 01:00 UTC maintenance skips Dev and targets Production.
- **destroy-development.yml**: Daily at 23:40 UTC or manual dispatch. Dev can be absent after teardown.
- **destroy-environment.yml**: Manual dispatch only, targeting `dev` or `prd`.

## Standard Developer Flow

### Local Development
```bash
cd src
bundle install
bundle exec jekyll serve
```

### Feature Branch → PR → Merge Flow

```mermaid
graph TD
    A[Create feature branch] --> B[Make commits]
    B --> C{Push to feature/bugfix/hotfix}
    C --> D[branch-build runs]
    D --> E[Open PR to main]
    E --> F[PR Verify runs]
    F --> G[build-and-test]
    G --> H[Dev TF Plan]
    H --> I{Add deploy-dev label?}
    I -->|Yes| J[PR Controls: build Dev artifact, apply and deploy]
    I -->|No| K[Review & Approve]
    J --> K
    K --> L[Merge PR]
    L --> M{Site or Terraform changed?}
    M -->|Yes| N[Promote changed workload via Dev to Prd]
    M -->|No| O[No push deployment]

    style D fill:#e1f5ff
    style F fill:#e1f5ff
    style M fill:#ffe1e1
    style N fill:#90EE90
```

## Dependabot auto-merge

**dependabot-automerge.yml** enables squash auto-merge when `dependabot-policy` allows it. Branch rules enforce required checks; the workflow does not separately wait for Terraform plans. After merge it explicitly dispatches the production deployment and code-quality workflows.

## Pipeline Building Blocks

- **Terraform**: `terraform-plan`, `terraform-plan-and-apply`, `terraform-destroy` composites from `frasermolyneux/actions`
- **Deployment**: `Azure/static-web-apps-deploy@v1` with API key pulled via `az staticwebapp secrets list`
- **Quality**: SonarCloud + CodeQL (Actions)

## Environment Variables

OIDC authentication uses GitHub environment variables (not secrets):
- `AZURE_CLIENT_ID`: Service principal app ID
- `AZURE_TENANT_ID`: Azure AD tenant
- `AZURE_SUBSCRIPTION_ID`: Target subscription

Defined in **Development** and **Production** environments within GitHub repository settings.

Terraform manages the Static Web App CNAME in Cloudflare using the
`CLOUDFLARE_API_KEY` GitHub environment secret, scoped to the `molyneux.me`
zone. The record is DNS-only so Azure can validate the custom domain.
PR Controls passes only that named secret to PR Verify, never `inherit`;
environment jobs use their environment copy, and Dependabot label runs use the
Dependabot copy.
