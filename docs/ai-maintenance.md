# When the AI engineer leaves

**How to keep an AI-built data platform in production after the person who
prompted it is gone — and where ETL Studio fits.**

> Short version: AI accelerates *building*. Production is about *operating*:
> knowing what runs, changing it safely, recovering it, and explaining what
> happened. If only one person can do that, the platform is not in production —
> it is a demo with uptime. ETL Studio is built so the people who own the data
> can run, inspect and change their pipelines without the person who prompted
> the AI.

## The problem is not the code

When a team "codes with AI", the usual bus-factor risk looks different from a
classic code handover:

- the prompts and the reasoning behind them live in one person's chat history;
- the AI engineer knows which provider key to use, which model created which
  pipeline, and which generated pieces were reviewed — and which were not;
- pipeline definitions, credentials and schedule state live on a laptop or in
  a personal account;
- the runbook is a conversation, not a document;
- when something fails at 02:00, only that person knows how to retry it, where
  the logs are and which knob is safe to touch.

The code may keep running after the AI engineer resigns. What disappears is the
ability to change it, recover it, and answer for it. That is a production
problem, not an AI problem.

## Two questions, two different owners

1. **Who maintains the software?** This is a software-engineering question —
   tests, specs, version control, dependencies, upgrades. AI-generated code
   needs the same ownership as any other code.
2. **Who operates the data pipelines?** This is an operations question —
   monitoring, scheduling, changing a mapping, rotating a credential,
   recovering a failed run. This work does not have to depend on a software
   engineer — let alone an AI engineer.

ETL Studio is aimed at question 2. It is **not** an AI code-maintenance tool and
does not replace a software engineer for changes to ETL Studio's own source
code. It removes the single-person dependency from the *data-operations layer*:
the part that has to keep working every day after the builder has left.

## Where ETL Studio reduces the bus factor

| Risk when the AI engineer leaves | What ETL Studio provides |
|---|---|
| "Nobody knows which pipelines exist." | One Home page with folders, pipelines and chains; search; per-environment views. Assets are saved as readable pipeline definitions, not hidden in chat history. |
| "Nobody can change a pipeline." | Drag-and-drop Studio, node inspector with descriptions and config, preview per node, auto-layout; the same definitions stay readable as JSON. Changes can be made by data analysts, not only by the person who prompted the AI. |
| "Only the AI engineer knows how the pipeline works." | The canvas, node labels, ports and inline descriptions show the graph; preview shows sample output per node; runs show per-node row counts, logs and errors. |
| "Schedules only run on someone's laptop." | Schedules are stored and evaluated by the server, with a separate scheduler service and worker pools; cron uses the schedule's own timezone (default UTC). Workers can run as standalone containers. |
| "What happened last night?" | Run history and job history, per-node status, durations and row counts, live progress, run cancel/stop; Operations shows queues, workers, retries and dead letters. |
| "The credentials were in their password manager." | Connections are stored encrypted (AES-256-GCM), are write-only in the UI, and are not written into pipeline files. Roles and folder ACLs let you hand over access without sharing one account. |
| "An edit broke production." | Environments (development/test/production) and a deploy flow copy assets between them; validation runs before save/run; destructive database/Iceberg sink modes are staged and swapped atomically; historical runs and outputs stay inspectable. |
| "A failed run went unnoticed." | Retry and dead-letter handling, job retry/cancel from Operations, and the Notify node for chat channels (Telegram; see current release notes for channel status). |
| "We cannot leave because the app depends on their AI subscription." | The AI builder is optional. The runtime — pipelines, transforms, scheduler, workers, previews, runs — is local and does not call an LLM. Removing or rotating an LLM key disables only "Build with AI". |
| "We need to move or restore the installation." | Backups use the workspace data volumes and an optional PostgreSQL mirror; the System page includes export/import of pipeline and server settings. The setup guide documents backup and upgrade paths. |

