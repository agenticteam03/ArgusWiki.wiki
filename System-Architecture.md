**Status:** v1.8 (architecture 1.8.10), as built and deployed on both VMs on 2026-10-14 (`main` of `argus_production`). Read-only: the write gate is closed.
**Last updated:** 2026-10-14
**Pattern:** fixed LangGraph safety skeleton on a hexagonal (ports and adapters) core, deterministic detection before any model call

This page shows the system as it runs today. The rules behind it are in [[Production Architecture]] and the decisions in [[Technical Decisions]]. The authoritative text is `brain/architecture/ARCHITECTURE.md` in the [argus_production](https://github.com/agenticteam03/argus_production) repository; when this page and that file differ, the file wins.

## System flow

Solid lines run today. Dotted lines are in review (Langfuse tracing, starting an investigation from the UI).
The worker's exact LangGraph node topology is shown in [The investigation graph](#the-investigation-graph) below.

```mermaid
flowchart TD
    subgraph T ["vm-166 - Host T: target + monitoring (Argus services on 127.0.0.1 only)"]
        APP[Lab workloads<br/>argus-lab-*]
        EXP[argus-v18-exporter<br/>node-exporter / cAdvisor]
        PROM[Prometheus]
        AM[Alertmanager]
        RG[read-gateway<br/>exact GET routes]
        PRB[host-probe / network-probe / db-probe]
        APP --> EXP --> PROM --> AM
    end

    subgraph A ["vm-095 - Host A: the agent (+ a light target host)"]
        UI[argus-v18-ui<br/>Nginx edge :443, React app]
        API[argus-v18-agent<br/>API, FastAPI]
        SCH[argus-v18-scheduler<br/>cron checks + alert pull every 60 s]
        PG[(argus-v18-postgres<br/>incidents, evidence, audit,<br/>run events, checkpoints)]
        subgraph W [argus-v18-worker - LangGraph]
            D[detect<br/>pure detectors]
            R[recall<br/>runbooks]
            I[investigate<br/>class strategy]
            ACT[act<br/>one read per step]
            REC[record]
            TOOLS[MCP tools process<br/>UID argus-tools]
        end
        TUN[argus-v18-tunnel<br/>autossh, port 22]
        LOC[vm-095's own gateway, probes,<br/>Prometheus, Alertmanager]
    end

    H[Operator<br/>browser / CLI]
    LLM[OpenAI gpt-5.6-luna<br/>Responses API]
    LF[Langfuse<br/>self-hosted, in review]

    H -->|HTTPS login| UI --> API
    H -->|SSH tunnel: API, CLI| API
    API --> PG
    SCH --> PG
    SCH -->|pull /api/v2/alerts| TUN
    SCH --> LOC
    PG -->|claim with lease| D
    D -->|healthy / stale: no model| REC
    D --> R --> I
    I <--> LLM
    I --> ACT --> TOOLS
    TOOLS --> LOC
    TOOLS --> TUN
    TUN -->|SSH -L| RG
    TUN --> PRB
    TUN --> PROM
    TUN --> AM
    ACT -->|observation| I
    I -->|conclude / escalate| REC --> PG
    W -.->|filtered OTLP traces| LF
    UI -.->|start investigation, ACR-0012| API
```

## Components

| Component | Where | What it does | State |
|---|---|---|---|
| `argus-v18-agent` (API) | vm-095 | Login (JWT), incident, event, evidence and escalation reads, `POST /api/v1/investigations`, the private alert webhook. Writes the request to Postgres and answers; it never investigates | running |
| `argus-v18-worker` | vm-095 | Claims queued incidents with a lease (300 s, renewed every 100 s) and runs the LangGraph graph; resumes a crashed run from its checkpoint | running |
| MCP tools process | vm-095 | Runs every read under its own UID `argus-tools`, the only one that can read the executor tokens (ACR-0002) | running |
| `argus-v18-scheduler` | vm-095 | Cron checks (`deploy/scheduler/schedules.yaml`, one per slot) and the alert pull from each host's Alertmanager every 60 s; never calls the model | running |
| `argus-v18-postgres` | vm-095 | PostgreSQL 16, system of record, migrations `001` to `006`; backups verified by restore | running |
| `argus-v18-ui` | vm-095 | Nginx edge on `:443` (public, ACR-0011) or `127.0.0.1:18010` (loopback): the React app and only the UI contract's API routes, read-only logins, rate limits | running, public since 2026-10-14 |
| `argus-v18-tunnel` | vm-095 | `autossh` sidecar: the only path to vm-166, local forwards over port 22 to services that listen on vm-166's loopback | running |
| read-gateway, host-probe, network-probe, db-probe | both VMs | Fixed, allowlisted read routes per role, each with its own token; no shell, never the Docker socket for the agent | running |
| exporter, node-exporter, cAdvisor, Prometheus, Alertmanager | both VMs | Argus-owned monitoring per host; signals are named templates in `config/signals.yaml` | running |
| Language model | external | OpenAI `gpt-5.6-luna` through the Responses API with native tool calling | in use |
| Langfuse | vm-095 | Self-hosted tracing of every run, filtered metadata only | in review (ACR-0013, argus_production#150 and #152) |

## The investigation graph

```mermaid
flowchart TD
    START([START]) --> detect
    detect -.-> recall
    detect -.-> evidence_pack
    detect -.-> record
    recall --> investigate
    investigate -.-> act
    investigate -.-> investigate
    investigate -.-> record
    act -.-> act
    act -.-> investigate
    evidence_pack -.-> evidence_pack
    evidence_pack -.-> record
    record --> END([END])
```

This diagram is the topology exported from Argus's compiled `GraphRunner.graph` with LangGraph's `get_graph().draw_mermaid()`. Unlike the dotted lines in the system flow above, **dotted arrows here are conditional routes implemented today**; solid arrows are unconditional. The diagram shows every permitted transition, not the path taken by a particular incident. An incident's run events record its actual node sequence, and the worker checkpoints the graph after each completed node so an interrupted investigation can resume.

- **detect** asks Prometheus for the class signals and runs pure detectors. Stale data gives `undiagnosable`, never "healthy".
- **recall** retrieves runbook passages (TF-IDF) for the class and its branches, recording version and hash.
- **investigate** runs the class strategy: `model_loop`, `confirm_then_reason`, `baseline` or `evidence_pack`.
- **act** runs one read per graph step, with a checkpoint after each, so a crash never repeats a read.
- **record** stores the outcome (`diagnosed`, `no_incident`, `unsupported_escalated`, `undiagnosable`, ...) and closes or escalates.
- Budget per incident: 8 steps and 2 reads per step, plus a maximum per capability in `config/policy.yaml`.

## Incident classes enabled

| Class | Family | Runbook | Strategy | Scenario (5 runs each) |
|---|---|---|---|---|
| `container_restart_loop` | stability | RB-001, RB-008 | model_loop | SC-01, SC-02 |
| `health_check_failed` | availability | RB-002 (branch RB-003) | model_loop | evaluation cases only |
| `dependency_unavailable` | dependency | RB-003 (branches RB-004, RB-009) | baseline (D-003) | SC-03, SC-07 |
| `postgresql_connection_exhaustion` | database | RB-004 | model_loop | SC-04 |
| `disk_pressure` | saturation | RB-005 | confirm_then_reason (ACR-0007) | SC-05 |
| `cpu_saturation` | saturation | RB-006 | model_loop | SC-06 |
| `nginx_upstream_failure` | availability | RB-015 | baseline (D-003) | SC-08 |
| `monitoring_blind_spot` | platform | RB-014 | evidence_pack | SC-10 |

Every scenario (H-1/H-2, SC-01 to SC-12 and the identity proof) ran five times on the VMs; all passed 5/5 except SC-12 (4/5, miss explained). The runbook library has 21 runbooks (RB-001 to RB-021); all are still `draft`.

## Read tools

40 read-only capabilities, all through `InvokeCapability` (validate, policy, audit, run, redact, store evidence with SHA-256, audit the result):

- **Container:** list, status, resources, logs, health, events, processes, detailed and searched logs, Docker disk use.
- **Host:** CPU, memory, uptime, disk, load, top CPU and memory processes, kernel OOM records, I/O, directory sizes, sockets, files and service configuration under the inspection policy, journal, process details.
- **Network:** DNS, TCP, HTTP, connectivity between two containers.
- **Metrics:** memory, restart, CPU, disk and network histories; baseline comparison.
- **Knowledge and analysis:** runbooks, prior incidents, diagnostic snapshot, request path trace, database health.

Several of them (T-0036 to T-0040 and some T-0019 verbs) are deployed but offered to no class yet; offering them, with evaluation cases, is the next step.

## Not built yet

- Any write action. There is no write capability, no approval flow and no restart gateway; `write_gate.open` must stay empty or Argus refuses to start.
- Langfuse tracing and starting an investigation from the UI are in review.
- Notifications to a team channel (escalation routing exists as data in `config/routing.yaml`).
- Argus's own `/metrics` and an external `AgentDown` receiver.
- The other 12 incident classes of the architecture.

## Changes since v1.0 (2026-09-30)

| v1.0 (prototype) | v1.8 today |
|---|---|
| Two hosts joined by WireGuard | Restricted SSH tunnel over port 22, the only port open between the VMs (ACR-0003) |
| Alertmanager pushes a webhook to Argus | The scheduler pulls each host's Argus-owned Alertmanager every 60 s; correlation and resolution per §6.4 |
| Restart path built behind a closed gate | Read-only release: no write capability, no approvals |
| 2 classes, 13 read tools | 8 classes, 40 read tools, tools in their own process |
| gpt-oss-20b and gpt-5.6-luna under evaluation | gpt-5.6-luna; 55 cases x 5 trials, 0.97 |
| HTTP API and CLI | Plus a read-only web UI on public HTTPS |
