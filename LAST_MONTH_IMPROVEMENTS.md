# T3 Code — March 2026 Improvements Summary

**Period:** March 5 – April 5, 2026 | **Total commits:** 50

---

## Top Improvement Areas

### 1. Server Observability & Tracing (Biggest — ~4,850 lines changed)

The single largest area of work this month. Three PRs introduced a full observability stack:

- **#1697 — Server observability tracing and metrics** (3,571 lines across 43 files): Added OpenTelemetry-based tracing and metrics instrumentation throughout the server. Introduced spans for RPC handling, provider lifecycle, orchestration events, and persistence operations. Included a new `docs/observability.md` (519 lines) documenting the setup. Reworked `turbo.json` build pipeline to support the new telemetry dependencies.
- **#1739 — Proxy browser OTLP traces through the server** (1,010 lines across 13 files): Extended the tracing pipeline to the browser by routing client-side OTLP trace exports through the WebSocket server, avoiding CORS issues and centralizing trace collection. Updated `wsTransport` and RPC client to carry trace context.
- **#1705 — Persist OTLP tracing settings across restarts** (272 lines across 9 files): Added a `serverSettings` module in `@t3tools/shared` so tracing configuration (endpoint, sampling, etc.) survives server restarts. Backed by schema-validated JSON in the project's data directory.

**Why it matters:** Before this work, debugging production sessions required log tailing and guesswork. Now every RPC call, provider turn, and projection pipeline run emits structured spans and metrics that can be viewed in any OTLP-compatible backend (Jaeger, Grafana Tempo, etc.). Browser-side traces are correlated with server-side traces for end-to-end visibility.

---

### 2. Server Performance Optimizations (~980 lines changed)

A focused series of PRs targeting startup time and runtime query efficiency:

- **#1646 — Targeted projection queries** (754 lines): Added database indexes for projection snapshot lookups and rewrote `serverRuntimeStartup` to use targeted queries instead of full-table scans. New migration `019_ProjectionSnapshotLookupIndexes`.
- **#1647 — Avoid thread-wide scans for message projection** (87 lines): Narrowed `ProjectionThreadMessages` to query only the relevant event range rather than replaying the full thread.
- **#1648 — Bootstrap engine from persisted projections** (141 lines): Changed server startup to hydrate the orchestration engine directly from persisted projection state, skipping full event replay.
- **#1746 — Lazy stream accessors for provider runtime events**: Deferred event stream materialization to avoid unnecessary allocations on idle threads.

---

### 3. WebSocket Resilience & Connection Stability (~2,700 lines changed)

Major reliability improvements to the client-server connection layer:

- **#1730 — Disconnect recovery and slow RPC toast UX** (1,836 lines across 20 files): Added automatic reconnection with backoff, session replay on reconnect, and user-facing toast notifications when RPCs are slow or the connection drops.
- **#1701 — Fix WebSocket closing/reopening too eagerly** (861 lines across 12 files): Eliminated unnecessary connection cycling caused by stale state detection. Reworked terminal state store to be connection-aware.
- **#1728 — Return replay retry state from orchestration recovery**: Ensured the orchestration layer can resume mid-stream after a reconnect without losing events.

---

### 4. Effect.fn Migration (16 commits)

A systematic codebase-wide migration of 16 server modules from legacy `Effect.fn` patterns to the current Effect-TS idiom. Touched providers (Claude, Codex), persistence (SQLite, migrations), checkpointing, telemetry, git text generation, and orchestration layers. This is foundational maintenance that keeps the codebase aligned with upstream Effect-TS releases.

---

### 5. UI & UX Fixes

- **#1664** — Stabilized message timeline virtualization (scroll jank fix)
- **#1668** — Normalized sidebar thread state for faster updates
- **#1692** — Fixed scroll-to-bottom button flickering
- **#1700** — Fixed stale send spinner after completed turns
- **#1694** — Split PR creation into granular progress stages
- **#1675** — Scoped git action progress toasts to originating thread
- **#1620** — Added copy-to-clipboard for proposed plan cards

---

### 6. Git & Worktree Improvements

- **#1518** — Moved worktree bootstrap to the server; persisted terminal launch context
- **#1684** — Fixed push with slashed branch names in worktrees
- **#1691** — Paginated git branch listing and search results
- **#1670** — Scoped git query invalidation by `cwd`
- **#1619** — Fixed git remote parsing, PR resolution, and sidebar PR state

---

### 7. IDE & Platform Support

- **#1673** — IntelliJ IDEA open-in launch support
- **#1656** — Trae IDE support for opening current working directory
- **#1201** — Improved Linux desktop identity for packaged builds
- **#1727** — CLI now accepts an optional positional `cwd` argument

---

### 8. Architecture & Infra

- **#929** — Migrated to Effect RPC and layer-based server startup (foundational refactor)
- **#1203** — Fixed plan consumption on new-thread implementation
- **#1749** — Canonicalized PR number references
- **#1747** — Fixed marketing download fallback links
