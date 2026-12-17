# kubernetes-json-schema

A repo to host custom resource definitions and older versions of some resources to be use with `kubeval` and `kubeconform`, called from the `helm-charts` repo.

## Add new schema

Schema's are generated using the `build.sh` script. Schema's are generated based on the CRD YAML. The script downloads the CRD YAML into `input/` folder and then create the JSON schema and store them in the `master-standalone-strict` folder.

Note: `build.sh` has dependency on sponge (brew install sponge).

To regenerate one source only, set `ONLY` to its name, for example `ONLY=kyverno ./build.sh`.

## Kyverno

`build.sh` takes the Kyverno CRDs from a pinned release. Between upgrades, the pin matches the Kyverno app version in production. At upgrade start, move it to the target app version before dev rollout; GitOps `Chart.yaml` files pin a Helm chart version (for example, chart 3.8.2 maps to Kyverno 1.18.2). Regenerate with `ONLY=kyverno ./build.sh`. These schemas let gitops kubeconform validate Kyverno resources.
