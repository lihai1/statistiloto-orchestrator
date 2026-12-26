# Statistiloto — Requirements

Derived from [PLAN.md](PLAN.md), [ARCHITECTURE.md](ARCHITECTURE.md),
[API.md](API.md), [runbook.md](runbook.md), and the actual
`docker-compose.yml` implementation (source of truth).

---

## Functional Requirements

### Lottery Analysis

- **FR-1** Generate lottery number combinations from historical-draw patterns
  (tree-based algorithm, frequency-ranked tries, backtracking search).

- **FR-2** Calculate statistics — frequent number pairs/groups over a
  configurable date range. Response includes `total_draws_in_range` (the
  number of historical draws in the requested date window).

- **FR-3** Analyze user-selected numbers against historical winning draws,
  returning frequency groups and match details.

- **FR-3a** Score a user-selected form — absolute pair-heat index vs. the
  random expectation over the archive window (100 = average; descriptive,
  not predictive). Exposed as `POST /api/generate/score` → gRPC `ScoreForm`.

- **FR-4** Generate "lucky" numbers (willBe front-loading via ReGroup).
- **FR-4a** Simulate (backtest) a user's ticket against every historical draw in
  an archive window. Supports systematic forms (6, 8, 10, 12 numbers) where all
  C(N,6) combinations are played per draw. Returns per-draw results (tier hits,
  prize won, ticket cost, real-vs-estimated prize badge) and an aggregated
  summary (total draws, spend, winnings, net, per-tier totals, draws priced with
  real scraped prizes).

- **FR-4b** Latest draw — number, date, winning numbers and strong number of the
  newest draw. Exposed as `GET /api/generate/latest-draw` → gRPC `GetLatestDraw`
  and as the agent tool `get_latest_draw` (all tiers). The UI uses it for the
  default backtest range: the month that ends at that draw.

### User Data

- **FR-5** Save and manage generated/favorite number sets per user account
  (CRUD: create, list, delete). Duplicate detection rejects internal dups and
  exact-set dups within the same category. Sets are shareable (per-set share
  link from the Number Wallet).

- **FR-6** Retrieve the authenticated user's profile (`/api/me`).
- **FR-6a** Persist each user's preferred archive date range
  (`PUT /api/me/archive`) so the same Simulate/Analyze window is restored
  across sessions and devices. Stored in `app.user_profile.archive_from` /
  `archive_to` (Flyway `V2`). `null` means "use the defaults"
  (2004-02-12 / today).

- **FR-6b** Save and manage bookmarked Simulate backtest results per user
  (`/api/user/simulations` CRUD). Each entry stores the original request JSON,
  the aggregated summary JSON, and the full result JSON (Flyway `V6` adds
  `result_json` JSONB) so a saved run can be re-rendered with the same rich
  results view (sparkline, heatmap, tier table, draw history) as the live
  Simulate tab without re-running. Stored in `app.saved_simulations` (Flyway
  `V3` + `V6`), scoped to the user's `user_sub`.

- **FR-6c** Submit user feedback or lottery suggestions (`/api/feedback`).
  Admins list all entries, update status (`new` / `read` / `archived`), and
  delete. Stored in `app.feedback` (Flyway `V4`).

- **FR-6d** Soft-archive account on deletion (`DELETE /api/me`). Sets
  `archived_at` on the user's profile, saved numbers, saved simulations, and
  feedback (Flyway `V5`). The Keycloak account is NOT deleted — on re-login,
  `ensureProfile` reactivates the profile with fresh defaults; old child
  records stay archived. Admins can view archived data via
  `GET /api/admin/archived-users` and `GET /api/admin/archived-users/{sub}`.
  See [ADR-002](ADR-002-account-soft-archive.md).

### AI Agent

- **FR-7** Chat with an AI assistant (SSE streaming) that can call lottery
  tools, retrieve RAG context, and trigger writes with human approval (HITL).
  Per-request LLM override (`config_id`) and language hint (`lang`). Streaming
  is relayed through Redis Streams (`agent:stream:{thread_id}:{run_id}`) when available,
  with an inline SSE fallback. Multi-request detection asks the user to pick
  one operation when a message contains multiple distinct operations (with a
  generate-then-save exemption treated as a single workflow).

