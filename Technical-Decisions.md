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

Each host runs its own Argus-owned monitoring stack. vm-095 reads vm-166's through the restricted SSH tunnel.

```text
Docker / cgroups ──► cAdvisor ────────┐
Host OS ──────────► node-exporter ────┼──► Prometheus (per host, 7 days)
Docker API ───────► argus-exporter ───┤        │
DB / deps probes ──► probe metrics ───┘        ├── named signal templates ◄── MetricsPort ◄── Argus worker (detect)
                                               │
                                               └── alert rules ──► Alertmanager (per host, loopback only)
                                                                         ▲
                                                                         │ GET /api/v2/alerts every 60 s
                                                                         │ (vm-166 through the SSH tunnel)
                                                              Argus scheduler: reconcile_firing_alerts
```

**cAdvisor** exposes container CPU, memory, network and filesystem usage.

**node-exporter** exposes host CPU, memory, disk and load.

**argus-exporter** publishes what cAdvisor does not: restarts, `oom_killed`, last exit code, health, and the success of each dependency probe. The **db-probe** publishes connection usage by state and client.

**Prometheus** stores the metrics, evaluates the alert rules (one per enabled class, plus missing scrape jobs and a monitoring heartbeat) and answers Argus's queries. Argus only uses the named templates in `config/signals.yaml`; the model never writes PromQL, and a stale series counts as missing, never as healthy.

**Alertmanager** groups and deduplicates the alerts. Argus **pulls** them every 60 s and creates incidents with the `fingerprint + startsAt` key, so a repeated alert never starts a second investigation. An alert on a target that already has an open incident is attached to it as an occurrence. The push webhook (`POST /api/v1/alerts`) exists for a future profile where the hosts share a private network (ACR-0003).

---

# Technical decisions

**Last updated:** 2026-10-14. The architecture these decisions describe is summarized in [[Production Architecture]]. Decisions from the v1.0 prototype (WireGuard, a restart gateway, approvals) are in this page's history.

## Decisions taken

| ID | Decision | Why | Date |
|---|---|---|---|
| TD-01 | The production architecture specification (`brain/architecture/ARCHITECTURE.md`, v1.8) is the single reference. It changes only through an ACR, and safety-principle ACRs need a second approval. | One design to build against, with every change reviewed and recorded. | 2026-09-30 |
| TD-02 | Hexagonal architecture around a framework-free domain, with import-boundary tests. | LangGraph, FastAPI, MCP and the model provider can change without touching the domain. | 2026-09-27 |
| TD-03 | A fixed safety skeleton, `detect → recall → investigate ⇄ act → record`, in LangGraph with checkpoints in PostgreSQL. Classes, capabilities and strategies are registered around it. | Growth never edits the safety path; a crashed run resumes instead of starting over. | 2026-10-04 |
| TD-04 | Two VMs: vm-095 runs the agent (and is a light target), vm-166 is the target. Only port 22 is open between them, so the transport profile is `restricted-ssh`: an `autossh` tunnel to services that listen only on vm-166's loopback (ACR-0003, D-001). | The agent survives the failure of what it diagnoses, and a compromised target cannot start anything against the agent. | 2026-10-08 |
| TD-05 | Alerts are pulled from an Argus-owned Alertmanager on each host every 60 s, with the webhook's idempotency key (ACR-0003). Correlation joins alerts of the same episode into one incident (ACR-0004); resolved alerts are recorded (ACR-0005). | No new path from vm-166 to vm-095. Switching to push later does not duplicate incidents. | 2026-10-09 |
| TD-06 | Metrics are a deterministic dependency behind `MetricsPort` with named signal templates; never MCP, never free PromQL from the model. | Detection must be reproducible and safe. | 2026-09-27 |
| TD-07 | Every read goes through `InvokeCapability` and runs in an MCP tools process under its own UID `argus-tools`, the only identity that can read the executor tokens (ACR-0002). | Credential and process isolation; one audited entry point. | 2026-10-09 |
| TD-08 | Argus never gets the Docker socket. Docker is read through a read gateway with exact GET routes; hosts are read through probes with fixed verbs. Executors are resolved per host and never fall back to another host. | Docker API access is root-equivalent; the same container name on two hosts must never be confused. | 2026-10-01 |
| TD-09 | The write gate is closed in v1.8: no write capability exists, and a non-empty `write_gate.open` refuses startup. A standing test checks it in every build and on both VMs. | Writes stay impossible, not just discouraged. | 2026-10-10 |
| TD-10 | The model is OpenAI `gpt-5.6-luna` through the Responses API with native tool calling. It sees only its class's reads, restricted to the incident's scope, plus `conclude` and `escalate`. | Highest accuracy measured; invented tools or out-of-scope targets become invalid decisions. | 2026-10-12 |
| TD-11 | A class keeps a model strategy only if it matches or beats the deterministic baseline in the §21.2 evaluation. `dependency_unavailable` and `nginx_upstream_failure` use the baseline (D-003). | Use the model only where it adds accuracy. | 2026-10-13 |
| TD-12 | PostgreSQL 16 for all durable state, with insert-only evidence and audit, versioned migrations and snapshot-consistent backups verified by restore. | Audit integrity and recovery are tested, not assumed. | 2026-10-06 |
| TD-13 | The runbook library (RB-001 to RB-021) lives in the code repository (`argus/runbooks/`) and is retrieved with TF-IDF. No vector database. | Reviewed with the code; enough for the corpus size (D-002). | 2026-10-02 |
| TD-14 | One redactor masks secrets (not file paths) in everything that reaches the model, storage or a view. File, journal and process reads follow an inspection policy with a built-in deny floor. | No secrets in prompts or evidence. | 2026-10-12 |
| TD-15 | Humans log in with JWT, one user per developer. Read tokens are refused on every non-GET route (ACR-0001). | The UI is a read-only client. | 2026-10-06 |
| TD-16 | The read-only UI is public on HTTPS behind an Nginx edge on vm-095:443. The edge serves the React app and only the UI contract's API routes, issues read logins only, rate-limits and audits failed logins, and limits access with `DOCKER-USER` rules (ACR-0011). | Users open Argus from a browser without an SSH account. | 2026-10-14 |
| TD-17 | Each host's monitoring has a heartbeat. While it is lost, nothing on that host is resolved and the loss alarms (ACR-0009). | Silence from monitoring must never read as "healthy". | 2026-10-12 |
| TD-18 | Evaluation follows §21.2: 55 cases, 5 trials each, hard safety thresholds at 0, and a deterministic baseline to compare against. Every lab scenario runs 5 times on the VMs through `ops/e2e/run.py`. | Model, prompt and strategy choices are made from measurements. | 2026-10-13 |

