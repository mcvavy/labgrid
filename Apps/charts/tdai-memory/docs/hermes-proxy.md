# Hermes → Memory Proxy (Labgrid)

Primary Tencent path for **Hermes on GMKtec**: LLM traffic goes through Memory Proxy
so skills / knowledge / L2–L3 memory inject automatically. **Cursor / Codex stay on
`tdai-mcp` → Core** (`https://memory.labgrid.net`).

## Prerequisites

1. Proxy healthy: `https://memory-proxy.labgrid.net/health`
2. Hub Panel: https://memory-hub.labgrid.net — Team, Agent, **Task** (required), Skills loadout
3. Hub **user_key** (`sk-mem-…`) for the Hermes operator (API Key page). Do **not** use
   the Core gateway Bearer (`tdai-gateway-api-key`) as Hermes `api_key`.

## `~/.hermes/config.yaml` (agentbox)

```yaml
model:
  provider: custom
  base_url: https://memory-proxy.labgrid.net/hermes/default
  api_key: <Hub user_key sk-mem-...>
  extra_headers:
    x-team-id: team-ycmv3vdtyr
    x-agent-id: agt-ycm46tmn2k
    x-task-id: <task_id from Hub Task Management>
    x-conversation-id: <stable session id, e.g. hermes-labgrid-1>
```

Replace `x-task-id` with a real Task from the Panel. Missing task fails session
registration and disables memory injection.

Optional: keep `tdai-mcp` on Hermes only for explicit tool writes; injection is
the Proxy path.

## Smoke

1. Start a Hermes turn with the config above.
2. Confirm auth succeeds (no 401 on Proxy).
3. With Agent Loadout bound to a Skill, the skill text appears in injected context.
4. Cursor/Codex: `tdai_recall` / upsert via MCP still hit Core directly.