- **FR-8** Admin operations: configure LLM at runtime (stored configs CRUD +
  activate/test), toggle free-tier LLM access, trigger scraper, view audit log,
  view token usage, reindex RAG. Agent admin tools (gated by the small-model
  admin-ops guard, keyword-mapped in `app/rag/admin_commands.yaml`): web search
  (`search_web`), DB table listing (`list_db_tables`), and ad-hoc SQL queries
  (`query_db`) for admin diagnostics.

### Authentication

- **FR-9** Users log in via Keycloak (OIDC authorization-code + PKCE).
- **FR-10** Three tiers: Free, Paid, Admin (owner/developer super-user).
- **FR-11** JWTs validated at the edge (Traefik ForwardAuth) and in each
  service (defense-in-depth).

- **FR-11a** Optional social login via Google and Facebook Keycloak identity
  providers. Credentials injected via `.env` (`GOOGLE_CLIENT_ID/SECRET`,
  `FACEBOOK_CLIENT_ID/SECRET`); disabled (buttons appear but non-functional)
  when env vars are empty. Both providers use `trustEmail: false` and the
  `first broker login` flow to prevent account takeover via unverified social
  emails. New social registrations get `USER` role + `/users` + `/unverified`
  groups. See [`auth/README.md`](../auth/README.md) for setup.

- **FR-11b** Keycloak Account Console (`/auth/realms/statistiloto/account/`)
  is restricted to the `ADMIN` realm role via a custom `account-admin-only`
  browser flow (`conditional-user-role` authenticator). Regular `USER`/`PAID`
  accounts cannot reach Keycloak's account-management UI — profile
  self-service is handled by the Angular profile page + Java BFF
  (`/api/user/*`). Account deletion is a soft-archive (FR-6d), not a
  Keycloak hard-delete.

### Data Freshness

- **FR-12** Scheduled scraper refreshes `lottery_results` from the Israeli
  lottery site (pais.co.il) once in the background at every startup, in
  production too, and then on a schedule (default: daily). Only missing draws
  are added. The
  prize scraper also populates the `prize_amounts` JSONB column (per-tier ILS
  prizes per draw) used by Simulate for real per-draw prize data.

- **FR-13** Seed from `lotto.data` on first boot if the table is empty.

---

## Non-Functional Requirements

### Scalability

- **NFR-1** All application services are stateless — any instance can serve
  any request. Horizontal scaling via `docker compose up --scale`.

- **NFR-2** JWT validation is stateless (JWKS, no shared session store).
- **NFR-3** Database connection pooling (HikariCP for Java, pgx pool for Go,
  psycopg pool for Python).

### Security

- **NFR-4** TLS termination at Traefik edge proxy; internal traffic is
  plaintext over the private Docker network.

- **NFR-5** Rate limiting at the edge (per-IP, **per minute**, in
  `proxy/dynamic.yml`): `/auth/*` (100 avg, 200 burst), `/api/*`
  (60 avg, 120 burst), `/lottery/*` (30 avg, 60 burst — middleware defined,
  router not wired by default in dev).

- **NFR-6** No service shares database tables with another; boundaries
  enforced by PostgreSQL schema isolation.

- **NFR-7** No passwords stored in application databases — Keycloak owns
  identity and credentials.

- **NFR-8** Secrets via `.env` (gitignored); `.env.example` contains only
  placeholders.

### Availability

- **NFR-9** Health checks for every service; Compose `depends_on` with
  `condition: service_healthy` ensures correct startup ordering.

- **NFR-10** Services restart automatically (`restart: unless-stopped`).

### Observability

- **NFR-11** Java BFF exposes Actuator health/info/metrics endpoints.
- **NFR-12** Go service exposes `/health` with `draws_loaded` count.
- **NFR-13** Agent exposes `/healthz`.
- **NFR-14** Springdoc OpenAPI / Swagger UI at `/swagger-ui.html`.

### Async Streaming

