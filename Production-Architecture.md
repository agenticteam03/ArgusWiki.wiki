**Status:** Reference architecture, adopted 2026-09-28. Implemented and deployed on two hosts on 2026-09-29 with the write gate closed.
**Last updated:** 2026-09-30
**Pattern:** Hexagonal (ports and adapters) + ReAct loop + Human in the Loop
**Full specification:** `ARGUS-production-architecture.md` in the `ArgusAgent` repository. This page is a summary; the specification wins when they differ.

[[System Architecture]] shows the system as it is built today; this page is the design and the rules it follows.

## What Argus is

Argus is an incident-investigation and supervised-remediation agent for containerized workloads. When an alert fires, an operator asks, or a schedule ticks, Argus:

1. **Detects** deterministically, from fresh metrics, whether an incident exists and of which class.
2. **Recalls** similar past incidents and the relevant runbook passages.
3. **Reasons** with an LLM that gathers extra evidence through narrow, read-only diagnostic tools.
4. **Proposes** a remediation, which runs only after policy checks, explicit human approval and a re-check just before execution.
5. **Verifies** recovery against fresh evidence and **records** everything in durable, append-only audit.

Argus is not the monitoring system (Prometheus is), the LLM never holds execution authority, and the only remediation in scope is restarting a policy-approved container.

## Non-negotiable rules

1. The LLM may propose an action; it never has the authority to execute it.
2. A refusal is an observation, not a crash.
3. Any trigger can start an investigation, including a person asking about a problem they see. Alerts, manual checks and schedules go through detection first; a symptom reported by an operator can start a read-only investigation even when no detector confirms it. No trigger bypasses policy or safety.
4. A successful command is not recovery until fresh evidence confirms it.
5. A human approves one frozen proposal, not an intention. Any change needs a new approval.
6. When Argus cannot tell whether an action happened, it escalates to a human instead of acting again.
7. Audit may never be skipped. Telemetry may be dropped.

## Supported incident classes

| Detector class | Runbook | Typical remediation | State |
|---|---|---|---|
| `oom_restart_loop` | RB-002 | restart the affected container, if policy permits | implemented |
| `health_check_failed` | RB-003 | diagnose from logs and inspect; restart only if policy permits | implemented, runbook in draft |
| `dependency_unavailable` | RB-004 | diagnose the unreachable dependency; never restart the dependent service | pending |

## Architectural style

Three extension mechanisms that must not be mixed:

| Mechanism | Answers | Examples |
|---|---|---|
| Use case + driving adapter | "The outside world starts or queries Argus." | Alertmanager webhook, manual HTTP/CLI, scheduler |
| Port + adapter | "Argus code deterministically needs this dependency." | metrics, LLM, knowledge, memory, audit, notification |
| Capability under policy | "The model asked for this named operation. Is it permitted?" | logs, inspect, probes, restart |

Rule of thumb: **the outside world starts a use case; our code calls a port; the model requests a capability.**

```mermaid
flowchart TD
    INB["Driving adapters: HTTP / CLI / scheduler / worker"] --> APP[application]
    APP --> DOM[domain]
    APP --> PORTS[ports]
    APP --> POL[policy]
    ORCH["orchestration + LangGraph"] --> DOM
    ORCH --> PORTS
    ORCH --> POL
    ORCH --> DET[detectors]
    ORCH --> HARNESS["model-tool harness"]
    OUT[adapters/outbound] --> PORTS
    HARNESS --> CAT[ToolCatalogue]
    CAT --> MCP["tooling/mcp (stdio)"]
    MCP --> CAP[capabilities/registry]
```

The dependency rules are enforced by import-boundary tests: the domain imports no framework, the application layer never imports LangGraph, FastAPI or MCP, and `infrastructure/wiring.py` is the only module that assembles concrete adapters.

## Deployment topology

Exactly two servers, connected only by a WireGuard tunnel. Nothing is exposed to the public Internet.

| Host | Runs | Why |
|---|---|---|
| **Host A, Agent** | `argus-api`, `argus-worker`, `argus-scheduler`, PostgreSQL | Argus and its incident history survive a failure of the target host. |
| **Host T, Target + Monitoring** | monitored workloads, Prometheus, Alertmanager, node-exporter, cAdvisor, argus-exporter, Docker gateways, host and network probes | Monitoring stays beside what it observes; probes see the target's real context. |

```mermaid
flowchart TB
    HUMAN[Operator / Approver]
    MODEL["Models under evaluation: gpt-oss-20b / gpt-5.6-luna"]

    subgraph T["Host T — Target + Monitoring"]
      APP["workloads / lab-victim"]
      EXP["node-exporter / cAdvisor / argus-exporter"]
      PROM[Prometheus]
      AM[Alertmanager]
      READ[docker-read-gateway]
      RESTART[docker-restart-gateway]
      PROBES["host-probe / network-probe"]
      EXP --> PROM
      PROM --> AM
      PROBES --> APP
    end

    subgraph A["Host A — Agent"]
      API[argus-api]
      WORK[argus-worker]
      MCPS["MCP tools server (stdio child)"]
      SCHED[argus-scheduler]
      PG[(PostgreSQL)]
      API --- PG
      WORK --- PG
      SCHED --> API
      WORK -->|stdio MCP| MCPS
    end

    AM -->|authenticated webhook over WireGuard| API
    WORK -->|WireGuard| PROM
    MCPS -->|WireGuard| READ
    MCPS -->|WireGuard| PROBES
    WORK -. "after write gate only" .-> RESTART
    WORK --> MODEL
    HUMAN --> API
```

