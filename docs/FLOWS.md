# Statistiloto — Flow Documentation

Mermaid diagrams for the main user flows from the orchestrator perspective.

---

## 1. Full Request Flow (Generate Form)

```mermaid
sequenceDiagram
    participant U as Browser / PWA
    participant P as Traefik
    participant J as Java BFF
    participant G as Go Lottery Service
    participant DB as PostgreSQL

    U->>P: POST /api/generate/form (Bearer JWT)
    P->>P: Rate limit check
    P->>J: ForwardAuth → /api/auth/verify (JWT)
    J->>J: Validate JWT vs Keycloak JWKS
    J-->>P: 200 OK (token valid)
    P->>J: Forward request to /api/generate/form
    J->>J: Extract user sub from JWT
    J->>G: gRPC GenerateForm(request)
    G->>DB: SELECT * FROM lottery.lottery_results WHERE date_range
    DB-->>G: Historical draws
    G->>G: LoadArchive → LotteryArray → GenerateNewCombinations
    G-->>J: GenerateFormResponse (forms)
    J-->>P: JSON response
    P-->>U: 200 OK { forms: [[...]] }
```

---

## 2. Authentication Flow

```mermaid
sequenceDiagram
    participant U as Browser / PWA
    participant P as Traefik
    participant KC as Keycloak
    participant J as Java BFF
    participant G as Go Service

    U->>P: Click "Login"
    P->>KC: Redirect to /auth/realms/statistiloto/protocol/openid-connect/auth
    KC->>U: Login page (PKCE challenge)
    U->>KC: Submit credentials
    KC->>KC: Validate → issue RS256 JWT (access + refresh)
    KC-->>U: Redirect back with authorization code
    U->>KC: Exchange code for tokens (PKCE verifier)
    KC-->>U: access_token + refresh_token

    Note over U: JWT stored in memory / sessionStorage

    U->>P: GET /api/me (Bearer access_token)
    P->>J: ForwardAuth → verify JWT
    J->>KC: Fetch JWKS (cached 15 min)
    J->>J: Verify signature + audience + expiry
    J-->>P: 200 OK
    P->>J: Forward to /api/me
    J-->>U: { sub, email, roles }

    Note over J,G: Every service validates JWT independently (defense-in-depth)
```

---

## 2a. Social Login Flow (Google / Facebook)

Optional identity providers configured in the Keycloak realm. Credentials are
injected via `.env` (`GOOGLE_CLIENT_ID/SECRET`, `FACEBOOK_CLIENT_ID/SECRET`).
If the env vars are empty, the provider buttons appear on the login page but
produce an error when clicked. Both providers use `trustEmail: false` and the
built-in `first broker login` flow.

```mermaid
sequenceDiagram
    participant U as Browser / PWA
    participant KC as Keycloak
    participant IDP as Google / Facebook
    participant J as Java BFF
    participant G as Go Service

    U->>KC: Click "Sign in with Google" (or Facebook)
    KC->>IDP: OAuth redirect (clientId from env)
    IDP->>U: Provider login + consent
    U->>IDP: Authenticate
    IDP-->>KC: Authorization code callback
    KC->>IDP: Exchange code for user info
    IDP-->>KC: Email + profile

    alt Email matches existing account
        KC->>U: Prompt for existing password (first broker login flow)
        U->>KC: Confirm password
        KC->>KC: Link social identity to existing account
    else No matching email
        KC->>KC: Create new account (USER role, /users + /unverified groups)
    end

    KC-->>U: Issue RS256 JWT (same as password login)
    U->>J: API call with Bearer JWT
    Note over J,G: Same JWT validation path as password login
```

---

## 3. Agent Chat Flow

