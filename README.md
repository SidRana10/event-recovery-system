# Event Recovery System

This project is a distributed workflow event recovery system. It ingests events belonging to multi-step workflows, routes them through Redis Streams to a pool of workers, automatically retries failures with exponential backoff and jitter, dead-letters exhausted events, and lets operators replay any failed event with a single click — all observable through a live React dashboard with built-in AI-powered incident analysis.

The project models a real-world concern in distributed systems: **what happens after a worker crashes, a downstream service goes down, or a message gets lost?** ReplayForge answers that with at-least-once delivery, idempotent processing, orphan reclaim via `XAUTOCLAIM`, and a full dead-letter queue with one-click replay.

---

## Screenshots

**System Overview Dashboard**
![Dashboard](docs/screenshots/dashboard.png)

**Workflow Timeline & AI Summary**
![Workflow Detail](docs/screenshots/workflow-timeline-expanded.png)

**Dead Letter Queue with Replay**
![Dead Letters](docs/screenshots/dead-letters.png)

---

## How It Works

A typical flow through the system:

```
Producer (HTTP POST /api/events)
        │
        ▼
  FastAPI Control Plane
  ┌─────────────────────────────────────────────┐
  │  Idempotency check (application + key)      │
  │  Persists Event to PostgreSQL               │
  │  Publishes event_id to Redis Stream         │
  └─────────────────┬───────────────────────────┘
                    │ Redis XREADGROUP
                    ▼
         Go Workers (replicas: 2+)
  ┌─────────────────────────────────────────────┐
  │  Claims message from consumer group         │
  │  Processes event                            │
  │  ┌── Success → marks succeeded + XACK      │
  │  └── Failure → increments attempt_count    │
  │       ├── Under max_attempts               │
  │       │     → schedules retry with backoff │
  │       └── At max_attempts                  │
  │             → writes to dead_letters table │
  │             → publishes to DLQ stream      │
  └─────────────────────────────────────────────┘
                    │
       Recovery Janitor (every 5s)
       XAUTOCLAIM orphaned PEL entries
       from crashed/stale consumers
                    │
                    ▼
        React Dashboard (polling)
  ┌─────────────────────────────────────────────┐
  │  Live metrics, service health, activity feed│
  │  Workflow timeline per workflow_id          │
  │  Dead Letter Queue + one-click Replay       │
  │  Worker health & heartbeat status           │
  │  AI anomaly detection + root-cause analysis │
  └─────────────────────────────────────────────┘
```

---

## Key Features

**Reliable delivery**
- At-least-once delivery via Redis Streams consumer groups (`XREADGROUP` / `XACK`)
- Exponential backoff with jitter (0s → 10s → 30s → 60s across 4 attempts)
- Orphan recovery via `XAUTOCLAIM` — messages held in the Pending Entries List (PEL) by a crashed worker are automatically reclaimed by healthy workers every 5 seconds
- Dead-letter queue for events that exhaust all retries, with one-click replay through the UI or API

**Idempotency, end-to-end**
- Control plane: per-`(application, idempotency_key)` unique constraint prevents duplicate event creation, even under concurrent ingestion
- Go worker: transactional `event_idempotency_registry` table with `SELECT ... FOR UPDATE` prevents the same event from being processed more than once, even when reclaimed from a dead consumer's PEL
- Side-effect fingerprinting via SHA-256 hash stored alongside each registry entry

**Multi-language architecture**
- **Python / FastAPI** control plane handles ingestion, retry scheduling, metrics, dead-letter management, and AI insights
- **Go workers** handle high-throughput stream consumption with a `runtime.NumCPU() * 2` goroutine pool, plus the PEL janitor that force-reclaims dead consumer messages
- **React / TypeScript** dashboard provides a live operational view with animated page transitions, a `⌘K` command palette, and Recharts visualizations

**AI-powered incident analysis** (three layers, no API key required for layers 1 & 2)
- *Layer 1 — Anomaly detection*: statistical z-score analysis over rolling 30-minute windows; detects error-rate spikes (>2× baseline), latency degradation (p95 >2×), throughput drops (>50%), and per-service DLQ outliers
- *Layer 2 — Retry policy recommender*: analyzes per-event-type failure history and recommends whether to reduce attempts, increase backoff, or investigate root causes
- *Layer 3 — Root cause analysis*: correlates a failing workflow against similar past failures, classifies the error category (timeout, crash, connectivity, auth, resource missing), and — when `ANTHROPIC_API_KEY` is set — enriches the output with a 2-sentence Claude-generated summary and concrete remediation suggestion

