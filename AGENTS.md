# AGENTS.md — molyneux-me

Personal Jekyll static site for molyneux.me, deployed to Azure Static Web Apps. Terraform provisions DNS + Static Web App + storage; GitHub Actions builds, plans, and deploys.

This file is the brief for the **GitHub Copilot coding agent** (and any other agent that follows the [agents.md](https://agents.md) convention). `.github/copilot-instructions.md` has the same repo orientation for humans in an editor.

Follow the shared [delivery workflow](https://github.com/frasermolyneux/.github/blob/main/docs/delivery-workflow.md).

---

## Scope

- **Static site**: Jekyll 4.3 (minima theme) under [src](src) — posts in `src/_posts`, config in `src/_config.yml`, Static Web Apps routing in `src/staticwebapp.config.json`. Never edit the generated `src/_site` output.
- **Infrastructure**: Terraform under [terraform](terraform) is the only IaC root. Provisions the Static Web App (Free SKU) and a storage account (images container), plus the DNS CNAME + custom domain validation. The resource group and monitoring action groups are consumed read-only from platform remote state (`platform_workloads_state`, `platform_monitoring_state`) — not created here.
- No application runtime, backend, database, or auth in this repo — static content + infra only.

## Commands

```pwsh
# Jekyll (from src/)
cd src
bundle install
bundle exec jekyll serve   # local dev, serves on :4000
bundle exec jekyll build   # production build, matches CI

# Terraform (from repo root)
terraform -chdir=terraform fmt -check -recursive
terraform -chdir=terraform init -lockfile=readonly -backend-config=backends/dev.backend.hcl
terraform -chdir=terraform validate
terraform -chdir=terraform plan -var-file=tfvars/dev.tfvars
```

## State & ownership boundaries

- `terraform/backends/{dev,prd}.backend.hcl` select the remote state backend; `terraform/tfvars/{dev,prd}.tfvars` supply environment variables.
- Remote state is read-only input: `platform_workloads_state` (resource group + admin unit lookup), `platform_monitoring_state` (action group ids). This repo does not own or modify those states.
- Commit each root's `.terraform-version` and `.terraform.lock.hcl`. Select the exact root CLI pin before invoking Terraform; normal initialization uses `-lockfile=readonly`. Regenerate provider selections only in a reviewed dependency-update PR; never commit state, plans, or `.terraform/`.
- Ecosystem lockfiles that ARE tracked and must stay: `src/Gemfile.lock` (Ruby bundler).

## Do NOT

- Introduce client secrets, connection strings, or hard-coded subscription IDs beyond what already exists in `terraform/tfvars/*.tfvars`. Auth is OIDC + managed identity only.
- Edit the generated `src/_site` output directly — it is build output, not source.
- Modify `.github/workflows/` or `.github/dependabot.yml` unless that is the explicit task.
- Change the Azure resource naming convention (`stapp-{workload}-{environment}-{location}`, `sa{random_id}`) or tags.

## Workflow controls

Follow the [PR event matrix](docs/development-workflows.md#pr-verify-event-matrix). Only a real source `build-and-test` from PR Verify counts as validation. Labels run through PR Controls: `run-prd-plan` plans Production only after verifying that source result for the current merge in the same PR Controls attempt and rechecking the live PR in the Production slot; retry by re-running all PR Controls jobs or re-adding the label, and do not push an empty commit to request a plan. `deploy-dev` is a deployment request, not a validation shortcut. Development is scheduled for teardown daily at 23:40 UTC and can be absent.

CI-only main pushes are excluded by deployment push-path filters before workflow concurrency; they do not enqueue or displace cloud/backend deployments. Automatic deployment requires a change to the workload inputs already declared by the deployment filters; scheduled maintenance and explicit workflow dispatch retain their existing behavior. A deployment-workflow-only change requires explicit dispatch to exercise cloud operations.
