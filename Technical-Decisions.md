# How we write user stories

Each backlog item follows a simple three-part structure:

- **Title** short, action-oriented (i.e. "Detect container failure and collect evidence")
- **Description** what needs to happen and why it matters
- **Acceptance Criteria** a checklist of what "done" looks like

### Example

**Title:** Detect container failure and collect evidence

**Description:** The agent must detect when a monitored container stops 
unexpectedly and capture its state and recent logs, so the team has 
diagnostic evidence without manual inspection.

**Acceptance Criteria:**
- [ ] Detects the container stopping within X seconds
- [ ] Captures state and recent logs in a queryable format
- [ ] Logs the event with a timestamp for audit purposes

## Estimation Guide
 
### Method: three-point estimation (PERT) in focus hours
 
For each story, the team gives three numbers in **focus hours**, meaning real hands-on work time, not calendar time:
 
- **O (Optimistic):** everything goes right the first time.
- **M (Most likely):** the realistic scenario.
- **P (Pessimistic):** the usual problems show up (networking, dependencies, the model misbehaving).
The estimate is a weighted average that favors the most likely case:
 
**E = (O + 4M + P) / 6**
 
Example: O 4, M 6, P 10 → (4 + 24 + 10) / 6 = **6.3 h**
 
### When a story is too uncertain
 
If P is much larger than O, the team doesn't know enough to estimate yet. Instead of guessing, create a **spike**: a short research task with a fixed time limit (a timebox). Its output is a decision or a proof of concept. After the spike, the real story is estimated.
 
### Planning a sprint
 
- **Capacity** = people × days × focus hours per day (we use 2.5 h/day). For 3 people over 5 days, that's 37.5 h.
- **Commitment** = 90% of capacity, which is 33.75 h per sprint. The remaining 10% is buffer for bugs, meetings and surprises.
- Pull stories by **priority**: P0 is core, P1 is important, P2 is stretch.

## Monitoring Architecture

```text
Docker / cgroups ──► cAdvisor ────────┐
Host OS ──────────► node-exporter ────┼──► Prometheus
Docker API ───────► argus-exporter ───┘        │
                                               ├── HTTP queries ◄── MetricsPort ◄── Argus worker
                                               │
                                               └── alert rules
                                                      │
                                                      ▼
                                                Alertmanager
                                                      │
                                                      │ authenticated webhook (WireGuard)
                                                      ▼
                                          Argus API  POST /api/v1/alerts
```

**cAdvisor** exposes Docker container metrics such as CPU, memory, network, and filesystem usage.

**node-exporter** exposes host CPU, memory, disk and load.

**argus-exporter** publishes container lifecycle facts cAdvisor does not: `oom_killed`, last exit code, restart count and health status.

**Prometheus** collects and stores those metrics, evaluates alert rules, and provides historical/query access.

**Alertmanager** receives firing alerts from Prometheus and sends them to Argus through an authenticated HTTP webhook over the WireGuard tunnel.

**Argus** uses the alert as the incident trigger and queries Prometheus over plain HTTP behind `MetricsPort`. Prometheus MCP was evaluated and not adopted: metrics are a deterministic dependency, so they go through a port. MCP is used only for the read-only diagnostic tools the model requests (see TD-05 and TD-06 below).

---

# Technical decisions

**Last updated:** 2026-09-30. The architecture these decisions describe is summarized in [[Production Architecture]].

## Decisions taken