- **NFR-15** Redis (`redis:7.4-alpine`) provides an ephemeral Redis Streams relay for
  agent SSE streaming (`agent:stream:{thread_id}:{run_id}` channel). `maxmemory 256mb`,
  `allkeys-lru`, `appendonly no` — no persistent application state. Both the
  agent and the Java BFF gate startup on `redis: service_healthy` and degrade
  gracefully to inline SSE when Redis is unavailable.

---

## Service-Level Requirements

### proxy (Traefik v3.2)

- Route `/auth/*` → Keycloak, `/api/*` → Java BFF, `/` → Angular UI,
  `/lottery/*` → Go service (admin/direct, optional).

- TLS termination, JWT ForwardAuth, rate limiting, security headers.
- Config in `proxy/traefik.yml` + `proxy/dynamic.yml`.

### ui (Angular 20 PWA)

- Built from the `ui-fable/` submodule (PrimeNG 20 + keycloak-js 25).
- Standalone components, OnPush change detection, signals.
- Keycloak PKCE auth, JWT interceptor, route guards.
- Talks ONLY to the Java BFF at `/api/*` — never to Go directly.
- PWA: service worker, installable, offline shell.
- Hebrew i18n (Transloco/runtime).

### server (Java Spring Boot 3.5 BFF)

- OAuth2 Resource Server (Keycloak JWKS), audience validation.
- REST API for all UI-facing endpoints.
- gRPC client to Go lottery service for all computation.
- HTTP proxy to Agent service for chat/approve (SSE passthrough).
- Redis Streams (XREAD) relay for agent SSE streaming
  (`AgentClientService`), with inline SSE fallback.

- Owns `app` schema (Flyway): `user_profile`, `saved_numbers`,
  `saved_simulations` (V3), `feedback` (V4), `archived_at` columns (V5).

- Port 8082.

### lottery (Go 1.25)

- gRPC + gRPC-Gateway (REST).
- Tree-based LotteryArray algorithm (ported from Java, behavior preserved).
- Simulate RPC — backtests a ticket against historical draws, using scraped
  per-draw `prize_amounts` when available (falls back to defaults or
  user-supplied overrides).

- Stateless beyond `lottery_results` table.
- Keycloak JWT validation (defense-in-depth, RS256/JWKS). Issuer validation
  disabled in the orchestrator (`KEYCLOAK_ISSUER=""`) — signature and audience
  (`statistiloto-ui`) are still validated. The ngrok override sets
  `KEYCLOAK_ISSUER` to the public tunnel URL to restore issuer validation.
- Scheduled scraper + seeder (draws + prize amounts).
- Owns `lottery` schema (Liquibase).
- Ports 8080 (REST gateway), 9090 (gRPC).

### agent (Python LangGraph)

- FastAPI with SSE streaming.
- Supervisor graph → 3 workers (nl_assistant, analyst, admin_ops).
- Multi-request detection: splits on EN/HE conjunctions and asks the user to
  pick one operation when >1 is detected (generate-then-save exempted).

- RAG with pgvector (role-scoped, per-tenant).
- HITL on write tools (save_numbers, trigger_scraper, edit_file).
- Free-tier LLM toggle (admin-controlled via `/api/agent/free-llm`) — when
  disabled, free-tier users get a canned response instead of an LLM call.

- Per-request LLM override (`config_id` on `/chat`) for admin testing.
- Admin-ops guard: small-model keyword→tool mappings
  (`app/rag/admin_commands.yaml`) for `search_web`, `list_db_tables`,
  `query_db`, `read_token_usage`, `query_audit_log`, `trigger_scraper`.

- Redis publisher for `/chat/stream` progress events
  (`app/redis_client.py`); inline SSE fallback when Redis is unavailable.

- Tool error propagation via `ToolError` for clean exception typing.
- Token metering (agent.token_usage).
- Chat sessions indexed in `agent.chat_sessions` (tier-based retention:
  free=1, paid=15, admin=unlimited). Sessions can be soft-archived
  (`POST /sessions/archive` sets `archived_at`, deletes checkpointer state);
  admins view archived sessions via `GET /sessions/archived`.

