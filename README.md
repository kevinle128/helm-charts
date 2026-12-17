# helm-charts

Helm charts for Rancher Apps on the VTC K3s cluster. Rancher reads this repository as a Git chart repository
(`charts/<name>/<version>/`).

| Chart | Version | Source |
|---|---|---|
| `firecrawl` | 0.2.0 | Copy of `examples/kubernetes/firecrawl-helm` from [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) at `4610879`, plus `templates/extra-manifests.yaml` (renders `.Values.extraManifests`). |

The charts hold no secret values. Values for each release are kept with the deployment, not here.
Each chart keeps its upstream license (Firecrawl: AGPL-3.0).
