## OpenObserve (Labgrid)

Single-binary **OpenObserve standalone** umbrella for the labgrid home cluster — logs, metrics, and traces in one process (local/disk mode), as a simpler alternative to the LGTM stack in `Apps/charts/monitoring`.

| Item | Detail |
|------|--------|
| Upstream chart | `openobserve/openobserve-standalone` **1.1.15** (app `v1.1.2`) |
| Mechanism | Argo CD `labgrid-production` ApplicationSet |
| Values | `values-production.yaml` |
| Release / namespace | `open-observe` → `open-observe-system` |
| Storage | Synology iSCSI PVC (`synology-iscsi-delete-wffc`), default **50Gi** |
| UI | https://observe.labgrid.net (Gateway API → `labgrid-gateway` / MetalLB `.205`) |

### Why standalone

- One StatefulSet + PVC; no Loki/Tempo/Prometheus/Grafana/Alloy dependency graph
- SQLite meta + disk streams (`ZO_LOCAL_MODE=true`)
- Ingest via HTTP Basic (root user) — Elasticsearch-compatible APIs where supported

HA / S3 / Postgres meta is available via the full `openobserve` chart later if needed; this chart intentionally stays standalone for lab sizing.

### Dependencies

```bash
helm dependency update Apps/charts/open-observe
```

### Azure Key Vault (before Argo sync)

| AKV secret | Maps to |
|------------|---------|
| `labgrid-openobserve-root-email` | `ZO_ROOT_USER_EMAIL` |
| `labgrid-openobserve-root-password` | `ZO_ROOT_USER_PASSWORD` |
| `labgrid-openobserve-report-server-secret` | `ZO_REPORT_SERVER_SECRET` (stable; avoids Argo `lookup` churn) |

ESO `ClusterSecretStore`: `azure-kv-cluster-store` → Secret `labgrid-openobserve-credentials`.

### Edge / DNS

Production uses **Gateway API** (same pattern as n8n `automata.labgrid.net` and forgejo `git.labgrid.net`):

| Item | Value |
|------|--------|
| Gateway | `labgrid-gateway` in `nginx-gateway` |
| Listeners | `http` + `https` (`hostname: *.labgrid.net`, TLS `labgrid-wildcard-tls`) |
| HTTPRoute host | `observe.labgrid.net` |
| VIP | `192.168.1.205` (not ingress-nginx `.204`) |

DNS / Zoraxy: point `observe.labgrid.net` at Gateway VIP `.205` (or forward HTTP to it), same as other `*.labgrid.net` Gateway apps.

Not required for the PoC namespace `open-observe-poc` (ClusterIP + `kubectl port-forward`).

### PoC (already on cluster)

```bash
# Namespace open-observe-poc — Helm release openobserve-poc
kubectl -n open-observe-poc port-forward svc/openobserve-poc-openobserve-standalone 5080:5080
# UI: http://127.0.0.1:5080
# PoC root: root@labgrid.local / LabgridO2Poc#2026
```

Tear down when finished inspecting:

```bash
helm -n open-observe-poc uninstall openobserve-poc
kubectl delete ns open-observe-poc
```

### Ingest smoke (in-cluster / port-forward)

```bash
curl -u "$EMAIL:$PASS" -H 'Content-Type: application/json' \
  http://127.0.0.1:5080/api/default/demo/_json \
  -d '[{"level":"info","message":"hello openobserve"}]'
```

### Collector (optional follow-up)

Ship pod logs / OTLP with `openobserve/openobserve-collector` pointed at:

`http://open-observe-openobserve-standalone.open-observe-system.svc.cluster.local:5080`

(Authorization = Basic of the root user.) Not included in this chart yet.

### Upgrading

1. Bump `openobserve-standalone` version in `Chart.yaml`
2. `helm dependency update Apps/charts/open-observe`
3. Bump chart `version` and merge to `main` (Argo syncs)