**ForgeLog** (optional WAL-backed event log)
- A standalone Go service implementing a durable write-ahead log (`POST /append`, `GET /read`, `POST /commit`)
- Switchable as the event backend via `EVENT_BACKEND=forgelog`; Redis Streams remains the default
- Includes monotonic offset tracking, consumer checkpoint persistence, and crash recovery on startup

**Production-readiness features**
- Per-IP rate limiting (configurable write/read limits) and 256 KB payload cap middleware
- API key authentication on write endpoints (empty in dev = unauthenticated; required in production)
- Security headers middleware and structured JSON logging with request IDs and response-time headers
- Worker self-registration, heartbeat threads (every 5s), stale-worker detection (>30s), and GC of workers inactive >5 minutes
- Alembic migrations, DB connection pooling, and graceful shutdown on `SIGTERM`/`SIGINT`
- GitHub Actions CI: Python tests + Alembic migrations, TypeScript typecheck + Vite build, Go build + unit tests, Docker smoke build — all in parallel

---

## Project Structure

```
.
├── api/                        # Python FastAPI control plane
│   ├── app/
│   │   ├── main.py             # App factory, middleware stack, router registration
│   │   ├── config.py           # Pydantic settings (env-based)
│   │   ├── models.py           # SQLAlchemy ORM models
│   │   ├── schemas.py          # Pydantic request/response schemas
│   │   ├── database.py         # SQLAlchemy engine and session factory
│   │   ├── api/
│   │   │   ├── events.py       # POST /api/events, GET /api/events/recent
│   │   │   ├── workflows.py    # GET /api/workflows, GET /api/workflows/{id}/timeline
│   │   │   ├── workers.py      # GET /api/workers
│   │   │   ├── metrics.py      # GET /api/metrics
│   │   │   ├── deadletters.py  # GET /api/dead-letters, POST /api/dead-letters/{id}/replay
│   │   │   ├── incidents.py    # GET /api/incidents/{workflow_id}/summary
│   │   │   ├── insights.py     # GET /api/insights/anomalies, /retry-policy, /root-cause
│   │   │   ├── ai.py           # AI-enriched endpoints
│   │   │   └── health.py       # GET /health
│   │   ├── core/
│   │   │   ├── retry_policy.py    # Backoff schedule + dead-letter threshold logic
│   │   │   ├── replay.py          # Dead-letter replay — resets event, re-publishes to stream
│   │   │   ├── idempotency.py     # get_or_create_event with race-safe upsert
│   │   │   ├── ai_insights.py     # Anomaly detection, retry recommender, root-cause analysis
│   │   │   ├── incident_summary.py # Claude-powered or template workflow summary
│   │   │   ├── redis_streams.py   # Stream publish, consumer group init, retry scheduling
│   │   │   ├── event_backends.py  # Redis vs ForgeLog backend selector
│   │   │   ├── security.py        # API key auth, rate limit, body-size middleware
│   │   │   └── logging.py         # Structured JSON logger, request-ID context var
│   │   ├── workers/
│   │   │   ├── worker.py          # Main event loop: XREADGROUP, process, retry, DLQ
│   │   │   ├── heartbeat.py       # Background thread updating worker.last_heartbeat_at
│   │   │   └── retry_scheduler.py # Background thread promoting due retries back to stream
│   │   ├── demo/
│   │   │   ├── checkout_simulator.py  # Failure injection (crash, transient, permanent)
│   │   │   └── workload_generator.py  # Batch event generator for demo/testing
│   │   └── tests/              # pytest suite (idempotency, retry policy, replay, workers)
│   ├── alembic/                # Database migrations
│   └── Dockerfile
│
├── worker/                     # Go worker service
│   ├── cmd/worker/main.go      # Bootstrap, consumer group init, goroutine pool, janitor
│   ├── pkg/
│   │   ├── streams/consumer.go     # XREADGROUP blocking loop + goroutine pool
│   │   ├── idempotency/guard.go    # Transactional claim-and-complete with SHA-256 hash
│   │   └── recovery/janitor.go     # XAUTOCLAIM + ForceReclaimDeadConsumerPEL
│   └── Dockerfile
│
├── frontend/                   # React + TypeScript dashboard
│   ├── src/
│   │   ├── App.tsx             # Layout, sidebar nav, ⌘K command palette
│   │   ├── pages/
│   │   │   ├── Dashboard.tsx   # Metrics, service health table, live activity feed
│   │   │   ├── WorkflowDetail.tsx  # Per-workflow timeline, attempt breakdown, AI summary
│   │   │   ├── DeadLetters.tsx # DLQ table with one-click replay
│   │   │   └── WorkerHealth.tsx    # Worker heartbeat and status table
│   │   ├── components/         # MetricCard, WorkflowTimeline, LiveFeed, EventStatusBadge, etc.
│   │   ├── api/client.ts       # Axios API client
│   │   ├── hooks/usePolling.ts # Generic polling hook used across all pages
│   │   └── types.ts            # TypeScript interfaces mirroring API schemas
│   └── Dockerfile (nginx)
│
├── forgelog/                   # Optional WAL-backed event log (Go)
│   ├── cmd/forgelog/main.go
│   ├── internal/
│   │   ├── server/server.go    # HTTP endpoints: /append, /read, /commit, /health, /stats
│   │   └── logstore/store.go   # WAL file + checkpoint persistence
│   └── Dockerfile
│
├── migrations/
│   └── 001_event_idempotency_registry.sql
│
├── scripts/
│   ├── load_test.py            # HTTP load generator
│   ├── run_chaos_benchmark.py  # Chaos benchmark with artifact output
│   ├── incident_recovery_agent.py  # Agentic incident recovery script
│   ├── benchmark_forgelog.py   # ForgeLog WAL throughput benchmark
│   ├── check_state.sh          # Quick cluster state check
│   ├── smoke.sh                # Smoke test against live services
│   └── backup-db.sh / restore-db.sh
│
├── docs/
│   ├── RUNBOOK.md
│   ├── FORGELOG_DESIGN.md
│   ├── FAILURE_MODES.md
│   ├── BENCHMARKS.md
│   ├── reliability/            # Chaos, load test, and SQL/Redis diagnostics runbooks
│   └── screenshots/
│
├── docker-compose.yml          # Dev stack: PostgreSQL, Redis, control-plane, go-worker (×2)
├── docker-compose.prod.yml     # Production overrides
├── docker-compose.forgelog.yml # ForgeLog service add-on
├── Makefile                    # up / down / chaos / load / check / test-* / ci
└── .github/workflows/ci.yml    # CI: backend, frontend, worker, docker-build jobs
```

