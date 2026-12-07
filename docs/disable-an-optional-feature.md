{/* This doc is aggregated into the EKS Forge documentation site: https://eks-forge.readthedocs.io/latest/. It is not meant to be read directly in this repository. */}

This guide shows you how to turn an [optional feature](/docs/optional-features/) off and destroy it, in `dev` from your [forked catalog](/docs/quickstart/installation/#fork-the-eks-forge-catalog), or in `staging` and `prod` from your [live fork](/docs/deployment/get-started/live-repository-setup/#fork-the-live-repository). You turn it off in CI first, then destroy it, for the reason given in [Why Disable Comes Before Destroy](/docs/optional-features/how-optional-features-work/#why-disable-comes-before-destroy).

The examples disable `gpu`. For another feature, replace `gpu` and `GPU` with its name.

## Turn the Toggle Off

Each fork has its own `.env` file. Remove the `FEATURE_GPU_ENABLED` line from the `.env` file of each fork you disable the feature in: your catalog fork for `dev`, your live fork for `staging` and `prod`. Then unset it in your shell:
```bash
unset FEATURE_GPU_ENABLED
```

Then rerun the Feature Toggles bootstrap pipeline, so CI and CD stop deploying the feature:
- For `dev`, from your catalog fork, as in [Feature Toggles Bootstrap](/docs/optional-features/feature-toggles-bootstrap/).
- For `staging` and `prod`, from your live fork, as in [Feature Toggles](/docs/deployment/get-started/live-repository-setup/#feature-toggles).

`gh variable list` should no longer show `FEATURE_GPU_ENABLED`.

## Destroy the Feature in Dev

Skip this section if the feature isn't deployed in your `dev` stack.

A disabled feature is no longer generated, so set its toggle again for this shell only, and destroy its stack. From the root of your catalog fork:
```bash
source .env
cd pipelines/dev/eks/stack
export FEATURE_GPU_ENABLED=true
terragrunt stack clean
terragrunt stack generate
cd .terragrunt-stack/gpu
terragrunt run --all destroy --non-interactive --no-stack-generate
unset FEATURE_GPU_ENABLED
cd ../..
terragrunt stack clean
```

The last `terragrunt stack clean` removes the feature's directory, so your next `run --all` doesn't pick it up.

## Destroy the Feature in Prod

Do the same as in `dev`, from the root of your live fork:
```bash
source .env
cd live/prod/eks/stack
export FEATURE_GPU_ENABLED=true
terragrunt stack clean
terragrunt stack generate
cd .terragrunt-stack/gpu
terragrunt run --all destroy --non-interactive --no-stack-generate
unset FEATURE_GPU_ENABLED
cd ../..
terragrunt stack clean
```

Terratest destroys `staging` after each run. If a `staging` is still running, such as one you deployed yourself or one a cancelled run left behind, run the same commands from `live/staging/eks/stack`.

## Check the Feature Is Gone

With `kubectl` pointed at the cluster, check that the feature's root Application, its namespace, and its NodePools are gone. Each command prints nothing:
```bash
kubectl get applications -n argocd | grep gpu
kubectl get namespaces | grep gpu
kubectl get nodepools | grep gpu
```
