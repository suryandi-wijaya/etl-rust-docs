# ETL Studio

A web-based, drag-and-drop **ETL pipeline builder** with a Rust backend and a
Rust/WASM frontend.

![ETL Studio](docs/screenshots/canvas.png)

> **Container image:** `ghcr.io/suryandi-wijaya/etl-rust` — public.
> This repository holds the public setup guide; the application source code is private.

## Features

### Home & design

- **One Home landing** for browsing and starting work: greeting, search, folders,
  and a section per asset type (Folders, Pipelines, Chains), each with its own
  create action.
- **Create with a name** — the New pipeline dialog names the pipeline and picks a
  folder; chains open the chain graph editor.
- **Drag-and-drop pipeline editor** with a node palette, canvas, per-node
  inspector and one-click auto-layout, in both light and dark themes.
- **Chain pipelines** — orchestrate several pipelines as one chain, with the
  same Studio-style editor, validation and run status, organised in folders.
- **Folders** for pipelines and chains, with environment-scoped navigation.

### Nodes & connectors (75 defined, 63 enabled)

- **Database:** PostgreSQL, MySQL, MongoDB (source and sink); Redshift (preview
  — hidden until live-validated).
- **Analytics:** BigQuery (source and sink); Snowflake (preview — hidden until
  live-validated).
- **Object storage:** Google Cloud Storage (source and sink); Amazon S3 and
  Azure Blob (preview — hidden until live-validated).
- **Data lake table format:** Apache Iceberg (source and sink) through a REST
  catalog, with S3 / GCS / Azure Data Lake / local storage backends.
- **Messaging:** Google Pub/Sub (source and sink); Kafka and RabbitMQ (preview
  — hidden until live-validated).
- **Files:** CSV, JSON/JSONL, Parquet, Avro, Excel (xlsx), XML, SQLite, plus
  HTTP source and webhook sink.
- **Transforms:** aggregate, distinct, join, union, pivot/unpivot, window/rank,
  calculator and expressions, cast/rename/select/derive, text transform, JSON
  flatten/transform/unnest, SQL transform, lookup, filter/sort/limit, cleanse,
  fill-null and validate.
- **Utilities:** notify (Slack/Telegram/email), preview, delay and trigger-pipeline.

### Execution & scheduling

- **Batch and streaming** execution with per-node row counters and bounded
  streaming for large files.
- **Worker pools** with concurrency, CPU/memory limits and automatic scale-up
  / scale-down of disposable workers.
- **Timezone-aware scheduler** — each cron schedule stores an IANA timezone
  (default UTC); cron is evaluated there across DST, `next_run_at`/`last_run_at`
  stay UTC, and timestamps display in your profile timezone.
- **Backfill** — enqueue one run per past cron occurrence for an inclusive date
  window (queue mode; up to 366 days / 1000 past occurrences). Future slots are
  ignored, dedupe is durable per occurrence, and canceled/failed attempts can be
  resubmitted.
- **Queue mode** routes pipeline *and* chain runs to workers; a run can target a
  pool or a specific worker from the same choose-a-worker dialog.

### AI pipeline builder

- **Build with AI** turns a plain-language description into a pipeline draft
  using only the existing node components, asks follow-up questions when the
  request is missing detail, and auto-wires generated nodes to saved connections.
- **AI / LLM connection** stores the API key encrypted, with provider choice —
  OpenAI (or any OpenAI-compatible endpoint), DeepSeek, Anthropic, Gemini and
  Ollama — model listing from the granted key, and a real completion test.

### Connections & environments

- **Encrypted connections** (AES-256-GCM) scoped per environment; secrets are
  write-only and never written into pipeline files.
- **Environments** (e.g. development / staging / production) isolate pipelines,
  runs, connections and schedules, with deploy between environments.

### Security

- **Authentication** with users, roles and per-permission access control
  (`pipelines:write`, `runs:read`, `users:manage`, and so on), plus rate-limited
  login and a timezone-aware session.

### Operations & monitoring

- **Run history** and a live run graph with per-node in/out row counts, progress,
  logs and a stop action.
- **Chain runs** appear in Operations (Jobs & History) like pipeline runs, with
  live status, and the chain error carries the failing member pipeline's detail.
- **System monitoring** — server/worker status, container CPU/memory limits,
  storage browser and log viewer.
- **Preview** samples rows per node without running the full pipeline, and
  **local output** writes results to a mounted folder on your computer.
- **Dataset/output retention** — opt-in age (days) and size (MiB) caps via
  `ETL_RETENTION_DATASET_*` / `ETL_RETENTION_OUTPUT_*`; pruning is oldest-first
  and protects pipeline-referenced datasets, streaming checkpoints and files
  modified in the last 10 minutes.

## Why Rust?

- **No JVM or Node.js runtime.** The backend, scheduler, worker and UI all ship
  as native Rust/WASM artifacts, so the container only contains the app, not a
  large language runtime.
- **Small memory footprint.** The idle web process typically uses tens of MB of
  RSS (roughly 40–60 MB in a minimal single-container install); memory grows with
  active pipelines, connectors and dataset size rather than with a VM heap.