---

## Data Model

| Table | Purpose |
|---|---|
| `applications` | Logical namespaces grouping events (e.g. "checkout-service") |
| `events` | Core event record: workflow ID, type, service, idempotency key, status, attempt count, retry schedule, last error |
| `event_attempts` | One row per processing attempt: worker ID/name, status, duration, error message |
| `dead_letters` | Events that exhausted all retries: reason, last error, replay timestamp and status |
| `workers` | Live worker registry: name, heartbeat timestamp, current event, stale flag |
| `incident_summaries` | Cached AI-generated workflow summaries (60-second TTL) |
| `event_idempotency_registry` | Go worker's transactional deduplication table: SHA-256 side-effect hash, retry count, terminal status |

**Event lifecycle:** `received` → `queued` → `processing` → `succeeded` or `retrying` (→ back to `queued`) or `dead_lettered`

---

## Getting Started

### Prerequisites

- Docker and Docker Compose

### Run locally

```bash
git clone <repo-url>
cd ReplayForge
docker compose up --build -d
```

This starts PostgreSQL 16, Redis 7.4, the FastAPI control plane on port 8000, and two Go worker replicas. Alembic migrations run automatically on control-plane startup.

| Service | URL |
|---|---|
| React dashboard | http://localhost:5173 |
| API + Swagger docs | http://localhost:8000/docs |
| PostgreSQL | localhost:5432 |
| Redis | localhost:6379 |

Start the frontend separately in dev mode:

```bash
cd frontend && npm install && npm run dev
```

### Generate demo traffic

```bash
# Via the UI — click "Generate Workload" on the Overview page
# Via API
curl -X POST "http://localhost:8000/api/demo/generate-workload?count=50"
# Via script
python scripts/load_test.py
```

### Run the chaos benchmark

```bash
make chaos
# or directly:
python scripts/run_chaos_benchmark.py --events 10000 --workers 4
```

### Smoke check cluster state

```bash
make check
# or:
./scripts/check_state.sh
```

---

## Environment Variables

