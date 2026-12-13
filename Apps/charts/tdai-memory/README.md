# tdai-memory (Labgrid)

TencentDB Agent Memory on Labgrid: **Memory Core** (Gateway / MCP) + **Memory Hub**
(Panel + Knowledge) + **Memory Proxy** (Hermes LLM injection), with DeepSeek for Hub
LLM and Proxy upstream.

ArgoCD ApplicationSet discovers `Apps/charts/tdai-memory` → app `tdai-memory`,
namespace `tdai-memory-system`.

## Hostnames

| Host | Backend | Port |
|------|---------|------|
| `memory.labgrid.net` | Memory Core | 8420 |
| `memory-hub.labgrid.net` | Hub Panel | 8125 |
| `memory-ks.labgrid.net` | Hub Knowledge | 8424 |
| `memory-proxy.labgrid.net` | Memory Proxy | 8096 |
| `memory-mcp.labgrid.net` | Streamable HTTP MCP | 8080 (`/tdai/memory`, `/tdai/knowledge`) — needs NPM host |
| `memory-proxy.labgrid.net` | also serves MCP | `/tdai/memory`, `/tdai/knowledge` (ready now) |

TLS uses Gateway wildcard `labgrid-wildcard-tls` (no per-app cert). Parent Gateway:
`labgrid-gateway` in `nginx-gateway`, sections `http` + `https`.

## DNS / edge

Point DNS A/CNAME for `memory`, `memory-hub`, `memory-ks`, `memory-proxy`, and **`memory-mcp`** at
Gateway VIP **`192.168.1.205`**, or NPM-forward to `http://192.168.1.205:80`
(Force SSL off / Cloudflare Full — same pattern as Forgejo).

## Azure Key Vault (before first sync)

Create these secrets in the vault backed by `ClusterSecretStore` `azure-kv-cluster-store`.
Chart values store **key names only**.

| AKV secret name | Used as |
|-----------------|---------|
| `tdai-gateway-api-key` | Core `TDAI_GATEWAY_API_KEY` + Hub `REMOTE_INSTANCE_KEY` + Proxy `tdai.apiKey` / `skill.serviceToken` (Bearer for MCP & Proxy→Core) |
| `tdai-deepseek-api-key` | Hub + Core `LLM_API_KEY` + Proxy upstream `apiKey` |
| `tdai-deepseek-base-url` | optional; default `https://api.deepseek.com/v1` from values |
| `tdai-deepseek-model` | optional; default `deepseek-v4-flash` from values |
| `tdai-memory-backup-sas-token` | SAS for Blob container `tdai-memory-backup` (backup CronJob) |

Proxy reuses `tdai-memory-credentials` (no separate `tdai-proxy-upstream-*` unless you
split later). Generate a strong random gateway API key (do **not** use empty/`local` —
Core is publicly reachable).

**Ops (out of chart):** create a Hub business `user_key` (`sk-mem-…`) for Hermes.
Drive Proxy clients with that user_key — never the gateway Bearer.

Example (Azure CLI):

```bash
az keyvault secret set --vault-name labgrid --name tdai-gateway-api-key --value "$(openssl rand -hex 32)"
az keyvault secret set --vault-name labgrid --name tdai-deepseek-api-key --value "<deepseek-api-key>"

# Blob container + SAS (same storage account pattern as Forgejo/linkding PG backups)
az storage container create --account-name labgrid --name tdai-memory-backup --auth-mode login
# Create a container SAS (read/write/list/delete), then:
az keyvault secret set --vault-name labgrid --name tdai-memory-backup-sas-token --value "<sas-token-without-leading-?>"
```

## Architecture notes

- Core: **1 replica**, RWO PVC (`synology-iscsi-delete`). SQLite standalone — do not scale replicas.
- Hub: separate knowledge PVC; talks to Core via in-cluster DNS `http://tdai-memory-core:8420`.
- Proxy: Recreate, port 8096; ConfigMap from values + gateway/DeepSeek keys from the same credentials secret; talks to Core for auth / skill / knowledge / memory injection; upstream LLM = DeepSeek.
- `KNOWLEDGE_PUBLIC_BASE_URL=https://memory-ks.labgrid.net/v3` (required).
- Hub `REMOTE_INSTANCE_PROXY_URL=https://memory-proxy.labgrid.net` (Panel client URL card).
- **Clients:** Hermes → Proxy; Cursor/Codex → `tdai-mcp` → Core HTTPS.
- Rollback Proxy: `proxy.enabled: false` (or remove Proxy templates).

