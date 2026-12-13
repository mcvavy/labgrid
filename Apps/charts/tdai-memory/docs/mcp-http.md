# Streamable HTTP MCP (`memory-mcp.labgrid.net`)

Public HTTPS MCP for agents that cannot run local stdio (notably **Grok Bot**).
Same tools as host `tdai-mcp` + `tdai-knowledge-mcp`.

## Endpoints

| URL | Tools |
|-----|--------|
| `https://memory-proxy.labgrid.net/tdai/memory` | `tdai_recall`, `tdai_capture`, skills, L0–L3 writes, … |
| `https://memory-proxy.labgrid.net/tdai/knowledge` | `knowledge_assets`, `wiki_*`, `code_*` |
| `https://memory-mcp.labgrid.net/tdai/memory` | same (needs NPM proxy-host → `http://192.168.1.205:80`, Force SSL off) |
| `https://memory-mcp.labgrid.net/tdai/knowledge` | same |

Prefer **memory-proxy** URLs until NPM has a host for `memory-mcp.labgrid.net`
(Cloudflare DNS already points there; origin 107.x returns 404 without NPM).

Auth (required): `Authorization: Bearer <tdai-gateway-api-key>`  
(same value as Core Layer-1 / `TDAI_GATEWAY_BEARER`).

Health (no auth): pod `/health` only (not routed publicly by default).

## Grok Bot — Connect apps

1. Open Grok Bot → **Connect apps** / custom MCP connector.
2. Add **Streamable HTTP** (or “HTTP MCP”) server:
   - Name: `tdai-memory`
   - URL: `https://memory-proxy.labgrid.net/tdai/memory`
   - Headers: `Authorization: Bearer <gateway-api-key>`
3. Add second connector:
   - Name: `tdai-knowledge`
   - URL: `https://memory-proxy.labgrid.net/tdai/knowledge`
   - Same Bearer header.
4. Confirm tools appear (`tdai_recall`, `knowledge_assets`, …).

Do **not** use agentbox `~/.cursor/mcp.json` or stdio paths — Grok Bot ignores those for remote sessions.

## Image

```bash
cd ~/agent-memory
docker build --platform linux/amd64 \
  -f tdai-mcp-http/Dockerfile \
  -t ghcr.io/mcvavy/labgrid-tdai-mcp-http:1.0.0 \
  .
docker push ghcr.io/mcvavy/labgrid-tdai-mcp-http:1.0.0
# Make package public (cluster has no ghcr pull secret):
gh api -X PUT /user/packages/container/labgrid-tdai-mcp-http/visibility -f visibility=public
```

## Smoke

```bash
BEARER=$(kubectl -n tdai-memory-system get secret tdai-memory-credentials \
  -o jsonpath='{.data.gateway-api-key}' | base64 -d)

curl -fsS -X POST https://memory-mcp.labgrid.net/memory \
  -H "Authorization: Bearer $BEARER" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"smoke","version":"0"}}}'
```
