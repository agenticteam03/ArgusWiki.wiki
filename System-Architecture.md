**Status:** v1.0 — as built and deployed on 2026-09-29. Restart path built but disabled (write gate closed).
**Last updated:** 2026-09-30
**Pattern:** ReAct + HITL on a hexagonal (ports and adapters) core

This page shows the system as it runs today. The rules and rationale behind it are in [[Production Architecture]] and [[Technical Decisions]].

## System flow

Solid lines are running today. Dotted lines are not active: the restart path is built and tested but switched off until the write gate opens, and Langfuse tracing is not implemented yet.

```mermaid
flowchart TD
    subgraph T [Host T - Target and Monitoring]
        A[App under test<br/>Docker containers] --> X[cAdvisor / node-exporter<br/>argus-exporter]
        X --> B[Prometheus<br/>alert rules]
        B --> C[Alertmanager]
        RG[docker-read-gateway<br/>exact GET routes]
        PR[host-probe / network-probe]
        WG[docker-restart-gateway<br/>one route + action journal]
    end

    subgraph Agent [Host A - Argus, Python]
        D[API - FastAPI<br/>webhook, manual trigger, approvals]
        Q[(PostgreSQL<br/>intake, incidents, approvals,<br/>actions, audit, checkpoints)]
        S[Scheduler]
        subgraph W [Worker - LangGraph]
            E[Detect<br/>deterministic detectors]
            R[Recall<br/>runbooks TF-IDF + past incidents]
            F[Reason<br/>LLM with native tool calls]
            G[Act<br/>policy check + audit]
            M[MCP tools server<br/>stdio child, own UID]
            P[Propose + await approval]
            V[Precheck, execute, verify]
            Z[Record<br/>outcome + escalation]
        end
    end

    L[Models under evaluation<br/>gpt-oss-20b / OpenAI gpt-5.6-luna]
    LF[Langfuse tracing<br/>not implemented yet]
    H[Human<br/>operator / approver]

    C -->|authenticated webhook<br/>WireGuard| D
    H -->|HTTP API / CLI| D
    S --> Q
    D --> Q
    Q --> E
    B -->|metrics over HTTP<br/>MetricsPort| E
    E -->|incident found| R
    E -->|healthy: no model call| Z
    R --> F
    F <--> L
    F --> G
    G --> M
    M -->|WireGuard| RG
    M -->|WireGuard| PR
    G -->|observation| F
    F -->|conclude / escalate| Z
    Z --> Q

    F -.->|propose restart| P
    P -.->|approval request| H
    H -.->|approve exact proposal| P
    P -.-> V
    V -.->|WireGuard| WG
    V -.-> Z

    B -->|scrapes Argus metrics| D
    F -.->|traces| LF
```

## Components

| Component | Where | What it does | State |
|---|---|---|---|
| Prometheus, Alertmanager, cAdvisor, node-exporter | Host T | Collect metrics, evaluate alert rules, send alerts to Argus | running |
| argus-exporter | Host T | Publishes `oom_killed`, last exit code, restart count, health status | running (health metric not yet published on T) |
| docker-read-gateway | Host T | Only allowlisted GET routes for `lab-*` containers | running |
| host-probe, network-probe | Host T | Fixed diagnostic verbs from the target's own context, no shell | running |
| docker-restart-gateway | Host T | One restart route, one target, mandatory action ID, journal | built, stopped |
| argus-api | Host A | Alert webhook, manual trigger, incident view by role, approvals, `/metrics` | running |
| argus-worker | Host A | Claims intake and runs the LangGraph investigation | running |
| MCP tools server | Host A | Child process of the worker; the only one that can read the read credentials | running |
| argus-scheduler | Host A | Submits scheduled checks; never runs the graph | running |
| PostgreSQL 16 | Host A | All durable state; audit is append-only for the runtime role | running |
| Language model | external | Two models under evaluation: gpt-oss-20b (through the course gateway) and OpenAI gpt-5.6-luna. Final choice not made | in evaluation |
| Langfuse | Host A | Traces of every agent step | not implemented yet |

## What Argus can do today

- Detect and diagnose two incident classes: OOM restart loop (RB-002) and failed health check (RB-003).
- Use 13 read-only tools chosen by the model: container stats, logs, inspect and restart state; host memory, CPU, processes and disk; DNS, TCP, HTTP and port checks; Docker networks.
- Correlate repeated or related alerts into one incident and limit investigations by concurrency, age, daily cost and cadence.
- Conclude with a diagnosis or escalate with evidence, and record every step in audit.

## Built but switched off

- Restarting a container. The proposal, human approval, precheck, action ledger and verification are implemented and tested, but the write gate is closed: the model is not offered a remediation, the worker has no restart credential and the restart gateway is stopped.

## Not built yet

- RB-004, unavailable dependency.
- Notifications to Slack or email; approval requests are read from the API or the worker log.
- Langfuse tracing of agent runs. It is part of the plan and not implemented yet.
- Web UI, and pipeline and agent watchdogs with an external receiver.

## Changes since draft v0.1 (2026-09-14)

| Draft v0.1 | Today |
|---|---|
| One agent box next to the app | Two hosts joined by a WireGuard tunnel |
| Webhook receiver feeds an evidence collector | Webhook only stores the alert; a worker investigates; deterministic detection runs before any model call |
| Qwen2.5-7B + runbooks/RAG | gpt-oss-20b and OpenAI gpt-5.6-luna under evaluation; runbooks retrieved with TF-IDF |
| LangFuse traces every step | Prometheus metrics, JSON logs and append-only audit are in place; Langfuse tracing not implemented yet |
| Execute action (planned) | Built behind a closed write gate, with approval bound to an exact proposal |
| History / audit log | PostgreSQL with append-only audit and an action ledger |