## Scenario upsert overlay (L2 create without kubectl)

Official Memory Core `POST /v3/scenario/write` is **update-only** (404 if the path is missing).
Stock `1.0.4` still lacks authenticated create — Labgrid uses a thin GHCR overlay.

### Production images (what Argo uses)

| Component | Image | Why |
|-----------|--------|-----|
| Core | `ghcr.io/mcvavy/labgrid-tdai-memory-core:scenario-upsert-20261213` | Overlay on Core **1.0.4** (product v2.0.4) — L2 create via upsert |
| Hub | `agentmemory/memory-hub:1.0.4` | Lockstep with Core 1.0.4 |
| Proxy | `agentmemory/memory-proxy:1.0.4` | Hermes injection path |
| MCP HTTP | `ghcr.io/mcvavy/labgrid-tdai-mcp-http:1.0.1` | Streamable HTTP for Grok Bot (`memory-mcp.labgrid.net`) |

Chart defaults in `values.yaml` stay on Docker Hub `agentmemory/memory-core:1.0.4` /
`memory-hub:1.0.4` / `memory-proxy:1.0.4`. There are **no** `imagePullSecrets` on Core —
the GHCR package must remain **public**. MCP HTTP image is private GHCR; namespace SA
`default` uses `ghcr-mcvavy` pull secret (or publish the package public like Core).

Grok Bot connector steps: [`docs/mcp-http.md`](docs/mcp-http.md).

### Overlay build / republish

Build context: [`core-image/`](core-image/) (thin overlay of
`agentmemory/memory-core:1.0.4@sha256:5a1bb13b…`). Workflow:
[`.github/workflows/tdai-memory-core-image.yml`](../../../.github/workflows/tdai-memory-core-image.yml).

Reference overlay keys: [`values-overlay-upsert.yaml`](values-overlay-upsert.yaml)
(merged into `values-production.yaml`).

After Argo sync, smoke:
```bash
curl -fsS -H "Authorization: Bearer $TDAI_GATEWAY_BEARER" \
  -H 'Content-Type: application/json' -H 'x-tdai-service-id: default' \
  -d '{"team_id":"...","agent_id":"...","user_id":"...","path":"atoms/smoke-upsert.md","content":"ok","summary":"smoke"}' \
  https://memory.labgrid.net/v3/scenario/upsert
```

| Item | Value |
|------|--------|
| Local build tag | `tdai-memory-core:scenario-upsert-overlay-20261213` |
| GHCR publish | `ghcr.io/mcvavy/labgrid-tdai-memory-core:scenario-upsert-20261213` |
| Patched files | `/app/src/gateway/v2-router.ts`, `/app/src/gateway/v2-schemas.ts` |
| Semantics | last-writer-wins; PVC layout unchanged |

**Rollback Core:** `scenario-upsert-20261030` or stock `agentmemory/memory-core:1.0.3`.
Hub rollback: `1.0.3`. Proxy: `proxy.enabled: false`.

MCP clients (`tdai-mcp`) call upsert first, then fall back to write; they never use kubectl/PVC access.

## Hermes → Proxy

See [`docs/hermes-proxy.md`](docs/hermes-proxy.md). Pattern:

```yaml
# ~/.hermes/config.yaml on GMKtec agentbox
model:
  provider: custom
  base_url: https://memory-proxy.labgrid.net/hermes/default
  api_key: <Hub user_key sk-mem-...>
  extra_headers:
    x-team-id: team-ycmv3vdtyr
    x-agent-id: agt-ycm46tmn2k
    x-task-id: <task from Hub>
    x-conversation-id: <stable session id>
```

## Hub assets (Skills / Wiki / CodeGraph)

After Proxy is healthy, use Panel https://memory-hub.labgrid.net:

