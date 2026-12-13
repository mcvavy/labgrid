# Thin overlay: add POST /v3/scenario/upsert on latest stable Memory Core.
# Base: agentmemory/memory-core:1.0.4 (product v2.0.4; not latest floating).
FROM agentmemory/memory-core:1.0.4@sha256:5a1bb13b2bfc242fdf43b4cd470f97f7ab03fc7a42babed9161d7de46f332487

LABEL org.opencontainers.image.title="tdai-memory-core-scenario-upsert"
LABEL org.opencontainers.image.description="Thin overlay of agentmemory/memory-core:1.0.4 adding POST /v3/scenario/upsert"
LABEL org.opencontainers.image.source="https://github.com/TencentCloud/TencentDB-Agent-Memory"
LABEL tdai.overlay.base_image="agentmemory/memory-core:1.0.4"
LABEL tdai.overlay.base_digest="sha256:5a1bb13b2bfc242fdf43b4cd470f97f7ab03fc7a42babed9161d7de46f332487"
LABEL tdai.overlay.purpose="scenario-upsert"
LABEL tdai.overlay.revision="20261213"
LABEL tdai.overlay.files="src/gateway/v2-router.ts,src/gateway/v2-schemas.ts"

# Image runs TypeScript via tsx from /app/src/gateway/server.ts
COPY patched/v2-router.ts /app/src/gateway/v2-router.ts
COPY patched/v2-schemas.ts /app/src/gateway/v2-schemas.ts