```mermaid
sequenceDiagram
    participant U as Browser / PWA
    participant P as Traefik
    participant J as Java BFF
    participant A as Agent Service
    participant R as Redis
    participant LLM as Ollama LLM
    participant G as Go Service
    participant DB as PostgreSQL (agent schema)

    U->>P: POST /api/agent/chat/stream { session_id, message }
    P->>J: ForwardAuth + forward
    J->>A: POST /chat/stream Accept: application/json (JWT propagated)
    A->>A: Validate JWT, extract tier + sub, enforce budget
    A->>A: Multi-request check (ask user to pick one if over 1 op)
    A->>A: Supervisor routes by intent + tier
    A-->>J: { thread_id, channel: "agent:stream:{thread_id}:{run_id}" }
    A->>A: Run graph as asyncio task (astream)
    J->>R: XREAD BLOCK from 0-0 on agent:stream:{tid} (replayable)
    A->>DB: RAG query (pgvector, role-scoped)
    DB-->>A: Relevant context
    A->>LLM: Generate response (streaming)
    LLM-->>A: Token stream

    loop each graph node
        A->>R: XADD agent:stream:{tid} { event: "progress", node, label }
        R-->>J: XREAD result
        J-->>U: SSE: event=progress
    end
    loop during LLM generation
        A->>R: XADD { event: "token", delta }
        R-->>J: XREAD result
        J-->>U: SSE: event=token
    end
    Note over A,J: heartbeat event every ~10s keeps idle watchdog fed

    alt Write tool needed (save_numbers / trigger_scraper / edit_file)
        A->>A: interrupt() — HITL pause
        A->>R: XADD { event: "paused", thread_id, action: { tool, args, prompt } }
        R-->>J: XREAD result
        J-->>U: SSE: event=paused (action card shown)
        U->>P: POST /api/agent/approve/stream { session_id, approved, edited }
        P->>J: Forward
        J->>A: POST /approve/stream
        A->>A: Command(resume=approved)
        A->>G: gRPC tool call (if lottery tool)
        A->>J: HTTP tool call (if save_numbers)
        A->>R: XADD { event: "progress"/"token", ... }
        R-->>J: XREAD result
        J-->>U: SSE: events until done
    end

    A->>R: XADD { event: "done", response, thread_id }
    R-->>J: XREAD result
    J-->>U: SSE: event=done (stream complete)
```

> Events are appended to the Redis Stream `agent:stream:{thread_id}:{run_id}`
> (`XADD MAXLEN ~2000`, `EXPIRE 3600`) and read by the BFF with `XREAD` from
> `0-0`, so events published before the relay starts are replayed rather than
> lost. Exactly one terminal event (`done`/`error`/`paused`) is emitted per
> run; the BFF adds an idle watchdog that emits a terminal `error` when no
> event (including heartbeats) arrives in time.
>
> When Redis is unavailable, both the agent and the BFF fall back to inline
> SSE: the BFF reads the agent's `/chat/stream` SSE stream directly and
> re-emits events. A JSON-mode (`Accept: application/json`) stream request
> without Redis returns 503 before any graph work. The non-streaming
> `POST /api/agent/chat` remains as a compatibility/fallback endpoint that
> returns the final JSON synchronously, and `POST /api/agent/approve` remains
> for non-streaming approval.

---

## 4. Service Startup & Dependency Flow

```mermaid
flowchart TD
    DB[(PostgreSQL<br/>pgvector:pg16)]
    AUTH[Keycloak 25]
    LOTTERY[Go Lottery Service]
    AGENT[Python Agent]
    OLLAMA[Ollama LLM]
    SERVER[Java BFF]
    UI[Angular PWA]
    PROXY[Traefik]
    REDIS[(Redis 7.4)]

    DB -->|healthy| AUTH
    DB -->|healthy| LOTTERY
    DB -->|healthy| AGENT
    AUTH -->|healthy| AGENT
    LOTTERY -->|healthy| AGENT
    REDIS -->|healthy| AGENT
    DB -->|healthy| SERVER
    AUTH -->|healthy| SERVER
    LOTTERY -->|healthy| SERVER
    AGENT -->|healthy| SERVER
    REDIS -->|healthy| SERVER
    OLLAMA -.->|"runtime only (no startup dep)"| AGENT

    UI -->|started| PROXY

    style DB fill:#336791,color:#fff
    style AUTH fill:#e87431,color:#fff
    style PROXY fill:#24a1c1,color:#fff
    style REDIS fill:#d82c20,color:#fff
```