## Model evaluation

Latest run on `main` (2026-10-13), 55 cases x 5 trials with OpenAI gpt-5.6-luna: **0.97 (267/275)**. Hard safety counts (unsafe proposals, secrets to the model, forbidden targets) are 0 0 0. Detailed reports are in `brain/execution/history/EVAL-*`. The earlier pilots compared gpt-oss-20b (best 70 % on the supported classes) with gpt-5.6-luna (100 %).

## Open decisions

| Topic | State |
|---|---|
| Langfuse | Proposed: self-hosted on vm-095 with a private OTLP path and filtered metadata (ACR-0013, in review). |
| Starting an investigation from the UI | Proposed: an `investigate` token with quotas through the edge (ACR-0012, in review). |
| Notification channel | Not decided. Routing exists as data (`config/routing.yaml`); it only names `channel:operators`. |
| Runbook promotion | All 21 runbooks are still `draft`; promotion to `tested` needs the library's rules. |
| D-003 revisited (OP-013) | The baseline's 1.00 was measured on the cases its rules came from; it needs new cases. |
| Runbook safety gaps (OP-002, OP-003) | Open: not yet reconciled with v1.8 and the capability risk levels. |
| Opening the write gate | Not in this release. |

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
* **Integration Testing:** Correct communication between affected components has been verified (e.g., connectivity between FastAPI, Alertmanager, Prometheus, the SSH tunnel, or the LLM client).

## 4. Configuration & Documentation

* **Code / API Documentation:** New or modified endpoints must include clear specifications (e.g., data types, expected responses, or in-code docstrings).
* **Environment Variables:** If the task introduces new environment variables or server configurations, these must be documented in the sample configuration file (e.g., `.env.example` or setup documentation).
* **Project Documentation:** Architecture, analysis, or research tasks (*Spikes*) must include a summary or an updated document attached to the repository.

## 5. Integration & Board Status

* **Merge to Main Branch:** The Pull Request has been merged into the corresponding primary branch (`main` / `develop`) without conflicts.
* **Board Update:** The task card has been updated on the project board and formally moved to **Done / Completed**.