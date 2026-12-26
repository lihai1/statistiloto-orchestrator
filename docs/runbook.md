# Statistiloto-New — Runbook

## Quick Start

```bash
# 1. Configure environment
cp .env.example .env
# Edit .env — set POSTGRES_PASSWORD, KEYCLOAK_ADMIN_PASSWORD, etc.

# 2. (Prod/HTTPS only) Generate local TLS certs.
#    The dev stack is HTTP-only on :80; certs are only loaded by the prod override.
cd proxy && ./generate-cert.sh && cd ..

# 3. Build and start the full stack
make up          # or: docker compose up -d --build

# 4. Check health
make ps          # or: docker compose ps
make wait        # wait until every service is healthy
docker compose logs -f
```

> The Makefile wraps the common compose commands (`make up`, `make ps`,
> `make wait`, `make logs-<svc>`, `make db-shell`, `make db-backup`, etc.).
> See `make help` or `AGENTS.md` for the full target list.

## Service Endpoints (local dev — HTTP)

| URL                                | Service       |
|------------------------------------|---------------|
| <http://localhost/>                | Angular UI    |
| <http://localhost/auth/>           | Keycloak admin|
| <http://localhost/api/...>         | Java BFF      |
| <http://localhost/swagger-ui.html> | Java OpenAPI  |

> The dev stack (`docker-compose.yml`) is HTTP on :80. For HTTPS, run the
> production override (`make up-prod`) which enables Traefik TLS on :443 —
> then open **<https://localhost/>** and accept the self-signed cert.
>
> **Public tunnel (ngrok):** to expose the dev stack over a public HTTPS URL,
> bring the stack up with the ngrok override:
>
> ```bash
> make up-ngrok   # or: docker compose -f docker-compose.yml -f docker-compose.ngrok.yml up -d --build
> ```
>
> `make up-ngrok` auto-starts `ngrok http 80` on the host if no tunnel is
> running (log at `/tmp/ngrok.log`), reads the public tunnel URL from the ngrok
> API (`http://localhost:4040/api/tunnels`), and rewrites `KEYCLOAK_ISSUER` in
> `docker-compose.ngrok.yml` so the Go lottery service's issuer validation
> matches the actual public host. The override also clears `KC_HOSTNAME` and
> sets `KC_PROXY_HEADERS=xforwarded` so Keycloak derives its issuer/redirect
> host dynamically from the public ngrok host (via Traefik's `X-Forwarded-*`
> headers). The dev realm allows `http://*/*` and `https://*/*` redirect URIs,
> so no realm edit is needed. A manually started tunnel is detected and reused.

## Keycloak

- Admin console: `http://localhost/auth/admin` (dev) / `https://localhost/auth/admin` (prod)
- Credentials: from `.env` (`KEYCLOAK_ADMIN` / `KEYCLOAK_ADMIN_PASSWORD`)
- Realm `statistiloto` is imported on first boot from `auth/realm-statistiloto.dev.json` (dev) or `auth/realm-statistiloto.prod.json` (prod)
- Test users (defined in the realm import — change passwords in production):
  - `admin@statistiloto.local` / `admin-password-change-me` — USER, ADMIN
  - `user@statistiloto.local`  / `user-password-change-me`  — USER (free)
  - `paid@statistiloto.local`  / `paid-password-change-me`  — USER, PAID