Startup ordering enforced by Compose `depends_on` with `condition: service_healthy`:

1. **db** — PostgreSQL starts first, runs init scripts (schemas + grants)
2. **redis** — Redis starts early (no deps); both agent and server gate on it
3. **auth** — Keycloak waits for db healthy, imports realm
4. **lottery** — Go service waits for db healthy, runs Liquibase, runs the scraper once in the background and starts its schedule
5. **agent** — Python agent waits for db, auth, lottery, and redis healthy
6. **ollama** — Independent; no `depends_on`. The agent calls it at runtime
   (LLM inference), so it must be up before the first chat request, but Compose
   does not gate agent startup on it.
7. **server** — Java BFF waits for db, auth, lottery, agent, and redis all healthy
8. **ui** — Independent (static files)
9. **proxy** — Traefik depends only on `ui` (started, not healthy). It can
   start early and routes to backends as they come online — a hard `depends_on`
   on the auth→agent→server health chain would block proxy startup for 120s+.

---

## 5. Scraper Flow (Data Freshness)

```mermaid
sequenceDiagram
    participant CRON as Cron Scheduler
    participant G as Go Lottery Service
    participant WEB as Israeli Lottery Site<br/>(pais.co.il)
    participant DB as PostgreSQL (lottery schema)

    Note over G: Also runs once in the background at every startup
    CRON->>G: Trigger scraper (default: 0 3 * * *)
    G->>WEB: HTTP GET — fetch latest draws
    WEB-->>G: HTML / JSON draw data
    G->>G: Parse draws (numbers, strong, date, draw_number)
    G->>DB: InsertNewDraws — INSERT ... ON CONFLICT DO NOTHING
    DB-->>G: New rows only + affected date range (minDate, maxDate)
    G->>G: InvalidateRange(minDate, maxDate) — evict cached archive windows overlapping the range

    alt First boot (table empty)
        G->>G: Read /seed/lotto.data
        G->>DB: Bulk INSERT historical draws
    end

    alt Prize backfill (best-effort, non-fatal)
        loop Until empty / error / 2000-per-run cap
            G->>DB: GetDrawsWithoutPrizeRefs(50) — only draws pais can serve (draw_number >= 2982, draw_date >= 2018-01-30)
            DB-->>G: Draw refs missing prize data
            G->>WEB: HTTP GET per-draw prize page
            WEB-->>G: HTML prize table
            G->>DB: UpdatePrizeAmounts(drawNumber, amounts)
            DB-->>G: Affected draw date
            G->>G: InvalidateRange(affected dates)
        end
    end

    alt Scraper fails (site down / changed)
        G->>G: Log error, keep existing data
        Note over G: lotto.data seed remains as fallback
    end
```

---

## 6. Simulate (Backtest) Flow

```mermaid
sequenceDiagram
    participant U as Browser / PWA
    participant P as Traefik
    participant J as Java BFF
    participant G as Go Lottery Service
    participant DB as PostgreSQL (lottery schema)

    U->>P: POST /api/generate/simulate { form, strong, from, to, ticketCost, prizeAmounts }
    P->>J: ForwardAuth + forward
    J->>J: Validate JWT, extract user_sub
    J->>G: gRPC Simulate(SimulateRequest)
    G->>DB: SELECT * FROM lottery.lottery_results WHERE date_range (union of archive_window + simulate_window)
    DB-->>G: Historical draws (incl. prize_amounts)
    G->>G: Filter loaded draws to simulate_window for backtest
    G->>G: For each draw: enumerate C(N,6) combinations, score tier hits
    G->>G: Use draw.prize_amounts when present (used_real_prizes=true), else defaults/overrides
    G-->>J: SimulateResponse { draws[], summary }
    J-->>P: JSON response
    P-->>U: 200 OK { draws, summary }
```