Copy `api/.env.example` to `api/.env` and adjust as needed:

```env
# Core
DATABASE_URL=postgresql://replayforge:replayforge@postgres:5432/replayforge
REDIS_URL=redis://redis:6379/0

# Worker
WORKER_NAME=          # auto-derived from container hostname if blank
MAX_ATTEMPTS=4

# AI (optional — enables Claude-powered incident summaries and root-cause analysis)
ANTHROPIC_API_KEY=

# Event backend: "redis" (default) or "forgelog"
EVENT_BACKEND=redis
FORGELOG_URL=http://forgelog:9090

# Security
API_KEYS=             # comma-separated; empty = unauthenticated in dev
RATE_LIMIT_WRITE_PER_MIN=60
RATE_LIMIT_READ_PER_MIN=600

# Observability
LOG_LEVEL=INFO
LOG_FORMAT=json       # "json" or "text"
ENVIRONMENT=development
```

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/events` | Ingest an event (idempotent) |
| `GET` | `/api/events/recent` | Latest events across all statuses |
| `GET` | `/api/events/{id}` | Single event with attempt history |
| `GET` | `/api/workflows` | List workflows with summary stats |
| `GET` | `/api/workflows/{id}/timeline` | Full event timeline for a workflow |
| `GET` | `/api/metrics` | System-wide counters and latency percentiles |
| `GET` | `/api/dead-letters` | All dead-lettered events |
| `POST` | `/api/dead-letters/{id}/replay` | Replay a dead-lettered event |
| `GET` | `/api/workers` | Worker registry with heartbeat freshness |
| `GET` | `/api/incidents/{workflow_id}/summary` | AI-generated or template workflow summary |
| `GET` | `/api/insights/anomalies` | Statistical anomaly detection report |
| `GET` | `/api/insights/retry-policy` | Per-event-type retry policy recommendations |
| `GET` | `/api/insights/root-cause/{workflow_id}` | Root cause analysis for a failing workflow |
| `POST` | `/api/demo/generate-workload` | Generate synthetic events for demo/testing |
| `GET` | `/health` | Liveness check |

Full interactive docs available at `/docs` (disabled in production).

---

## Testing

```bash
# Backend (Python)
make test-backend
# or: cd api && pytest app/tests/ -v

# Frontend (TypeScript typecheck + build)
make test-frontend
# or: cd frontend && npm run typecheck && npm run build

# Go worker
make test-worker
# or: cd worker && go test ./... && go build ./...

# ForgeLog
make test-forgelog
# or: cd forgelog && go test ./...

# Run all
make ci
```

The test suite covers: idempotency (duplicate prevention and race conditions), retry policy (backoff schedule, dead-letter threshold), dead-letter replay, worker heartbeat, event ingestion, and an end-to-end smoke test.

---

## Failure Modes Handled

| Scenario | Recovery mechanism |
|---|---|
| Worker process crashes mid-event | PEL entry not acknowledged; `XAUTOCLAIM` reclaims it after 60s idle |
| Redis restart | AOF persistence (`appendonly yes`) restores stream state |
| Duplicate event submission | Idempotency key deduplication at API layer; returns existing event with `duplicate: true` |
| Downstream service flaking | Exponential backoff with jitter across up to `max_attempts` retries |
| Event permanently failing | Dead-lettered after max attempts; operator-triggered replay resets status and re-queues |
| Stale consumer holding PEL | `ForceReclaimDeadConsumerPEL` scans consumer group members and aggressively reassigns |
| Poison message | Exhausts retries, dead-lettered; does not block other events |
| PostgreSQL unavailable | Connection pool with health checks; retry-scheduler pauses gracefully |

---

## Tech Stack

| Layer | Technology |
|---|---|
| API / Control Plane | Python 3.11, FastAPI, SQLAlchemy 2, Alembic, Pydantic v2 |
| Workers | Go 1.23, `go-redis/v9`, `pgx/v5` |
| Message Broker | Redis 7.4 Streams (consumer groups, `XREADGROUP`, `XAUTOCLAIM`) |
| Database | PostgreSQL 16 |
| Dashboard | React 18, TypeScript, Vite, Tailwind CSS, Recharts, Framer Motion |
| Event Log (optional) | ForgeLog — custom WAL-backed Go service |
| AI | Anthropic Claude (claude-haiku-4-5) via `anthropic-sdk-python` |
| Infrastructure | Docker, Docker Compose, GitHub Actions CI |
