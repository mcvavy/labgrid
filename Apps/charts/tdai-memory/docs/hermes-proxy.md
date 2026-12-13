# Hermes → Memory Proxy (Labgrid)

Primary Tencent path for **Hermes on GMKtec**: LLM traffic goes through Memory Proxy
so skills / knowledge / L2–L3 memory inject automatically. **Cursor / Codex stay on
`tdai-mcp` → Core** (`https://memory.labgrid.net`).

## Prerequisites

1. Proxy healthy: `https://memory-proxy.labgrid.net/health`
2. Hub Panel: https://memory-hub.labgrid.net — Team, Agent, **Task** (required), Skills loadout
3. Hub **user_key** (`sk-mem-…`) for the Hermes operator (API Key page). Do **not** use
   the Core gateway Bearer (`tdai-gateway-api-key`) as Hermes `api_key`.
4. Chart Deployment startup patches Proxy `auth.ts` so `/v3/meta/auth/verify` sends
   `Authorization: Bearer $GATEWAY_API_KEY` (Core Layer-1). Without that, Hermes gets
   Cloudflare **502** / “waiting on provider” while Proxy logs `auth.verify.httpError 401`.
5. Proxy `injection.externalGatewayUrl` must be `https://memory-proxy.labgrid.net`.
   Otherwise injected skill-bridge curls use the pod ClusterIP and hang on agentbox.
6. skill-bridge L1 session lookup must include the `hermes:` prefix (chart boot patch).
   Stock 1.0.4 only tries bare / `codebuddy:` / `claude-code:`, so Hermes skill-bridge
   calls get `40101 session not initialized` even after a successful chat turn.
   Use `x-conversation-id: hermes-labgrid-1` (exact value from Hermes `extra_headers`).

## Hermes config (agentbox)

Apply the same `model:` block to **every chat profile you use**, not only the
default home config. Desktop profiles live under
`~/.hermes/profiles/<name>/config.yaml` (e.g. `director`). Updating only
`~/.hermes/config.yaml` leaves Director/Codex profiles on ChatGPT.

```yaml
model:
  default: deepseek-chat
  provider: custom
  base_url: https://memory-proxy.labgrid.net/hermes/default
  api_key: <Hub user_key sk-mem-...>
  extra_headers:
    x-team-id: team-ycmv3vdtyr
    x-agent-id: agt-ycm46tmn2k
    x-task-id: <task_id from Hub Task Management>
    x-conversation-id: <stable session id, e.g. hermes-labgrid-1>
```

On agentbox, helper script (never prints the key):

```bash
HERMES_TDAI_USER_KEY='sk-mem-...' ~/.hermes/apply-memory-proxy.sh
HERMES_PROFILE=director HERMES_TDAI_USER_KEY='sk-mem-...' ~/.hermes/apply-memory-proxy.sh
```

Then restart that profile’s Hermes session so `agent.log` shows
`provider=custom base_url=https://memory-proxy.labgrid.net/hermes/default`.

Replace `x-task-id` with a real Task from the Panel. Missing task fails session
registration and disables memory injection.

Optional: keep `tdai-mcp` on Hermes only for explicit tool writes; injection is
the Proxy path.

## Smoke

1. Start a **new** Hermes turn on the profile that points at Proxy (not a stale Codex session).
2. Confirm auth succeeds (no 401 on Proxy) and `agent.log` shows the Proxy `base_url`.
3. With Agent Loadout bound to a Skill, ask a question only that skill can answer —
   Hub skills do **not** appear in Hermes local `skill list`; injection is context, not the UI list.
4. Cursor/Codex: `tdai_recall` / upsert via MCP still hit Core directly.
