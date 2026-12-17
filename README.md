# helm-charts

Helm charts for Rancher Apps on the VTC K3s cluster. Rancher reads this repository as a Git chart repository
(`charts/<name>/<version>/`).

| Chart | Version | Source |
|---|---|---|
| `firecrawl` | 0.2.1 | Copy of `examples/kubernetes/firecrawl-helm` from [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) at `4610879`, with these changes: `templates/extra-manifests.yaml` (renders `.Values.extraManifests`); `templates/nuq-reconciler-worker-deployment.yaml` (the `nuq-reconciler-worker` role that the upstream harness runs but the chart lacks); a startup probe on RabbitMQ, so a slow first boot is not killed by the liveness probe. Set `extractWorker.enabled: false` with the open-source image: it has no `extract-worker` role. |

The charts hold no secret values. Values for each release are kept with the deployment, not here.
Each chart keeps its upstream license (Firecrawl: AGPL-3.0).