- **Predictable latency.** No garbage-collector pauses while executing a
  pipeline or streaming a large result.
- **Memory and thread safety.** The engine, API and permission checks are
  compiled with Rust's ownership guarantees; data races and use-after-free are
  rejected at compile time.
- **Fast startup.** The container becomes healthy in seconds, which keeps
  worker scale-up/scale-down responsive.
- **Compact architecture-specific image.** Around 440 MB uncompressed for
  both `linux/amd64` and `linux/arm64`.

## Built with AI? Plan for production after the AI engineer leaves

AI can write a pipeline in minutes. Production still needs someone to run,
change and recover it when the person who prompted the AI is gone. ETL Studio
is the **operating layer for the data team** — not an AI code-maintenance tool:

- **Pipelines are visible and editable.** Canvas, node inspector, previews and
  readable pipeline definitions let data analysts — not only the person who
  prompted the AI — understand and change a pipeline.
- **The runtime is yours.** Schedules run on the server in the schedule's own
  timezone, workers run inside your infrastructure, and run/job history,
  retries, dead letters and per-node logs answer "what happened?".
- **Access is transferable.** Users, roles and folder ACLs, encrypted
  write-only connections, environment deploy and the audit trail let you hand
  over without sharing one account; workspace backups keep it recoverable.
- **The AI builder is optional.** Pipelines, scheduler, workers, previews and
  runs do not call an LLM — removing the provider key only disables
  *Build with AI*.

**What it does not solve:** ETL Studio's own source is maintained by the vendor
(custom Rust code still needs an engineer), and an AI-generated pipeline is
still a draft — a data owner must review the transformation and preview the
result.

**The handover test:** two named admins; a non-AI analyst edits and previews a
pipeline, runs it and retries a failed job; a schedule fires on its own; a
backup restores on a clean host; and everything still runs after the LLM key is
removed. If any step needs the departing engineer, it is not production yet.

## Setup

### 1. Download the image

```bash
# Intel/AMD64:
docker pull ghcr.io/suryandi-wijaya/etl-rust:latest-amd64

# Apple Silicon/ARM64:
docker pull ghcr.io/suryandi-wijaya/etl-rust:latest-arm64
```


### 2. Create the `.env` file

In an empty folder, create `.env`:

```dotenv
# Pick a strong first-run admin password (min 6 characters). If this is left
# empty or unset, a random password is generated on first start and printed
# once in the container logs.
ETL_SEED_ADMIN_PASSWORD=ChangeMe123
ETL_PG_PASSWORD=change-me-postgres
```

### 3. Create `docker-compose.yml`

Create `docker-compose.yml` in the same folder. It starts the UI/API, PostgreSQL
and the scheduler. Workers are intentionally **not** part of this file: they are
created from the UI so they can retire cleanly instead of being restarted by
Docker Compose.

```yaml
name: etl-studio

services:
  postgres:
    container_name: etl-studio-postgres
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: etl
      POSTGRES_PASSWORD: ${ETL_PG_PASSWORD:-change-me-postgres}
      POSTGRES_DB: etl
    volumes:
      - etl-pg:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U etl -d etl"]
      interval: 10s
      timeout: 5s
      retries: 5
    deploy:
      resources:
        limits:
          cpus: "${ETL_PG_CPUS:-0.25}"
          memory: "${ETL_PG_MEMORY:-128M}"
        reservations:
          cpus: "${ETL_PG_CPU_RESERVE:-0.05}"
          memory: "${ETL_PG_MEMORY_RESERVE:-64M}"

  etl-studio:
    container_name: etl-studio-web
    image: ghcr.io/suryandi-wijaya/etl-rust:latest-amd64
    restart: unless-stopped
    ports:
      # Localhost only by default: put a TLS reverse proxy in front for remote
      # access, or change the bind address deliberately for a trusted LAN.
      - "127.0.0.1:8787:8787"
    environment:
      ETL_SEED_ADMIN_PASSWORD: ${ETL_SEED_ADMIN_PASSWORD:-}
      ETL_SEED_EDITOR_PASSWORD: ${ETL_SEED_EDITOR_PASSWORD:-}
      ETL_SEED_VIEWER_PASSWORD: ${ETL_SEED_VIEWER_PASSWORD:-}
      ETL_EXECUTION_MODE: queue
      ETL_SCHEDULER_ENABLED: "0"
      ETL_ALLOW_MANAGED_WORKERS: "0"
      ETL_ALLOW_EXTERNAL_WORKER_CREATION: "1"
      ETL_NODE_RETRY_ATTEMPTS: "1"
      ETL_NODE_RETRY_DELAY_MS: "500"
      ETL_DATABASE_URL: "postgres://etl:${ETL_PG_PASSWORD:-change-me-postgres}@postgres:5432/etl"
      ETL_PG_SYNC_SECS: "5"
      # Optional hardening knobs:
      ETL_CONNECTOR_ENV_ALLOW: ${ETL_CONNECTOR_ENV_ALLOW:-}
      ETL_TRUST_PROXY_HEADERS: ${ETL_TRUST_PROXY_HEADERS:-0}
      ETL_JOB_MAX_RUNTIME_SECS: ${ETL_JOB_MAX_RUNTIME_SECS:-0}
      ETL_PG_SSLMODE: ${ETL_PG_SSLMODE:-prefer}
      ETL_PG_STRICT_START: ${ETL_PG_STRICT_START:-0}
    volumes:
      - etl-data:/data
      - /var/run/docker.sock:/var/run/docker.sock
    depends_on:
      postgres:
        condition: service_healthy
    deploy:
      resources:
        limits:
          cpus: "${ETL_WEB_CPUS:-0.50}"
          memory: "${ETL_WEB_MEMORY:-384M}"
        reservations:
          cpus: "${ETL_WEB_CPU_RESERVE:-0.05}"
          memory: "${ETL_WEB_MEMORY_RESERVE:-64M}"

  scheduler:
    container_name: etl-studio-scheduler
    image: ghcr.io/suryandi-wijaya/etl-rust:latest-amd64
    restart: unless-stopped
    depends_on:
      etl-studio:
        condition: service_healthy
    environment:
      ETL_ROLE: scheduler
      ETL_ROOT: /data
      ETL_EXECUTION_MODE: queue
      ETL_SCHEDULER_INTERVAL_SECS: "20"
    volumes:
      - etl-data:/data
    # The image HEALTHCHECK probes the web UI; the scheduler serves no HTTP.
    healthcheck:
      disable: true
    deploy:
      resources:
        limits:
          cpus: "${ETL_SCHEDULER_CPUS:-0.10}"
          memory: "${ETL_SCHEDULER_MEMORY:-64M}"
        reservations:
          cpus: "${ETL_SCHEDULER_CPU_RESERVE:-0.02}"
          memory: "${ETL_SCHEDULER_MEMORY_RESERVE:-32M}"

volumes:
  etl-data:
  etl-pg:
```

