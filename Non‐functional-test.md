# 🏛️ Core Engine Architecture & Service Runbook

The Core Engine processes event ingestion, asynchronous pipeline scheduling, and low-latency state persistence across distributed worker nodes.

---

## 🧭 Wiki Navigation

- [[Database Schema & Migrations]]
- [[Telemetry & Tracing Runbook]]
- [[Environment Variable Spec]]
- [[Release Engineering Guide]]

---

## ⚡ System Pipeline & Flow

The ingestion pipeline uses non-blocking edge workers to buffer writes before flushing to disk:

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Edge as Edge Proxy
    participant Queue as Redis Queue
    participant Worker as Core Engine
    participant DB as Postgres Store

    Client->>Edge: POST /v1/events (Payload)
    Edge->>Queue: Enqueue Task (ID: UUIDv4)
    Queue-->>Edge: ACK
    Edge-->>Client: 202 Accepted (Batch Queued)

    Note over Queue,Worker: Background Event Processing
    Worker->>Queue: Fetch Next Batch (Chunk: 50)
    Worker->>Worker: Validate & Parse Data
    Worker->>DB: Atomic Bulk Insert
    DB-->>Worker: Commit OK
```

---

## ⚙️ Configuration & Environment

| Parameter | Type | Default | Required | Description |
| :--- | :---: | :---: | :---: | :--- |
| `SERVER_PORT` | `number` | `8080` | No | Local interface binding port |
| `DATABASE_URL` | `string` | — | **Yes** | Primary pool connection string |
| `QUEUE_REDIS_URL` | `string` | — | **Yes** | Distributed lock & pub/sub broker URI |
| `BATCH_SIZE` | `number` | `50` | No | Ingestion chunk size before flush |
| `ENABLE_TRACING` | `boolean` | `true` | No | Toggles OTLP export telemetry |

---

## 🚀 Quickstart & Setup

Follow these steps in order to initialize the local development stack:

1. Clone the repository and initialize submodules:
   ```bash
   git clone --recurse-submodules [https://github.com/org/core-engine.git](https://github.com/org/core-engine.git)
   cd core-engine
   ```
2. Copy the sample environment file:
   ```bash
   cp .env.example .env.local
   ```
3. Boot external backing infrastructure:
   ```bash
   docker compose up -d postgres redis
   ```
4. Run pending database migrations:
   ```bash
   make db-migrate
   ```
5. Launch the daemon with hot reload:
   ```bash
   make dev
   ```

---

## 🛡️ Reliability & Security Directives

> [!NOTE]
> Database read replicas require up to 200ms to synchronize under peak load.

> [!TIP]
> Run `make profile` locally to spin up pprof diagnostics on `localhost:6060`.

> [!IMPORTANT]
> The primary database requires **Row-Level Security (RLS)** active across every tenant schema table.

> [!WARNING]
> Do not bypass the queuing layer for synchronous writes. Doing so exhausts database client connection pools.

> [!CAUTION]
> Running `make reset-all` will drop and recreate the local database volume without asking for confirmation.

---

## 📐 Ingestion Rate Limiting Model

The service evaluates token bucket drain rates using this formula:

$$T_{\text{wait}} = \max\left(0, \frac{C_{\text{current}} + B - C_{\text{max}}}{R}\right)$$

Where:
* $C_{\text{current}}$ represents the current consumed tokens.
* $B$ is the incoming batch payload size.
* $C_{\text{max}}$ is the maximum burst limit.
* $R$ is the bucket replenishment rate in units per second.

Inline math check: verifying $O(\log n)$ lookup speed against indexed partition tables[^1].

---

## 📋 Release Checklist

- [x] Ephemeral TLS certificates generated
- [x] Base schema migrations tested on clean cluster
- [x] Redis connection backoff configured
- [ ] Rate limiting on `/v1/events` set to 500 req/sec
- [ ] Prometheus scrape target mounted at `/metrics`
- [ ] Distributed trace propagation verified via Jaeger

---

## 🛠 Diagnostics & Runbooks

<details>
<summary><b>Case 1: Queue Backlog Stalling (Click to expand)</b></summary>

### Root Cause
Occurs when database write latency spikes, preventing workers from issuing batch acknowledgments back to Redis.

### Resolution Steps
1. Inspect the backlog count:
   ```bash
   redis-cli LLEN queue:events:active
   ```
2. Scale up local consumer worker replicas:
   ```bash
   docker compose up -d --scale worker=3
   ```
3. Monitor worker throughput logs:
   ```bash
   docker compose logs -f --tail=100 worker
   ```

</details>

<details>
<summary><b>Case 2: Connection Pool Starvation (`ErrPoolExhausted`)</b></summary>

### Root Cause
Long-running analytics transactions holding idle connections open during batch writes.

### Resolution Steps
- Query currently running operations:
  ```sql
  SELECT pid, now() - query_start AS duration, query 
  FROM pg_stat_activity 
  WHERE state != 'idle' 
  ORDER BY duration DESC;
  ```
- Terminate hanging queries:
  ```sql
  SELECT pg_terminate_backend(<pid>);
  ```

</details>

---

## 📜 Formats & Inline Elements Test Reference

- Style tests: **bold text**, *italic text*, ***bold italic***, ~~strikethrough~~, <u>underline</u>, and `inline code`.
- Sub/Superscript tests: $H_2O$ and $2^{10} = 1024$.
- Quotation reference:
  > Engineering is the art of organizing and directing men and controlling the forces and materials of nature for the benefit of the human race.
  >
  > > — Henry G. Stott, 1907

---

[^1]: Footnote text: Partitions are indexed by hash key on `tenant_id` to maintain single-digit millisecond query times.