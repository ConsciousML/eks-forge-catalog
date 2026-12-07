{/* This doc is aggregated into the EKS Forge documentation site: https://eks-forge.readthedocs.io/latest/. It is not meant to be read directly in this repository. */}
# Feature Toggles Bootstrap Reference

The [`feature_toggles` stack](../../stacks/feature_toggles/), deployed by the [`feature_toggles` pipeline](../../pipelines/bootstrap/feature_toggles/), makes the GitHub Actions variables of a repository match the `FEATURE_<NAME>_ENABLED` toggles set to `true` in the shell. It adds a variable set to `true` for each of them, and removes the variable of each toggle that isn't set anymore. The `setup` action of CI and CD exports these variables before running Terragrunt. Environment-independent, run once in the catalog fork and once in the live fork, then again after each toggle change.

For setup steps, read the [Feature Toggles Bootstrap](/docs/optional-features/feature-toggles-bootstrap/). For why it exists, read [CI Deploys What You Enabled](/docs/optional-features/how-optional-features-work/#ci-deploys-what-you-enabled).

## Modules

| Name | Unit | Module |
|------|------|--------|
| `feature_toggles` | [`units/github/variables/feature_toggles`](../../units/github/variables/feature_toggles/) | [`github_variables`](/docs/reference/terraform_modules/github_variables/) |

## Inputs

| Name | Description | Type | Default | Required |
|------|------|------|---------|----------|
| `github_token` | GitHub personal access token with `repo` permissions, from [`GITHUB_TOKEN`](/docs/reference/environment_variable/#github_token). | `string` | - | Yes |
| `github_repo_name` | GitHub repository name where the variables are stored: the catalog fork from `pipelines/bootstrap/`, the live fork from `live/bootstrap/`. | `string` | - | Yes |
| `enabled_toggles` | Names of the toggles to store, each set to `true`. The pipeline collects every variable of the shell matching `FEATURE_[A-Z0-9_]+_ENABLED=true`. | `list(string)` | - | Yes |

## Outputs

| Name | Description |
|------|-------------|
| `variables_created` | List of GitHub variables that were created. |