> The `/var/run/docker.sock` mount lets the web container create and retire
> external workers from **System → Pools & workers**. If you do not need that,
> remove the socket line and set `ETL_ALLOW_EXTERNAL_WORKER_CREATION: "0"`.
>
> Container names follow one contract: **`etl-studio-web`**,
> **`etl-studio-postgres`**, **`etl-studio-scheduler`**, and pool workers
> **`etl-studio-worker-<pool>-<shortid>`**. Docker names are for humans;
> ownership/discovery uses labels (`etl.pool.id`, `etl.worker.id`). Workers are
> not a Compose service.

Resource limits are read from optional `.env` values (defaults shown in the
snippet): `ETL_WEB_CPUS` / `ETL_WEB_MEMORY`, `ETL_SCHEDULER_CPUS` /
`ETL_SCHEDULER_MEMORY`, `ETL_PG_CPUS` / `ETL_PG_MEMORY`, with matching
`*_CPU_RESERVE` / `*_MEMORY_RESERVE` keys. While the stack is running, admins can
adjust the web/scheduler/PostgreSQL limits live in
**System → Server → Container resources**; mirror the values in `.env` to keep
them after a container recreate. Worker CPU/memory is set per pool in
**System → Pools & workers**.

### 4. Start the stack

```bash
docker compose up -d
```

Check that everything is healthy:

```bash
docker compose ps
```

### 5. Sign in

Open <http://localhost:8787> and sign in as `admin` with the password from your
`.env` **on a new, empty volume**. If `ETL_SEED_ADMIN_PASSWORD` was left empty,
the first start generated a random admin password: it is printed to the container
output (`docker compose logs etl-studio`, line `First-run admin password: …`) and
saved to `/data/.first-run-admin-password` (mode 0600). Change it right after
login and delete that file. If you have started this stack before, the existing
volume keeps the previous admin password.

`ETL_SEED_ADMIN_PASSWORD` is only applied on the very first run when
`/data/auth.db` does not exist; changing `.env` later does not reset an existing
password.

Queued runs need a worker. Workers are not started by Compose (that would make
**Retire** restart them); create one from **System → Pools & workers → New external
worker**. It uses the same image and shares the `etl-data` volume. You can now
create a pipeline from **Home**, run it, and manage schedules, workers,
connections and environments from the UI.

---

## FAQ

<details>
<summary><strong>Can I run one container without Compose?</strong></summary>

Yes. macOS / Linux:

```bash
docker volume create etl-data
docker run -d --name etl-studio --restart unless-stopped \
  -p 127.0.0.1:8787:8787 -v etl-data:/data \
  ghcr.io/suryandi-wijaya/etl-rust:latest-amd64
```

Windows PowerShell:

```powershell
docker volume create etl-data
docker run -d --name etl-studio --restart unless-stopped `
  -p 127.0.0.1:8787:8787 -v etl-data:/data `
  ghcr.io/suryandi-wijaya/etl-rust:latest-amd64
```

Scheduled/queued runs need the scheduler service from the YAML above and a
worker created from **System → Pools & workers → New external worker**.
</details>