- gRPC to Go lottery, HTTP to Java BFF.
- Owns `agent` schema (pgvector).
- Port 8000.

### auth (Keycloak 25)

- OIDC issuer, JWT issuance (RS256).
- Realm `statistiloto` with clients: `statistiloto-ui` (public, PKCE),
  `statistiloto-server` (confidential), `account` (public, admin-only via
  custom `account-admin-only` browser flow).

- Roles: USER, PAID, ADMIN.
- Passwords: at least 8 characters (realm `passwordPolicy`).
- Groups: `/users`, `/admins`, `/paid`, `/unverified`.
  `defaultGroups: ["/users", "/unverified"]` — new registrations (password and
  social) start in both; remove from `/unverified` after email verification or
  admin approval.

- Identity providers: Google and Facebook (optional, env-driven). Both use
  `trustEmail: false` and the `first broker login` flow.

- Custom login theme `statistiloto` (mounted from `auth/themes/`), extending
  `keycloak.v2` with Statistiloto design tokens, Hebrew/RTL, and social
  buttons. See [`auth/README.md`](../auth/README.md).

- Owns `keycloak` schema.
- Port 8080 (internal).

### db (PostgreSQL 16 + pgvector)

- Single instance, four logical schemas: `keycloak`, `app`, `lottery`, `agent`.
- Init scripts create schemas + grants on first boot.
- Seed mount for `lotto.data`.
- pgvector extension for agent embeddings.

### ollama (Ollama 0.32.5)

- Local LLM inference. Dev profile: serial (1 parallel request, up to 2 loaded
  models, queue 64). Prod override tightens to 1 loaded model and queue 16.

- Default model used by the agent: `dicta-instruct-1.7b`
  (`OLLAMA_MODEL` in `docker-compose.yml`); configurable at runtime by admin
  via `/api/agent/llm-config`.

- Used by the agent service in development.
- Port 11434 (internal).

### redis (Redis 7.4)

- Ephemeral Redis Streams relay for agent SSE streaming
  (`agent:stream:{thread_id}:{run_id}` channel). No persistent application state.

- `maxmemory 256mb`, `maxmemory-policy allkeys-lru`, `appendonly no`.
- Shared by the Java BFF (subscriber, via Lettuce) and the Python agent
  (publisher, via `redis.asyncio`). Both gate startup on `redis: service_healthy`
  and degrade to inline SSE when unavailable.

- Prod override adds `restart: always` and resource limits (1 CPU / 512M).
- Port 6379 (internal).

---

## Infrastructure Requirements

### Networking

- Private Docker bridge network `statistiloto-net`.
- Only Traefik exposes external ports (80/443).
- All inter-service communication over the private network.

### Database

- pgvector image (`pgvector/pgvector:pg16`) for embedding support.
- Schema bootstrap via `db/init-schemas.sh` + `db/init.sql`.
- Agent schema via `agent/db/init-agent.sql`.
- `app` schema tables (`user_profile`, `saved_numbers`, `saved_simulations`,
  `feedback`) are Flyway-managed inside the `server` submodule (V1–V6).
  V5 adds `archived_at` columns for soft-archive on account deletion.

- Persistent volume `postgres_data`.

### Redis

- `redis:7.4-alpine` official image; no persistent volume (ephemeral stream relay).
- `REDIS_URL=redis://redis:6379` wired into both `server` and `agent`.

### TLS

- Self-signed certs for local dev via `proxy/generate-cert.sh`.
- Production: Let's Encrypt or external cert manager.

---

## Constraints

- **Israeli lottery** — data format and source site (pais.co.il) are specific
  to the Israeli lottery.

- **Hebrew UI** — primary language is Hebrew; i18n must preserve Hebrew strings
  and support RTL.

- **Git submodules** — all application code lives in separate repos, linked via
  submodules. Clone with `--recurse-submodules`.

- **Shared proto** — `proto/lottery.proto` is the single source of truth for
  Java↔Go↔Python contracts. No duplicated protobuf definitions. `make proto`
  regenerates Go + Java + Python stubs (each via a standalone container).

- **Algorithm preservation** — the core lottery-tree algorithm behavior must
  not change unless explicitly required.
