# Memory Core overlay: `POST /v3/scenario/upsert`

Thin overlay of the latest **stable** Memory Core image so authenticated clients can **create** L2 scenario files over HTTPS. Official Core `POST /v3/scenario/write` remains update-only (404 if the path is missing).

## Base

| Field | Value |
|-------|--------|
| Image | `agentmemory/memory-core:1.0.4` (product v2.0.4) |
| amd64 digest | `sha256:5a1bb13b2bfc242fdf43b4cd470f97f7ab03fc7a42babed9161d7de46f332487` |
| index digest | `sha256:8d8c72cc6eb9dd78665af65c7ca5cba8f266e54e620930e2826e078b1dd6c855` |

Gateway sources match GitHub tag `v2.0.4`. Not used as base: floating `latest`.

## Changed files

| Path in image | Role |
|---------------|------|
| `/app/src/gateway/v2-schemas.ts` | `scenarioUpsertRequestSchema` (`.md` only, content ≤ 1 MiB, summary ≤ 2000) |
| `/app/src/gateway/v2-router.ts` | `POST /v3/scenario/upsert` only; write unchanged |

`upstream/` is a byte copy from the base image for review. `patched/` is the minimal delta.

## Semantics

- Create if missing (`operation=created`); update if present (`operation=updated`).
- Preserve META `created` on update; refresh `updated`; set/replace `summary` when provided.
- Same post-steps as write: `syncProfileToVdb`, `refreshSceneIndex`, `recordAudit` (action `update`).
- **Last-writer-wins** (storage has no exclusive create / CAS).
- PVC layout unchanged.

## Local build

```bash
cd Apps/charts/tdai-memory/core-image
docker build --platform linux/amd64 \
  -t tdai-memory-core:scenario-upsert-overlay-20261213 \
  .
```

Publish name:  
`ghcr.io/mcvavy/labgrid-tdai-memory-core:scenario-upsert-20261213`

## Rollback

Pin Core back to `scenario-upsert-20261030` or stock `agentmemory/memory-core:1.0.3`. Existing PVC data stays valid.