<details>
<summary><strong>Why doesn't the password from `.env` work?</strong></summary>

`ETL_SEED_ADMIN_PASSWORD` is a **first-run seed only**. It is used when the
container creates `/data/auth.db` for the first time. If the `etl-data` volume
(or the PostgreSQL mirror in `etl-pg`) already exists, the password and users are
restored from there, so `.env` changes are ignored.

- Existing installation: sign in with the previous admin password and change
  it from the account menu.
- Truly fresh start: `docker compose down -v` deletes all volumes, including
  pipelines and users. The next start seeds the admin password from `.env`, or
  generates a random one and prints it in the container logs.
- Never run `docker compose down -v` on an installation whose data you need.

</details>

<details>
<summary><strong>Where is my data and how do I back it up?</strong></summary>

Everything lives in the `etl-data` volume (`/data` in the container):
pipelines, runs, datasets, outputs, `auth.db`, `connections/` and `secret.key`.
Postgres stores the durable mirror in `etl-pg`.

Back up both volumes while the stack is stopped:

```bash
docker compose down
docker run --rm -v etl-studio_etl-data:/data -v "$PWD":/backup alpine \
  tar czf /backup/etl-data-backup.tgz -C /data .
docker run --rm -v etl-studio_etl-pg:/data -v "$PWD":/backup alpine \
  tar czf /backup/etl-pg-backup.tgz -C /data .
docker compose up -d
```

Windows PowerShell: use `${PWD}:/backup` instead of `"$PWD":/backup`.
</details>

<details>
<summary><strong>What is secret.key / ETL_SECRET_KEY?</strong></summary>

Connections are encrypted with AES-256-GCM. On first start the server creates
`/data/secret.key`; it is included in the `etl-data` backup. Without it, saved
connections cannot be decrypted. You can supply a persistent base64 32-byte key
with `ETL_SECRET_KEY` instead. Never generate a new key for existing data.
</details>

<details>
<summary><strong>How do I update or roll back?</strong></summary>

```bash
docker compose pull
docker compose up -d
```

Tags are **architecture-specific**: `latest-amd64` or `latest-arm64`. The
compose example uses `latest-amd64`; on Apple Silicon change it to
`latest-arm64`. Set `ETL_IMAGE` in `.env` to keep the override in one place.
Data stays in the volumes.
</details>

<details>
<summary><strong>Apple Silicon / arm64?</strong></summary>

Use the arm64 tag on Apple Silicon:

```bash
docker pull ghcr.io/suryandi-wijaya/etl-rust:latest-arm64
```

In Compose set `ETL_IMAGE=ghcr.io/suryandi-wijaya/etl-rust:latest-arm64` (the
default is the amd64 tag). Images are published per-architecture only — there is no multi-arch `v<version>` or `latest` tag by design.
</details>

<details>
<summary><strong>How do environments and deployments work?</strong></summary>

Use the environment switcher in the top bar to choose **Development**, **Test**,
**Production**, or a custom environment. Click the sliders button next to the
switcher to add or remove environments. Each environment has its own pipeline
documents and folder counts, so designs and versions are independent.

The three defaults are seeded on first start; **Development** is the protected
default. Custom environments can be removed once they contain no pipelines.

Open a pipeline and click **Deploy** in the Studio top bar to copy the current
design to another environment. The first deployment creates a copy; later
deployments update the matching pipeline in place (same pipeline key) and carry
the source version. The target card shows its environment and `vN`; every save
bumps the version of the pipeline you are editing.

The **Deploy** page compares a source and a target environment and shows three
separate lists — **Connections**, **Pipelines** and **Chains** — deploying the
checked assets in that order (connections first, then pipelines, then chains).
Saved connections are copied with their encrypted configuration, so a pipeline
that depends on them can be deployed in the same batch.

Connections are scoped to environments. Deployment remaps a node's selected
connection by **name + kind** to the matching connection in the target
environment; when that copy is missing the pipeline row flags it in the compare
list and the deploy fails until the connection is created (or deployed) there.

</details>

<details>
<summary><strong>How does automatic retry work?</strong></summary>

Failed nodes are retried automatically before the run fails. Configure it with:

- `ETL_NODE_RETRY_ATTEMPTS` — retries per node (default `1` in the Compose stack,
  `0` when unset outside Docker)
- `ETL_NODE_RETRY_DELAY_MS` — wait between attempts (default `500`)

Successful nodes are not re-executed; only the failed node is retried and the
run continues once it succeeds. Sinks are never retried to avoid duplicate
writes. Retries are recorded in the node log on the Steps tab.

A `Delay (test)` node is available in the palette to build long-running test
pipelines (for example 300000 ms = 5 minutes).
</details>

<details>
<summary><strong>How do I create a worker from the UI?</strong></summary>

Open **System → Pools & workers → New external worker**. The web container creates a
Docker worker container that shares the workspace and network with the web
container; the new card appears as **External** after its first heartbeat.