Two paths cross the tunnel and they are different responsibilities:

- **Trigger path:** Alertmanager on T posts to `POST /api/v1/alerts` on A. It is an inbound adapter. Argus answers 2xx only after the alert is stored durably; the worker investigates later.
- **Evidence path:** the worker on A queries Prometheus on T through `MetricsPort`. It is an outbound adapter, plain HTTP, never MCP.

Argus never gets the Docker socket. It reaches Docker only through two exact-route gateways on Host T: a read gateway with a fixed GET allowlist, and a restart gateway that accepts one route, one allowlisted target and a mandatory action ID, and keeps a journal of every action.

## Investigation flow

```text
detect ─▶ recall ─▶ reason ─▶ act ──(read tool)──────────────────────────▶ reason
   │                            ├─(conclude / escalate / budget)─────────▶ record
   │                            └─(propose remediation)─▶ propose_action ─▶ request_approval ─▶ await_approval
   ▼                                                                                          │
 record (no incident /                  precheck_action ◀──────────── approved ──────────────┤
         undiagnosable)                      │ ok              denied / expired / cancelled ─▶ record
                                             ▼
                                        execute_write ─▶ verify ─▶ record
```

- **Detection first.** For alerts, manual checks and schedules, a healthy target ends the run with no model call. Stale or unavailable metrics fail closed as `undiagnosable`.
- **Operator-reported symptoms.** An authenticated operator can describe a problem no alert reports (for example "the app cannot reach its database"). Argus investigates it even if no detector fires, but read-only: the symptom enters the context as evidence, remediation is not offered, and the token budget is half of the normal one. If a detector confirms a class during the run, the normal flow applies.
- **Budgets are enforced in code**, not by the model: steps per incident, tokens per incident and a global daily cost.
- **Context assembly** has a fixed budget per block, keeps provenance for every piece of evidence and drops blocks in a documented order. Nothing is truncated silently.
- **One redactor** removes secrets from everything that goes to the model or to a view.
- **The model decides through native tool calls.** Read tools come from the catalogue; three decision tools (`propose_remediation`, `conclude`, `escalate`) are never executed, only converted into typed decisions. Anything else is an invalid decision and costs a step.

## Safety: write gate and human approval

- **Write gate, closed by default.** While closed, policy denies every write, the model is not offered a remediation tool, the worker holds no restart credential and the restart gateway is not running. Opening it is a reviewed deployment change, never a runtime toggle.
- **Frozen proposals.** A remediation is an immutable proposal identified by a digest. The approver answers that exact digest; any change needs a new approval.
- **Durable pause and resume.** The approval request leaves through an outbox, the answer is stored as a resume intent, and resuming is idempotent.
- **Precheck before acting.** Just before the restart, Argus re-checks the digest, that the incident is still open, policy, the container identity, the evidence version and the expiry.
- **Action ledger.** Every action is `attempting`, then `confirmed`, `failed` or `indeterminate`. An uncertain result is reconciled against the gateway journal. If it still cannot be established, the action stays `indeterminate`, the incident escalates and the target stays locked until a person releases it. There is never a second restart on assumption.
- **Fresh verification.** Recovery counts only with a metric sample newer than the action.

## Persistence, security and observability

- **PostgreSQL 16** holds intake, incidents, proposals, approvals, actions, audit and graph checkpoints. The runtime role cannot rewrite audit rows; the owner role is used only for versioned, checksum-verified migrations.
- **Identities.** Bearer tokens carry a role (`viewer`, `operator`, `approver`, `service`) and approvers have a target scope. A caller who may not read an incident gets a 404, and the attempt is audited.
- **Tool isolation.** Read tools run in a child process under its own UID, which is the only one able to read the read-gateway and probe credentials.
- **Observability.** Argus exposes Prometheus metrics, writes structured JSON logs with the incident ID, and is watched by four alert rules on Host T. Langfuse tracing is not implemented yet. Telemetry never replaces audit.

## Current state (2026-09-30)

| Area | State |
|---|---|
| Two-host deployment over WireGuard | done, 2026-09-29 |
| Alert intake, correlation, scheduling policy | done |
| Detectors and runbooks RB-002, RB-003 | done (RB-003 runbook in draft) |
| Capability catalogue (13 read tools plus restart) over stdio MCP | done |
| Human approval, action ledger, restart gateway with journal | done, behind the closed write gate |
| Roles and per-role incident views | done |
| Metrics, JSON logs, four alerts on Argus | done |
| Evaluation framework (40 cases, thresholds) | done; runbook retrieval recall@3 is below its threshold |
| RB-004 `dependency_unavailable` | pending |
| Opening the write gate | pending the release criteria |
| Langfuse tracing | not implemented yet |
| Incident UI, watchdogs | pending |

Decisions behind this architecture, and the ones still open, are listed in [[Technical Decisions]].