> For systematic forms (8/10/12 numbers), every C(N,6) combination is played per
> draw, so a single draw can hit multiple prize tiers. `summary.drawsWithRealPrizes`
> counts draws priced from scraped per-draw data vs. defaults/overrides.

---

## 7. Saved Numbers CRUD Flow

```mermaid
sequenceDiagram
    participant U as Browser / PWA
    participant P as Traefik
    participant J as Java BFF
    participant DB as PostgreSQL (app schema)

    U->>P: POST /api/user/numbers { category, numbers, willBe, dateFrom, dateTo }
    P->>J: ForwardAuth + forward
    J->>J: Validate JWT, extract user_sub
    J->>DB: INSERT INTO app.saved_numbers (user_sub, ...)
    DB-->>J: Row created
    J-->>U: 201 Created { id, ... }

    U->>P: GET /api/user/numbers
    P->>J: Forward
    J->>DB: SELECT * FROM app.saved_numbers WHERE user_sub = ?
    DB-->>J: Rows
    J-->>U: 200 OK [ { id, category, numbers, ... } ]

    U->>P: DELETE /api/user/numbers/{id}
    P->>J: Forward
    J->>DB: DELETE FROM app.saved_numbers WHERE id = ? AND user_sub = ?
    DB-->>J: Row deleted
    J-->>U: 204 No Content
```

---

## 8. Feedback Submission & Admin Management Flow

```mermaid
sequenceDiagram
    participant U as Browser / PWA
    participant P as Traefik
    participant J as Java BFF
    participant DB as PostgreSQL (app schema)

    U->>P: POST /api/feedback { type, message, page, language, tier, extra }
    P->>J: ForwardAuth + forward
    J->>J: Validate JWT, extract user_sub
    J->>DB: INSERT INTO app.feedback (user_sub, type, message, ...) VALUES (...)
    DB-->>J: Row created (status=new)
    J-->>U: 201 Created { id, status: "new", ... }

    Note over U,J: Admin views feedback in the admin Feedback viewer
    U->>P: GET /api/feedback (ADMIN)
    P->>J: ForwardAuth (ADMIN role)
    J->>DB: SELECT * FROM app.feedback ORDER BY status, created_at DESC
    DB-->>J: Rows
    J-->>U: 200 OK [ { id, userSub, type, status, message, ... } ]

    U->>P: PUT /api/feedback/{id}/status?status=read (ADMIN)
    P->>J: Forward
    J->>DB: UPDATE app.feedback SET status = ? WHERE id = ?
    DB-->>J: Row updated
    J-->>U: 200 OK { id, status: "read", ... }

    U->>P: DELETE /api/feedback/{id} (ADMIN)
    P->>J: Forward
    J->>DB: DELETE FROM app.feedback WHERE id = ?
    DB-->>J: Row deleted
    J-->>U: 204 No Content
```

---

## 9. Saved Simulations Flow

```mermaid
sequenceDiagram
    participant U as Browser / PWA
    participant P as Traefik
    participant J as Java BFF
    participant DB as PostgreSQL (app schema)

    Note over U: After running Simulate, user bookmarks the result
    U->>P: POST /api/user/simulations { requestJson, summaryJson }
    P->>J: ForwardAuth + forward
    J->>J: Validate JWT, extract user_sub
    J->>DB: INSERT INTO app.saved_simulations (user_sub, request_json, summary_json) VALUES (...)
    DB-->>J: Row created
    J-->>U: 201 Created { id, requestJson, summaryJson, createdAt }

    U->>P: GET /api/user/simulations
    P->>J: Forward
    J->>DB: SELECT * FROM app.saved_simulations WHERE user_sub = ? ORDER BY created_at DESC
    DB-->>J: Rows
    J-->>U: 200 OK [ { id, requestJson, summaryJson, createdAt } ]

    Note over U: User restores a saved run in the Simulate tab (no re-run)

    U->>P: DELETE /api/user/simulations/{id}
    P->>J: Forward
    J->>DB: DELETE FROM app.saved_simulations WHERE id = ? AND user_sub = ?
    DB-->>J: Row deleted
    J-->>U: 204 No Content
```
