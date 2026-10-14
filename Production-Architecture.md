**Status:** reference architecture v1.8.10 (base 1.8.0 of 2026-09-30, changed since only through accepted ACRs). Implemented on two VMs, read-only release.
**Last updated:** 2026-10-14
**Pattern:** hexagonal (ports and adapters) core + fixed LangGraph safety skeleton + registered incident classes and strategies
**Full specification:** `brain/architecture/ARCHITECTURE.md` in [argus_production](https://github.com/agenticteam03/argus_production). This page is a summary; the specification wins when they differ. It changes only through an Architecture Change Record (ACR) in `brain/architecture/changes/`.

[[System Architecture]] shows what runs today; this page is the design and the rules it follows.

## What Argus is

Argus is a general SRE incident-diagnosis agent for servers and their containers. Its core is a fixed safety skeleton; its reach grows by **registering** incident classes, capabilities and diagnostic strategies, never by redesigning the core.

When an alert fires, a schedule ticks or an operator asks, Argus:

1. **Detects** deterministically, from fresh metrics, whether an incident exists and which registered class it belongs to.
2. **Recalls** the relevant runbook passages (and, later, similar past incidents).
3. **Investigates** with the strategy of that class: a fixed evidence plan, an LLM that requests narrow read-only capabilities, or both.
4. **Concludes** with a diagnosis or **escalates** to a human with the evidence.
5. **Records** the incident, its evidence, every decision and every read in durable, insert-only audit.

Proposing and executing remediations is part of the design, but **no write capability is released in v1.8**: Argus is read-only and humans remediate.

## Non-negotiable rules

1. The LLM may propose an action; it never has the authority to execute it.
2. No write capability ever executes without the explicit approval of an authenticated human.
3. A peer agent never holds write authority.
4. Every capability invocation passes through one guarded entry point, `InvokeCapability`.
5. A refusal is an observation, not a crash.
6. A trigger starts an investigation; it never bypasses detection or safety.
7. No diagnosis is claimed for an incident that matches no registered class.
8. A successful command is not recovery until fresh evidence confirms it.
9. A human approves one frozen proposal, not an intention.
10. When Argus cannot tell whether an action happened, it escalates instead of acting again.
11. Audit may never be skipped. Telemetry may be dropped.

## Key ideas

| Idea | Meaning |
|---|---|
| Fixed safety skeleton | Every investigation runs `detect → recall → investigate ⇄ act → record`; growth is registered around it |
| One guarded tool entry point | `InvokeCapability`: validate → budget → audit → policy → provider → redact → store evidence → audit result |
| Host-qualified targets | A target is always `host/kind:name`, for example `vm-166/container:argus-lab-api`; the same name on two hosts is two targets |
| Inventory | Hosts, executors, targets and dependencies come from `config/inventory.yaml` |
| Executors resolved per host | `executor + target host` gives the endpoint and credential; never fall back to another host |
| Evidence stored once | Insert-only evidence and audit records with host, executor and SHA-256 |
| Policy as data | `config/policy.yaml`: tool level, per-capability limits, inspection policy, write gate (empty) |
| Deterministic before AI | A healthy check, an unsupported report or stale metrics make no model call |

## Incident classes

A class describes a **symptom** the metrics show, not a cause; the cause is what the investigation finds. Each class is an `IncidentClassSpec`: a pure detector, its signals, runbooks, a strategy, tool tags and budgets. The architecture lists 20 classes aligned with the runbook library v1.1.0 (RB-001 to RB-021). **Eight are enabled** (see [[System Architecture]]); a class is enabled only when its detector exists, its scenario passes on the VMs and the §21.2 evaluation passes for it.

| Situation | Outcome | Model call |
|---|---|---|
| Nothing is wrong | `no_incident` | no |
| Something is reported but no class matches | `unsupported_escalated` after a fixed evidence pack; no diagnosis claimed | no |
| Metrics stale or missing | `undiagnosable`, escalated | no |
| A class matches | the class strategy concludes or escalates | yes, except `baseline` and `evidence_pack` |

**Strategies:** `model_loop` (the model chooses each read), `confirm_then_reason` (fixed confirming reads, then the model; ACR-0007), `baseline` (deterministic, used where it matches or beats the model; D-003) and `evidence_pack` (fixed reads, no model).

## Architectural style

| Mechanism | Answers | Examples |
|---|---|---|
| Use case + driving adapter | "The outside world starts or queries Argus." | HTTP API, CLI, scheduler, alert pull, worker |
| Port + adapter | "Argus code deterministically needs this dependency." | metrics, LLM, knowledge, inventory, store, audit |
| Capability under policy | "The model asked for this named operation. Is it permitted?" | container logs, host probes, network checks, database health |

Rule of thumb: **the outside world starts a use case; our code calls a port; the model requests a capability.** Import-boundary tests keep the domain free of frameworks, and the application layer never imports LangGraph, FastAPI or MCP.

## Deployment topology

Two VMs. Between them only port 22 is open, so the transport profile is **`restricted-ssh`** (ACR-0003).

| Host | Runs |
|---|---|
| **Host A, `vm-095`** | API, worker (with its MCP tools process), scheduler, PostgreSQL, the SSH tunnel sidecar, the UI edge; plus its own gateway, probes and monitoring as a light target host |
| **Host T, `vm-166`** | Lab workloads; Argus-owned read gateway, host, network and DB probes, exporter, node-exporter, cAdvisor, Prometheus and Alertmanager, all listening on `127.0.0.1` only |

- **Evidence path:** the worker reads vm-166 through `argus-v18-tunnel`, an `autossh` container that forwards to vm-166's loopback services over SSH. The tunnel account may only forward to the listed ports.
- **Trigger path:** alerts are **pulled**. Every 60 s the scheduler reads each host's Argus-owned Alertmanager (`/api/v2/alerts`) and creates incidents with the `fingerprint + startsAt` idempotency key. A firing alert on a target with an open incident is attached to it (correlation, ACR-0004); resolved alerts are recorded (ACR-0005). The push webhook remains for a future `private-network` profile.
- **Monitoring heartbeat:** each host's monitoring has a heartbeat; while it is lost nothing on that host is resolved and the loss alarms (ACR-0009).
- **No Docker socket for Argus.** Docker is read only through the read gateway's exact GET routes.
- **Human access:** the API and Swagger on `127.0.0.1:18000` through an SSH tunnel, and the read-only UI on public HTTPS behind the `argus-v18-ui` Nginx edge (ACR-0011).

## Investigation flow

```text
detect ─▶ recall ─▶ investigate ⇄ act ──▶ record
   │                       (one read per step,
   │                        checkpoint after each)
   └─ no class / stale ─▶ evidence_pack ─▶ record
```

- **Detection first.** Signals are named templates (`config/signals.yaml`); the model never writes PromQL. Each series is checked for freshness.
- **Budgets in code:** 8 steps and 2 reads per step per incident, a maximum per capability, and the LangGraph recursion limit derived from them.
- **Native tool calling** (OpenAI Responses API). The model sees only its class's reads, with `target` restricted to the incident's scope (the target and its declared dependencies), plus `conclude` and `escalate`. Anything else is an invalid decision and costs a step.
- **Untrusted text** inside evidence, reports and runbook passages is wrapped as data. One redactor removes secrets from everything that reaches the model, storage or a view.

## Durability and processes

- **api** only records requests in Postgres; **worker** is the only process that investigates; **scheduler** creates checks and pulls alerts. None depends on another being alive.
- The worker claims an incident with a lease. A worker that dies loses the lease and another run resumes from the **LangGraph checkpoint in Postgres**; a worker that cannot renew its lease stops its run.
- PostgreSQL 16 is the system of record: incidents, evidence, audit, run events, alert occurrences, checkpoints. Versioned migrations, snapshot-consistent backups verified by an isolated restore.

## Security

- **Humans** log in with a JWT (one user per developer). Tokens with `scope=read` are refused on every non-GET route; the public edge issues only read logins, audits and rate-limits failed logins.
- **Tool isolation:** reads run in an MCP tools process under UID `argus-tools`, the only identity that can read the executor tokens (ACR-0002). Tokens rotate without a restart.
- **Inspection policy:** file, journal and process reads are limited per target, with a built-in deny floor (secrets, keys, environment variables) the data cannot remove.
- **Write gate closed:** `write_gate.open` must be empty; a non-empty list refuses startup. A standing test checks it in every build and on both VMs.

## Observability

Today: insert-only audit, run events and the incident timeline in the UI. In review: self-hosted Langfuse tracing of each run with filtered metadata only (ACR-0013). Planned: Argus's own `/metrics`, JSON logs with `incident_id`, alerts on Argus itself. Telemetry never replaces audit.

## Accepted changes since 1.8.0

| ACR | Change |
|---|---|
| ACR-0001 | Read-only tokens for the UI |
| ACR-0002 | Tools process under its own UID, started through a sudo launcher |
| ACR-0003 | Transport profiles; `restricted-ssh` pulls alerts from an Argus-owned Alertmanager (closes D-001) |
| ACR-0004 | Alert correlation within the same episode |
| ACR-0005 | Resolution of pulled alerts |
| ACR-0007 | `confirm_then_reason` for `disk_pressure` |
| ACR-0008 | A stopped writer is a suspect in disk pressure |
| ACR-0009 | Monitoring heartbeat per host |
| ACR-0011 | Read-only UI on public HTTPS (Nginx on vm-095:443) |

Proposed: ACR-0010 (a combined capability may read the incident's own timeline), ACR-0012 (the UI may start an investigation; argus_production#151), ACR-0013 (self-hosted Langfuse; argus_production#150 and #152) and ACR-0014 (host metrics for the UI; argus_production#151).