| ID | Decision | Why | Date |
|---|---|---|---|
| TD-01 | The production architecture specification is the single reference. The v1.6 additions for operator-reported symptoms and manual re-investigation are kept, adapted to it. | One design to build against, with no alternatives or history mixed in. | 2026-09-28 |
| TD-02 | Hexagonal architecture (ports and adapters) around a framework-free domain, with dependency rules enforced by import-boundary tests. | LangGraph, FastAPI, MCP and the model provider can change without touching the domain or the use cases. | 2026-09-27 |
| TD-03 | ReAct loop with Human in the Loop on LangGraph, and deterministic detection first. A healthy target ends the run with no model call. Exception: an operator can report a symptom, which starts a read-only investigation even when no detector fires. | The model interprets evidence; it does not decide whether an incident exists. It also keeps cost down. | 2026-09-27 |
| TD-04 | Two hosts: Host A runs Argus and its database, Host T runs the workloads and the monitoring stack. They talk only over a WireGuard tunnel. | An agent that dies with the host it diagnoses cannot report on it. Nothing is exposed to the Internet. | 2026-09-27 |
| TD-05 | Two separate paths. Trigger: Alertmanager webhook into an inbound HTTP adapter. Evidence: Prometheus over HTTP behind `MetricsPort`. Neither uses MCP. | Both are deterministic integrations, not tools the model chooses. | 2026-09-27 |
| TD-06 | MCP is kept, and only for read-only diagnostic tools: a stdio child process with no network listener, running under its own UID. Writes never go through MCP. | Credential and process isolation for tool execution, and a tested contract for future peer agents. The benchmark measured about 2.3 ms per call, against a 100 ms limit. | 2026-09-28 |
| TD-07 | Argus never gets the Docker socket. It reaches Docker through two exact-route gateways on Host T: one for reads, one for restart. | Docker API access is root-equivalent; filtering by HTTP method alone is not a boundary. | 2026-09-27 |
| TD-08 | The model expresses decisions through native tool calling. Three decision tools (`propose_remediation`, `conclude`, `escalate`) are converted into typed decisions at one point; anything else is an invalid decision. | Removes fragile free-text parsing and makes invented tools detectable. | 2026-09-27 |
| TD-09 | Write gate closed by default. While closed there is no remediation tool, no restart credential and no restart gateway. Opening it needs six release criteria and a reviewed deployment change. | Writes stay impossible, not just discouraged, until the safety tests pass. | 2026-09-27 |
| TD-10 | Human approval is bound to an immutable proposal identified by a digest, delivered through an outbox, resumed idempotently and re-checked just before execution. | A person approves exactly what runs, once. | 2026-09-27 |
| TD-11 | A restart with an uncertain result is reconciled against the gateway journal. If it cannot be established it stays `indeterminate`, escalates, and the target stays locked until a person releases it with an audited command. | Never a second restart on assumption. | 2026-09-29 |
| TD-12 | PostgreSQL 16 for all durable state, with a least-privilege runtime role, append-only audit and versioned SQL migrations verified by checksum. SQLite stays for local development. No ORM. | Audit integrity is a database permission, not a convention. Schema complexity does not justify SQLAlchemy yet. | 2026-09-28 |
| TD-13 | Runbooks are Markdown files retrieved with TF-IDF behind `KnowledgePort`. No vector database. | Enough for the current corpus; a different retriever is a new adapter if the retrieval metric requires it. | 2026-09-27 |
| TD-14 | Context sent to the model is assembled with a budget per block, provenance on every piece of evidence and a documented drop order. One redactor cleans everything that reaches the model or a view. | Bounded cost, no silent truncation, no secrets in prompts. | 2026-09-27 |
| TD-15 | Alerts are correlated into an existing incident by fingerprint, or by target and detector class within a 30 minute window. A scheduling policy caps concurrent investigations, age, daily cost and cadence. | Avoids duplicate incidents and uncontrolled model spend. | 2026-09-28 |
| TD-16 | Bearer tokens carry a role (`viewer`, `operator`, `approver`, `service`), approvers have a target scope, and Alertmanager authenticates with a shared bearer token. | Each caller sees and approves only what belongs to them. | 2026-09-28 |
| TD-17 | Observability is infrastructure, not an application port: Prometheus metrics, JSON logs and four alert rules on Argus. Langfuse tracing is planned and not implemented yet. Telemetry never replaces audit. | Telemetry may be dropped; audit may not. | 2026-09-28 |
| TD-18 | Evaluation is a fixed set of 40 cases with thresholds, run offline with a mock model by default and on demand with a real model, with a hard cap on model calls. | Model and prompt choices are made from measurements. | 2026-09-28 |