This requires the Docker socket mount and
`ETL_ALLOW_EXTERNAL_WORKER_CREATION=1` (already set in the Compose file).
The worker uses the same image and `etl-worker` binary. Its container is named
`etl-studio-worker-<pool>-<shortid>`; already-running workers can be edited from
**System → Pools & workers → Edit** (name, concurrency, max rows, CPU/memory
limits). Editing recreates the container with the new limits, so an active job is
interrupted. **Retire** stops the container for good; because workers are not a
Compose service, Docker will not restart them. Pool-autoscaled workers are
created with Docker `--rm` and disappear when they exit, so retired workers do
not pile up as stopped containers.

> Mounting `/var/run/docker.sock` gives the web container host-level Docker
> access. Keep the UI behind HTTPS/trusted users, or disable
> `ETL_ALLOW_EXTERNAL_WORKER_CREATION` and start worker containers manually.
</details>

<details>
<summary><strong>How do I get scheduled runs and multiple workers?</strong></summary>

The `scheduler` service is in the YAML above. Create one or more workers from
**System → Pools & workers → New external worker**; each worker runs with its own
concurrency. Workers exit when idle and are **not** restarted by Compose, so
**Retire** works as expected.

All pipeline runs (Studio **Run**, Operations and schedules) are queued for
workers; the web process never executes pipelines inline.
</details>

<details>
<summary><strong>Do we need an AI engineer to run ETL Studio?</strong></summary>

No. The AI pipeline builder is optional — the runtime, scheduler, workers,
previews and runs do not call an LLM. Day-to-day operation needs an
administrator and data owners, not an AI engineer. The section "Built with AI?
Plan for production after the AI engineer leaves" above lists what remains the
team's responsibility.
</details>

<details>
<summary><strong>Security notes</strong></summary>

- Compose publishes `8787` on `127.0.0.1` only by default; put the app behind
  an HTTPS reverse proxy before exposing it beyond localhost.
- Set a strong `ETL_SEED_ADMIN_PASSWORD` for reproducible installs. Without it
  the first start generates a random password printed once in the logs — change
  it after login.
- Keep `/data` and backups private; they contain credentials.
- The Docker socket mount gives the web container host-level Docker access; only
  enable it for trusted administrators, or remove it and run worker containers
  outside Compose.
- Runtime storage can be large; monitor disk usage on the System page.
</details>

## Changelog

Every image release updates this section. Newest version first.

### 0.8.2 — 2026-12-29

- **Schedules are timezone-aware:** each schedule stores an IANA timezone (default UTC) and its cron is evaluated there; next/last timestamps stay UTC and are shown in your profile timezone. Live scheduling and backfill share one DST-aware occurrence policy (both repeated fall-back instants are separate occurrences).
- **Backfill:** enqueue one run per past cron occurrence for an inclusive date window (up to 366 days / 1000 past occurrences; default limit 100), available to users with `pipelines:run` in queue mode. Future slots are ignored and counted (capped); dedupe is durable per occurrence across job-history pruning; canceled/failed attempts can be resubmitted; backfill jobs do not block or overwrite the live schedule.
- **Dataset/output retention:** opt-in `ETL_RETENTION_DATASET_DAYS` / `_MAX_MB` and `ETL_RETENTION_OUTPUT_DAYS` / `_MAX_MB` prune old files by age/size; pruning is fail-closed if a pipeline cannot be read, protects pipeline-referenced datasets and streaming checkpoints, and never size-prunes files modified in the last 10 minutes.
- **Review hardening:** bounded backfill occurrence scan, limits apply to past occurrences only, marker ownership/locking on retry/replay, and direct tests for DST, markers, ACLs and retention safety.
- **Built with AI? Plan for production after the AI engineer leaves:** a concise section in this README explains how ETL Studio reduces the single-person dependency in data operations, what it does not solve, and the handover test the team can run before the AI engineer is gone.

### 0.8.1 — 2026-11-21

