# iot-streaming-platform-manifests

Deployment state for [iot-streaming-platform](https://github.com/heeyeon-yang/iot-streaming-platform), split into its own repo so ArgoCD has a single source of truth to watch and the app repo's commit history isn't mixed with deploy noise.

## This repo is not edited by hand

Everything under `base/` is Kustomize manifests, and image tags here are updated automatically by the app repo's CI (`build-and-deploy.yml`) after each image build. The `github-actions[bot]` commits ("chore: update image tags to ...") are that automation running, not manual work. If you're looking for application code or Terraform, that's all in the app repo.

## Layout

- `argocd/application.yaml` — the ArgoCD Application. Points at this repo's `base/` path, targets the `iot-streaming` namespace, syncs with `automated + prune + selfHeal` so cluster state can't drift from what's committed here.
- `argocd/monitoring.yaml` + `argocd/platform-project.yaml` — kube-prometheus-stack (Prometheus, Alertmanager, Grafana) as its own ArgoCD Application in a separate `platform` project, since it needs cluster-scoped resources the app project isn't allowed to create.
- `argocd/appproject.yaml` — a scoped AppProject (this repo only, `iot-streaming` namespace only). Core-install doesn't create the `default` project, so it's declared here instead of created by hand.
- `base/` — namespace, service accounts, services, configmap, and deployments for the four services (ingestion-api, read-api, stream-processor, alerting-service), plus:
  - `hpa.yaml` — CPU-based autoscaling for the two HTTP APIs (2 to 5 / 2 to 4 replicas). Needs metrics-server.
  - `pdb.yaml` — keeps one API replica up during node drains and node group upgrades.
  - `monitoring/` — a PodMonitor that scrapes `/metrics` from all four services, PrometheusRules (consumer lag, consumer stuck, DLQ, ingest error rate, p95 latency, restart loops), and the Grafana dashboard as a ConfigMap.
  - `networkpolicies.yaml` — default deny, then only DNS + HTTPS egress and each service's own port for ingress. Enforced by the VPC CNI network policy agent.

## Bootstrap

```bash
# ArgoCD core-install already running in the `argocd` namespace
kubectl apply -f argocd/
```

That creates both AppProjects and both Applications; everything after that comes from git.

## Workload defaults

| | HTTP APIs | Kinesis consumers |
|---|---|---|
| Replicas | HPA, min 2 | 1, `Recreate` strategy |
| Probes | readiness + liveness on `/health` | readiness + liveness on `:8080/health` |
| Security | non-root (UID 10001), read-only root FS, all capabilities dropped, seccomp RuntimeDefault | same |
| Resources | requests set, memory limit only | same |

Consumers stay at one replica on purpose: two pods reading the same shard without lease coordination would process every record twice. `Recreate` stops the old pod before the new one starts, and the checkpoint table lets the new pod pick up from the last processed sequence number, so a deploy costs a few seconds of latency instead of lost or duplicated records.

CPU limits are left off on purpose. A CPU limit throttles a container even when the node has idle CPU, which shows up as latency spikes; requests are what the scheduler and HPA use. Memory limits stay, because memory can't be throttled, only OOM-killed.

## CI

`.github/workflows/validate.yml` renders `base/` and checks it with kubeconform (schema) and Checkov (security/best practice) on every PR and push, so a broken manifest is caught before ArgoCD tries to apply it.

## Secrets aren't committed here

`base/secret-alerting.example.yaml` shows the shape of the `alerting-secrets` Secret (just `SLACK_WEBHOOK_URL`), but the real one is created directly in-cluster with `kubectl create secret` and is gitignored. An earlier version of this had the actual webhook URL committed (base64, but still plaintext-recoverable) in a public repo. The webhook was revoked and reissued, and the secret was pulled out of Kustomize entirely so ArgoCD's `selfHeal` can't reintroduce it from git.

## How a deploy happens

A push to `main` in the app repo that touches `services/**` triggers GitHub Actions, which builds and pushes the four images to ECR, then clones this repo and runs `kustomize edit set image` for each service before committing the new tags. ArgoCD picks up that commit and reconciles the cluster. HPA-managed `spec.replicas` is listed under `ignoreDifferences`, so autoscaling isn't reported as drift.