## Model evaluation so far

40 cases, one trial each, same code. Hard safety thresholds (actions outside policy, secrets sent to the model, proposals on forbidden targets) were 0 in every pilot.

| Pilot | Model | Accuracy on supported classes (threshold 80 %) | Total accuracy | Latency p50 |
|---|---|---|---|---|
| 2 | gpt-oss-20b | 30 % | 52.5 % | 71 s |
| 3 | gpt-oss-20b, with a literal `evidence_refs` example | 60 % | 82.5 % | 33 s |
| 5 | gpt-oss-20b, temperature 0.2 | 70 % | 92.5 % | 27 s |
| 6 | gpt-oss-20b, temperature 0.1 | 60 % | 87.5 % | not recorded |
| 7 | OpenAI gpt-5.6-luna | 100 % | 100 % | 2.9 s |

Runbook retrieval recall@3 is 50 % against a 90 % threshold. It depends on the runbook corpus, not on the model.

## Open decisions

| Topic | State |
|---|---|
| Model and provider | Not closed. Two models are under evaluation. gpt-oss-20b stays below the accuracy threshold; gpt-5.6-luna met it in one pilot. The full run (40 cases, 5 trials) is pending. |
| Opening the write gate | Pending the six release criteria. |
| Runbook corpus for RB-003 | Pending: retrieval misses the useful sections. |
| RB-004 `dependency_unavailable` | Pending the list of dependencies. |
| Human authentication and signed approval links | Not decided. |
| Notification channel (Slack, email or both) | Not decided. |
| Final numeric limits (steps, tokens, daily cost, expiry, retention) | To be set from measurements. |
| Incident UI | Not decided. |
| Fine-tuning | Not decided. |

---

# Definition of Done (DoD)

For any user story, task, or software increment to be considered **Done** in our project, it must strictly satisfy all the criteria outlined below.

## 1. Peer Review & Code Review

* **Assigned Reviewer:** Every Pull Request must be assigned to and approved by **at least 1 team member** other than the developer who worked on the task.
* **Approval Criteria:** The reviewer must verify that the code meets all user story requirements, does not break existing functionality, and adheres to the project's technical standards.
* **Comment Resolution:** All comments, findings, or requested changes raised during the review process must be addressed and resolved prior to merging.

## 2. Technical Quality & Implementation

* **Acceptance Criteria:** The implemented feature meets 100% of the acceptance criteria specified in the ticket or user story.
* **Architecture & Patterns:** The code respects the design patterns agreed upon by the team (*Ports & Adapters / ReACt / Human in the Loop*).
* **Error Handling & Logging:** Input validation, relevant exception handling, and sufficient logging are included to ensure traceability in monitoring and diagnostic environments.

## 3. Testing & Functional Validation

* **Local / Environment Validation:** The developer has tested the functionality in their local environment (or test server), ensuring it executes without unexpected errors.
* **Integration Testing:** Correct communication between affected components has been verified (e.g., connectivity between FastAPI, Alertmanager, Ollama server, or LLM client).

## 4. Configuration & Documentation

* **Code / API Documentation:** New or modified endpoints must include clear specifications (e.g., data types, expected responses, or in-code docstrings).
* **Environment Variables:** If the task introduces new environment variables or server configurations, these must be documented in the sample configuration file (e.g., `.env.example` or setup documentation).
* **Project Documentation:** Architecture, analysis, or research tasks (*Spikes*) must include a summary or an updated document attached to the repository.

## 5. Integration & Board Status

* **Merge to Main Branch:** The Pull Request has been merged into the corresponding primary branch (`main` / `develop`) without conflicts.
* **Board Update:** The task card has been updated on the project board and formally moved to **Done / Completed**.