Not every item above is an "AI feature". That is the point: the platform's
usefulness after an AI engineer leaves comes from being a complete, operable
system with a UI, roles, environments, schedules and run history — not from the
model that helped write a pipeline.

## What ETL Studio does not solve

- **Maintaining the application source itself.** ETL Studio is distributed as a
  self-hosted image with the source kept private; the vendor owns that
  maintenance. If your team adds custom Rust code, connectors or patches, you
  still need a software engineer for that code.
- **Correctness of AI-generated pipelines on its own.** "Build with AI" produces
  a draft from existing node types; a data owner must still review the
  transformation, check the data contract and preview results before relying
  on it in production.
- **Your data model and business definitions.** The tool can show and run
  pipelines; it cannot know which revenue definition is correct.
- **Your LLM provider relationship.** API keys, quotas, regional rules and
  model deprecations remain your responsibility — for the optional AI builder
  only.
- **Organisation and process.** Two admins, a shared credential vault, an
  on-call name and a reviewed runbook are decisions only you can make.

## Handover checklist (the AI engineer's last week)

Use this as an exit checklist. Treat every item as a test a second person must
pass without asking the departing engineer.

### Access and ownership

- [ ] At least **two named administrators** can sign in and manage users,
  roles, connections and server settings — not a shared personal login.
- [ ] Review users, groups and roles; remove the AI engineer's personal
  account after the handover; give remaining owners roles with only the
  permissions they need.
- [ ] Transfer ownership of infrastructure accounts: host/Docker, DNS,
  registry, database servers, cloud projects and (if used) the LLM provider
  account and billing.
- [ ] Transfer the container image pull credentials and the deployment
  environment / `.env` configuration to the team's secret vault.
- [ ] Keep the connection encryption key (`secret.key` / `ETL_SECRET_KEY`)
  safe and backed up: without it the saved connections cannot be decrypted.
  Do not regenerate it casually.

### Artefacts

- [ ] Export/inventory every pipeline, chain, folder, schedule, environment and
  connection — including which environment owns it.
- [ ] Confirm the backup covers the data volumes (`etl-data`, PostgreSQL if
  used) and test a **restore on a clean machine**, not just "the backup ran".
- [ ] Save the runbook in the team's documentation, not in chat: start/stop,
  upgrade, rollback, health check, worker creation, backup/restore, where logs
  live, how to retry a failed job and replay a dead letter.
- [ ] Record data-owner contacts for each dataset/pipeline and the incident
  escalation path.

### Prove it works — the "AI engineer is gone" test

Run these with the departing engineer unavailable:

- [ ] A non-AI analyst opens a pipeline, edits a mapping, previews the node,
  saves it and runs it.
- [ ] A scheduled run fires on its own; a failed job is retried; a canceled
  job stays canceled.
- [ ] A failed run's error and logs can be found from Operations without help.
- [ ] Restore a backup into a fresh installation and sign in; confirm the
  pipeline, schedule, connection and history are present.
- [ ] Disable/remove the LLM provider key: all running, scheduling, preview and
  monitoring still work (only "Build with AI" is unavailable).
- [ ] Follow the runbook to upgrade the image and roll back to the previous
  image digest.
- [ ] A deploy from development to production is reviewed and visible in the
  audit trail.

If any box is unchecked, the platform still depends on one person — keep it
out of production until it is closed.

## Why this is a tool for the problem, not just a slogan

AI coding tools optimise for producing code quickly. A production data
platform has to optimise for the day when the person who prompted it is not
there. ETL Studio puts the operational surface — the pipeline definitions,
previews, schedules, workers, roles, environments, run history and recovery —
in the hands of the team that owns the data.

The goal is not "no engineers". The goal is **no single point of failure in
day-to-day data operations**: the AI engineer can leave, the AI provider can
change its pricing, and the business still knows what runs, can change it, and
can explain what happened.
