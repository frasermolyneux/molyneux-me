# Copilot Instructions

Molyneux.me is a Jekyll 4.3 static site deployed to Azure Static Web Apps, with Terraform-managed hosting and DNS.

## Layout and boundaries

- Maintained site source is under [`../src`](../src); posts are in [`../src/_posts`](../src/_posts) and site configuration is in [`../src/_config.yml`](../src/_config.yml).
- `../src/_site` is generated output. Change the source and rebuild rather than editing generated files.
- Terraform under [`../terraform`](../terraform) owns the Static Web App, storage, and CNAME binding. It consumes workload and monitoring remote state; it does not create the shared resource groups.
- Environment backend and variable files are paired under `terraform/backends` and `terraform/tfvars`.
- Authentication in workflows is OIDC-based. Do not introduce deployment credentials or hard-coded subscription identifiers.
- Commit each root's `.terraform-version` and `.terraform.lock.hcl`. Select the exact root CLI pin before invoking Terraform; normal initialization uses `-lockfile=readonly`. Regenerate provider selections only in a reviewed dependency-update PR; never commit state, plans, or `.terraform/`.

## Validation

- Site changes: `bundle exec jekyll build` from `src/`.
- Terraform formatting: `terraform -chdir=terraform fmt -check -recursive`.
- Use state-backed Terraform plans only for infrastructure changes with the required environment access.
- Follow the [PR event matrix](../docs/development-workflows.md#pr-verify-event-matrix). Only PR Verify source events report `build-and-test`; label runs in PR Controls are not source validation. `run-prd-plan` plans Production only after that source result is verified for the current merge in the same PR Controls attempt and the live PR is rechecked in the Production slot; retry by re-running all PR Controls jobs or re-adding the label. `deploy-dev` requests a real deployment. Dev teardown is scheduled daily at 23:40 UTC.

See [`../docs/development-workflows.md`](../docs/development-workflows.md) for deployment workflow behavior and [`../AGENTS.md`](../AGENTS.md) for the portable execution brief.