- **Social login** (Google + Facebook): set `GOOGLE_CLIENT_ID/SECRET` and
  `FACEBOOK_CLIENT_ID/SECRET` in `.env` to enable. Leave empty to disable
  (buttons appear but won't work). Restart auth after changing: `make restart-auth`.
- **Custom login theme** (`statistiloto`): mounted from `auth/themes/` as a
  volume — edit CSS and restart auth, no rebuild needed. See
  [`auth/README.md`](../auth/README.md) for full theme and social login docs.
- **Realm re-import**: Keycloak's `--import-realm` only imports if the realm
  does not already exist in the DB. To apply realm JSON changes to an existing
  deployment, use `make clean-volumes` (destructive) or apply via the admin
  UI / `kcadm.sh` and re-export.

## Database

```bash
# Connect to Postgres
make db-shell     # or: docker compose exec db psql -U statistiloto -d statistiloto

# Inspect schemas
\dn
\dt keycloak.*
\dt app.*
\dt lottery.*
\dt agent.*
```

> The `app` schema is Flyway-managed inside the `server` submodule. On server
> boot, Flyway applies `V1`–`V4`: `user_profile`, `saved_numbers`,
> `saved_simulations` (V3), `feedback` (V4). `db/init-schemas.sh` only creates
> the schema, not these tables.

## Redis

```bash
# Connect to Redis
docker compose exec redis redis-cli
# Check health
docker compose exec redis redis-cli ping     # PONG
# Inspect active stream keys (one per run: agent:stream:{thread_id}:{run_id})
docker compose exec redis redis-cli --scan --pattern "agent:stream:*"
# Replay a run's events
docker compose exec redis redis-cli XRANGE "<key>" - +
# Check memory usage
docker compose exec redis redis-cli INFO memory | grep used_memory_human
```

- Redis is an ephemeral Redis Streams relay for agent SSE streaming
  (`agent:stream:{thread_id}:{run_id}`); it holds no persistent application state.
- Both `server` and `agent` gate startup on `redis: service_healthy`. If Redis
  is down, both services still start and fall back to inline SSE for
  `/api/agent/chat/stream` (the BFF reads the agent's SSE stream directly).
- `maxmemory 256mb` with `volatile-lru` eviction — stream keys carry a 1h
  TTL, so only TTL-marked keys are evictable; streams are short-lived anyway.

## Running Tests

The Makefile wraps each service's test command (`make test-go`, `make test-java`,
`make test-ui`, `make test-agent`, `make test` for all).

### Go service

```bash
make test-go   # or: docker compose exec lottery go test ./...
```

### Java BFF

```bash
make test-java   # or: docker compose exec server ./gradlew test
```

### Angular UI

```bash
make test-ui   # or: docker compose exec ui npm test -- --watch=false
```

### Agent

```bash
make test-agent   # or: docker compose exec agent make test
```

## Scaling

```bash
# Scale stateless services (server + lottery)
make scale                 # server=2 lottery=2
make scale-server N=3      # one service to N
# or: docker compose up --scale server=2 --scale lottery=2
```

## Running without an NVIDIA GPU

The bundled `ollama` container needs the NVIDIA runtime, so on a Mac, for
example, `make up` fails unless `.env` turns it off with `OLLAMA_REPLICAS=0`.
The agent then needs another LLM: the section "Claude instead of the bundled
ollama" in `.env.example` lists the variables. Document search still needs an
ollama server for embeddings, such as one running on the host.

## Troubleshooting

### `column "prize_amounts" does not exist`

`db/init.sql` runs only on a fresh volume. Add the column to an older database
with `make db-shell`:

```sql
ALTER TABLE lottery.lottery_results ADD COLUMN IF NOT EXISTS prize_amounts JSONB;
```

### Keycloak realm not imported

- Ensure `auth/realm-statistiloto.dev.json` (dev) or `auth/realm-statistiloto.prod.json` (prod) is mounted.
- Check `docker compose logs auth`.

### JWT validation fails

- Verify `KEYCLOAK_ISSUER` matches the realm URL reachable from the service.
- Inside Docker, services use `http://auth:8080/auth/realms/statistiloto`
  (note the `/auth` context path from `--http-relative-path=/auth`).
- The browser uses `http://localhost/auth/realms/statistiloto` (dev, through
  Traefik) or `https://localhost/auth/realms/statistiloto` (prod).

### 429 Too Many Requests

- Traefik rate limiting is active. Reduce request frequency.
- Adjust limits in `proxy/dynamic.yml` (per-minute averages/bursts).

### Agent SSE stream stalls / Redis relay issues

- If `/api/agent/chat/stream` returns no events, check Redis health
  (`docker compose exec redis redis-cli ping`). Both the agent and BFF fall
  back to inline SSE when Redis is unavailable, so a stream still works but
  may be slower to start.
- The BFF's Redis relay has a 300s idle watchdog — if no event arrives in 300s
  the stream completes with an `error` event. Long-running LLM token streams
  on small local models are expected; the watchdog only fires on true stalls.
- The agent publishes events with the JSON field `event` (not `type`); the BFF
  reads `event.get("event")` and uses it as the SSE event name. If you change
  one side, update the other (`AgentClientService` / `app/main.py`).

### Proto changes

When modifying `proto/lottery.proto` (the single source of truth for the
Java↔Go contract, also consumed by the agent):

1. `make proto-go`     — regenerate Go stubs in `lottery-stats-server/pkg/gen/`
   (dedicated `Dockerfile.proto` builder image).
2. `make proto-java`   — regenerate Java stubs in `server/build/generated/`
   (`gradle generateProto` in a `gradle:8.10.2-jdk21` container).
3. `make proto-python` — regenerate Python stubs in `agent/app/gen/`
   (agent runtime image with `grpc_tools`).
4. Update all three implementations (`server`, `lottery-stats-server`, `agent`).
5. `make test-go && make test-java && make test-agent`.

> `make proto` runs steps 1–3 together. Each step uses a standalone container
> (no need for the full stack to be running). Do not duplicate protobuf DTO
> definitions in any service.

## Backup & Recovery

```bash
# Backup the database
make db-backup                       # writes backup.sql
# or: docker compose exec db pg_dump -U statistiloto statistiloto > backup.sql

# Restore
make db-restore FILE=backup.sql
# or: cat backup.sql | docker compose exec -T db psql -U statistiloto statistiloto
```