- **Safer defaults:** when `ETL_SEED_ADMIN_PASSWORD` is not set, the first start now generates a random admin password, prints it once in the container logs and saves it to `/data/.first-run-admin-password` (mode 0600) — change it after login and delete the file; set the variable for reproducible installs. The `editor`/`viewer` demo accounts are opt-in via `ETL_SEED_EDITOR_PASSWORD` / `ETL_SEED_VIEWER_PASSWORD`, and the Compose quick start binds to `127.0.0.1` only — use a TLS reverse proxy for remote access.
- **Data safety:** destructive database sink modes build their output in a staging table and swap it in atomically, and streaming `Fill Null` statistics fall back to the batch engine so results do not depend on chunk boundaries.
- **Security hardening:** connector `${VAR}` interpolation now requires an explicit `ETL_CONNECTOR_ENV_ALLOW` allowlist; login rate limiting uses the socket peer unless `ETL_TRUST_PROXY_HEADERS=1` is set behind a trusted proxy; MySQL connection tests verify TLS; testing a saved connection with overrides requires write permission; folder-scoped access is enforced on deploy/status/lineage.
- **Web hardening:** API/UI responses now carry baseline security headers (MIME-sniffing, clickjacking, referrer and browser-permission protections).
- **Reliability:** graceful SIGTERM shutdown with worker drain, per-job runtime limit (`ETL_JOB_MAX_RUNTIME_SECS`), cross-process scheduler lock, RabbitMQ preview no longer consumes messages, read-only source-query enforcement, errors instead of silent data coercion/schema drift, one-level canvas undo and unsaved-change guards, a persistent queued-run banner, save-time cycle validation, boot-error retry, and small-screen pane toggles.
- **Supply-chain visibility:** the repository ships `SECURITY.md`, weekly Dependabot updates for Cargo and GitHub Actions, and a CI `cargo audit` gate; residual advisories that need incompatible major upgrades are documented with rationale in `.cargo/audit.toml`.
- **Safer storage defaults:** `/data/local` is now a dedicated `etl-local` volume instead of a read-write mount of the operator's home directory; set `ETL_LOCAL_FILES_DIR=/path` when you explicitly want to expose a host folder.
- **Versioned releases:** images publish immutable per-architecture version tags — `v0.8.1-amd64` and `v0.8.1-arm64` — alongside the moving `latest-amd64` / `latest-arm64` tags. There is deliberately no multi-arch `v0.8.1`/`latest` tag: pick the tag for the host architecture and pin its digest as the rollback target. Publishing is gated on the release checks and a post-publish health check, and images ship with an SBOM and build provenance attestation.
- **License:** the application is now proprietary software, free to self-host; redistribution, resale, white-labeling, and hosted or managed service offerings require a commercial license. The license text ships with the image at `/app/LICENSE`, third-party license notices at `/app/THIRD_PARTY_NOTICES.md`, and this setup-guide repository is provided free to read and use for installing ETL Studio under the ETL Studio Documentation License.
- **Home and Designer merged:** the topbar now has a single landing entry — **Home**. The standalone Designer page is gone; its **New pipeline** name+folder dialog now lives on Home, and the old `/designer` URL redirects to Home.
- **Create actions live in their sections:** the New folder / New pipeline / New chain buttons now sit in the Folders, Pipelines and Chains section headers instead of the search toolbar; the Home **Recent designs** panel was removed.
- **Deploy failures are visible:** a failed batch deploy now shows a toast and a
  persistent alert with the first error message (the automatic refresh used to
  clear it), and pipeline rows flag connections that are missing from the target
  environment before you press Deploy.
- **Deploy connections, separate lists:** the Deploy page now has independent **Connections**, **Pipelines** and **Chains** lists; saved connections can be deployed between environments (encrypted config copied, matched by name + kind) and deploy first so dependent pipelines work in the same batch.
- **Consistent page design:** every menu (Home, Operations, System, Connections, Chains, Deploy, Help, Administration) shares the same page header, section headers, button hierarchy and spacing; Administration is now a regular menu page instead of a full-screen console. The rules are documented in `DESIGN_SYSTEM.md`.
- **Unnest Array reads nested paths:** the **Unnest Array** node now accepts a dotted/bracket JSON path (e.g. `data.pengguna.pesanan`) as its array column, so nested arrays can be exploded without flattening first. A new **Drop source column** option removes the exploded value so only the merged fields remain.
- **Health status:** worker containers created from the UI no longer inherit the web image's HTTP health probe, and the scheduler container disables it, so neither shows a permanent "unhealthy" state.
- **Clearer backups:** the volume name depends on the Compose file — the quick-start/GHCR compose uses `etl-studio_etl-data` / `etl-studio_etl-pg`, the repository compose uses `etl-studio-data` / `etl-studio-pg`. Check `docker volume ls` before backing up; the docs cover both.
- **Honest node catalog:** the node reference now shows a status per node. The 12 preview connectors (S3, Azure Blob, Kafka, RabbitMQ, Redshift and Snowflake sources/sinks) are marked as defined but hidden until live-validated; the catalog says **75 defined, 63 enabled**.

### 0.8.0 — 2026-11-08