1. Confirm Team / Agent / **Task** (Proxy requires `x-task-id`).
2. **Skills:** import/create SOPs (`SKILL.md` zips); set visibility; **Agent Loadout** bind to Hermes agent.
3. **Wiki / CodeGraph:** Knowledge workshop at https://memory-ks.labgrid.net — import docs/repos agents should use.
4. Verify Hermes turn gets skill + memory injection (sessionInit / no bypass).

## Data migration (local → cluster)

Host install was Core-only under `~/agent-memory`.

1. Stop local Core: `docker rm -f tdai-memory-core`
2. Archive: `tar -C ~/agent-memory -czf /tmp/tdai-memory-data.tgz data`
3. After PVC `tdai-memory-core-data` is Bound and Core has been synced once, run:

```bash
chmod +x Apps/charts/tdai-memory/scripts/migrate-data.sh
ARCHIVE=/tmp/tdai-memory-data.tgz ./Apps/charts/tdai-memory/scripts/migrate-data.sh
```

4. Keep FTS / `promptMode: code` from the chart ConfigMap (already in-tree).

## MCP cutover (Cursor / Codex)

Point clients at the cluster Core (keep team/agent/user IDs from `~/agent-memory/.env`):

```bash
export TDAI_GATEWAY_URL=https://memory.labgrid.net
export TDAI_GATEWAY_BEARER=<same value as AKV tdai-gateway-api-key>
# keep TDAI_TEAM_ID / TDAI_AGENT_ID / TDAI_USER_ID
```

Reload Cursor MCP / Codex. Smoke: `tdai_recall`, then write a small atom from a second machine.

Avoid dual-writers: leave local Core stopped (or offline-only fallback).

## Smoke after Argo sync

```bash
kubectl -n tdai-memory-system get pods,svc,httproute,externalsecret,pvc
curl -fsS -H "Authorization: Bearer $TDAI_GATEWAY_BEARER" https://memory.labgrid.net/health
curl -fsS https://memory-hub.labgrid.net/health
curl -fsS https://memory-ks.labgrid.net/health
curl -fsS https://memory-proxy.labgrid.net/health
```

## Backup (PVC → Azure Blob)

Daily CronJob (03:00 UTC by default) scales Core/Hub to **0**, tars both PVCs, uploads to Azure Blob, prunes old blobs, then scales back to **1**. Brief MCP outage during the job is expected (SQLite consistency). Proxy is ephemeral (`emptyDir`) and is not part of the backup.

| Item | Value |
|------|-------|
| CronJob | `tdai-memory-backup` |
| Container | `labgrid` / `tdai-memory-backup` |
| Blobs | `core/tdai-core-<ts>.tgz`, `hub/tdai-hub-<ts>.tgz` |
| AKV | `tdai-memory-backup-sas-token` |
| Toggle | `backup.enabled` in values (`true` in `values-production.yaml`) |

### Review rendered manifests

```bash
cd Apps/charts/tdai-memory
helm template tdai-memory . -f values.yaml -f values-production.yaml -n tdai-memory-system \
  --show-only templates/backup-rbac.yaml \
  --show-only templates/backup-external-secret.yaml \
  --show-only templates/backup-configmap.yaml \
  --show-only templates/backup-cronjob.yaml
```

Or write a reviewable dump:

```bash
./scripts/render-backup-manifests.sh > /tmp/tdai-backup-manifests.yaml
```

### Manual trigger

```bash
kubectl -n tdai-memory-system create job --from=cronjob/tdai-memory-backup tdai-backup-manual-$(date +%s)
kubectl -n tdai-memory-system logs -f job/tdai-backup-manual-... -c backup
```

### Restore (DR / new cluster)

1. Sync chart + recreate AKV secrets (gateway key, DeepSeek, backup SAS).
2. Download and unpack into PVCs:

```bash
export SAS_TOKEN='<same as AKV tdai-memory-backup-sas-token>'
./Apps/charts/tdai-memory/scripts/restore-from-blob.sh list
./Apps/charts/tdai-memory/scripts/restore-from-blob.sh restore-latest
# or: CORE_TS=... HUB_TS=... ./scripts/restore-from-blob.sh restore
```

3. Smoke health + MCP bearer / team-agent IDs from `~/agent-memory/.env`.

## Out of scope

- Multi-replica / Redis Core service mode
- Staging ApplicationSet
- Velero / K8up (cluster-wide backup platform)