- **Apache Iceberg source & sink:** new `iceberg_source` / `iceberg_sink` nodes read and write Apache Iceberg tables through a **REST catalog** with **S3 / GCS / Azure Data Lake / local** storage. The connection holds the catalog URL, warehouse location and credentials; the source samples with `sample_rows`, and the sink writes one Parquet data file per run with `create` / `append` / `replace` / `upsert` modes.
- **Iceberg nested columns:** list/struct/map columns are read as JSON arrays/objects and written back from JSON arrays/objects.
- **Nested AND/OR condition groups:** the Filter and Validate nodes now support nested condition groups (`(A AND B) OR C`) with an **Add group** action in the conditions editor.
- **AND / OR nodes:** new `and` (set intersection) and `or` (union) multi-input transform nodes in the pipeline designer, mirroring the chain gates.
- **Notification channels:** Slack and Email are now disabled (grayed out) on the Notification node; Telegram is the active channel. Existing Slack/Email pipelines keep working.
- **Arrow/Parquet 60 → 58.4:** the engine's Arrow/Parquet versions now match the Apache Iceberg SDK so one `RecordBatch` type flows through without a second Arrow copy in the tree.
- **Chain runs on the worker queue:** in queue mode, running a chain enqueues a chain job (visible in Operations → Jobs with live status) and a worker executes it, instead of running inline.
- **Choose a worker for chain runs:** the chain **Run** button opens the same pool/worker dialog as pipelines, so a chain run can target a pool or a specific worker.
- **Chain error passthrough:** when a member pipeline fails, the chain run error carries the real failure (the run-level error, else the first failed node's error) instead of a generic "unknown error".
- **One Notification for many error branches:** the Notification node accepts multiple error-branch connections and reports every failure in one message; `{{error}}` joins all error rows. The default message now includes `{{error}}` and the fallback channel is Telegram.
- **Handled ≠ recovered:** when only a Notification node sits on a failed node's error port, the run now stays **Failed** (a notification is a side effect, not error recovery).
- **Designer recent designs:** the recent list now filters to pipelines or chains to match the selected Pipeline / Chain tab.
- **Fixes:** the chain **Run** button no longer does nothing in queue mode — the worker-selection dialog is now mounted for the chain editor too.

### 0.7.0 — 2026-11-07

- **AI pipeline builder:** a **Build with AI** button in the pipeline Studio turns a plain-language description into a pipeline draft, using only the existing node components. It asks follow-up questions when the request is missing details, and auto-wires generated nodes to saved connections.
- **AI / LLM connection:** the LLM API key is stored in an encrypted connection (per environment) with provider choice — OpenAI (or any OpenAI-compatible endpoint), DeepSeek, Anthropic, Gemini and Ollama. Load the models your key is granted and test the chosen model with a real completion.
- **Fixes:** the GCP connection test no longer false-fails for accounts with only dataset-level roles; the service-account JSON field is now multi-line; the DeepSeek/OpenAI connection test no longer trips on JSON output mode.

### 0.6.0 — 2026-11-05

- **Local outputs:** CSV/JSON/SQLite/Parquet/Avro/Excel output nodes now have a **Save to** option to write into a mounted folder on your computer instead of the server volume, with a **Browse folder** picker to choose the destination directory.
- **Google Cloud connection:** BigQuery, Pub/Sub and GCS now share one **Google Cloud** connection (service-account JSON, JSON file or access token). The BigQuery dataset, GCS bucket and Pub/Sub subscription/topic are configured on the node, and the project id is read from the service account when not set.
- **Development:** `make dev-docker` rebuilds the UI automatically before starting, and the mounted local folder defaults to your home directory.
- **Fixes:** the Docker image build now includes the build script, and the local-output folder browser lists your real folders.

### 0.5.1 — 2026-11-03

- **Navigation:** labels under the topbar icons, Help moved next to the theme switcher, and a clearer keyboard-shortcuts action.
- **Help:** the node catalog now lives in Help → Node reference, with category chips that filter the node list.
- **Operations:** removed the duplicate Job queue and Recent failures cards; History and Calendar are now one **History & calendar** tab.
- **System:** merged resource usage with the container list, merged pools with workers into **Pools & workers**, and removed the obsolete Container settings card.
- **Container resources:** admins can change CPU/memory limits of the running web, scheduler and PostgreSQL containers from System → Server (applied live with `docker update`); values should be mirrored in `.env` to survive recreation.
- **Chains in folders:** create chains directly inside a folder (folder cards, Home toolbar and Chains dialog), and Home groups chains by folder like pipelines.
- **Designer:** chain Save/Run now use the same topbar placement, styles and shortcuts as pipeline editing; the chain form has a Folder selector.
- **Docker naming:** explicit singleton names (`etl-studio-web`, `etl-studio-postgres`, `etl-studio-scheduler`); pool workers are `etl-studio-worker-<pool>-<shortid>` and autoscaled workers are disposable (`--rm`). The Compose `worker`/`autoscaler` services were removed in favor of the pool autoscaler.
- **UI/UX:** responsive touch targets, modal focus/scroll handling, skip link, better contrast, and mobile safe-area support. Auto-refresh 5s now updates System numbers in place instead of rebuilding/remounting cards (no flicker).

### 0.5.0 — 2026-11-01

- **Help centre:** new top-level Help menu with an in-app manual (server/architecture, menu walkthrough, expressions, shortcuts) and a generated reference for all 73 node types with ports, usage hints and configuration fields.
- **System → Storage:** uploaded-files browser that lists filename, extension, size and upload date, previews table/raw content, and deletes files after confirmation (permission-gated).
- **Consistent navigation:** every top-level page uses the same page header and pill submenu; Deploy no longer shows the topbar pipeline switcher; the app footer is shared across menus.
- **Connections:** MongoDB, HTTP and webhook nodes use saved encrypted connections instead of inline credentials; database connections stop at database level (collection/schema chosen per node); secrets stay write-only and password fields have a reveal toggle.
- **Worker pools:** worker concurrency and CPU/memory/disk limits are derived from the owning pool; editing a pool restarts workers with the new limits, and idle workers are reconciled.
- **New node:** JSON Transform for flattening/normalising JSON values without custom expressions.
- **SQL sinks:** design-time (preview) validation for PostgreSQL/Redshift/MySQL, dotted identifiers, MySQL inserts converted by declared column type, and mixed-type input widening.
- **Operations:** read-only run/live views ordered separately from Designer, chain runs in environment-filtered history, and container telemetry no longer stuck loading.
- **Fixes:** MySQL stale legacy schema handling, MySQL `year`/mixed-type inserts, and CSV/JSON streaming edge cases.

### 0.4.0 — 2026-10-31

- **Streaming:** CSV, JSONL/NDJSON, Parquet, Avro and MySQL sources plus CSV, JSON, MySQL and Parquet sinks run in bounded chunks; Calculator, JSON Flatten, Unnest and Limit/Offset stream too.
- **Live Operations:** a read-only Designer-style run graph with per-node in/out row counters, per-chunk progress, run logs, streaming/batch mode and a stop action.
- **Source limits:** file sources have a Row limit option, and streaming limits stop the upstream reader instead of loading the full file.
- **Worker pools:** workers are managed in System → Pools with live CPU/RAM/disk usage, pause reasons, restart/stop controls and name-based Docker discovery.
- **Connectors:** GCP service-account auth for BigQuery/GCS/Pub/Sub, MongoDB Atlas URIs, PostgreSQL URIs and refined MySQL/Aiven support.
- **Designer/UI:** auto-layout, grouped thousands in numeric fields, and a modern data-platform visual refresh across Operations, Live run, Home and System.
- **Fixes:** numeric config values saved as floats/strings are parsed correctly; streaming source limits are enforced; external worker DNS and paused-worker targeting are fixed.

### 0.3.0 — 2026-10-29

- Connection edit now restores non-secret values; secrets remain write-only.
- Test connection is available from the connection card, create form, and edit form.
- GCP connectors support service-account JSON for GCS, BigQuery, and Pub/Sub.
- Untested connectors (S3, Redshift, Azure Blob, Snowflake, Kafka, RabbitMQ) are hidden until live-tested; MongoDB is enabled after Atlas smoke tests.
- Workers belong to pools; a Default pool is created automatically, pools have min/max workers (min 0 scales to zero), and the Workers tab is merged into Pools.
- PostgreSQL, Redshift, and MySQL sources can pick table names from metadata and
  use an optional soft sample limit.
- Operations adds richer run details, filters, queue metrics, failure alerts, and
  a compact execution-history grid.
- The data preview dock is vertically resizable; output columns render as a list.
- Pipelines can be renamed from the Studio top bar; both pipelines and chains can be renamed in Designer.
- Join can select output columns from both input tables for the next node.
- System and Operations screens are redesigned for daily operations.
- Docker builds reuse one image and Cargo/BuildKit caches for faster rebuilds.
- Both AMD64 and ARM64 images are built on GitHub Actions.
- File source nodes take a CSV/Excel/JSON file directly from the local computer or a mounted `/data/local` path; uploads stream to disk up to 10 GB and the global Data Library has been removed. Full runs have no application row cap. CSV → stateless-transform → CSV/JSON chains stream in bounded chunks; other pipelines still materialise rows in memory (see STREAMING.md in the app repo).
- GCP connectors accept either an access token or service-account JSON.
- Full database runs read all rows up to the configured maximum; sample rows is preview-only.
- UI-created workers remain standalone containers.
- Operations history shows run dates and times directly above the grid.
- Queue-mode Run lets the operator choose a worker or create one when none is online.
- Worker pools autoscale from zero with CPU, memory and disk limits for manual runs and schedules.
- Removed the `ETL_MAX_ROWS` environment parameter; the engine uses a fixed row guard.

### 0.2.0 — 2026-10-28

- Deploy console with per-asset diff and deploy log.
- Kafka and Pub/Sub micro-batch streaming with checkpoints, ack, and dedupe.
- Excel, XML, MongoDB, JSON flatten/unnest, text tools, and window nodes.
- HTTP pagination/auth connectors and a reorganized node catalog.
- System page split into Server, Workers, and Logs tabs.
- Workers are created from the UI and retire cleanly outside Compose.

### 0.1.0 — 2026-10-24

- Initial ETL Studio image: Rust/axum backend, Rust/WASM UI, pipeline canvas,
  transformations, connectors, RBAC, scheduler, and Docker deployment.

## License

The ETL Studio application software is proprietary and is licensed under the
ETL Studio Proprietary License. Self-hosting is free of charge; redistribution,
resale, white-labeling, and hosted or managed service offerings require a
separate commercial license. The license text ships with the application image
at `/app/LICENSE`.

This documentation repository (setup guides, Compose examples, and screenshots)
is provided free to read and use for installing and operating ETL Studio under
the [ETL Studio Documentation License](LICENSE) (© 2026 Suryandi Wijaya).
Redistribution, modification, or inclusion of the documentation in another
product requires written permission.
