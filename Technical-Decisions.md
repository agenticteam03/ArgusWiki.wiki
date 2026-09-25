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
Docker Containers ─────► Argus via Prometheus MCP (Under evaluation)
       │
       ▼
    cAdvisor
       │
       │ container metrics
       ▼
   Prometheus
       │
       ├── queries / metrics ─────► Argus via Prometheus MCP
       │
       └── alert rules
              │
              ▼
        Alertmanager
              │
              │ webhook
              ▼
            Argus
```

**cAdvisor** exposes Docker container metrics such as CPU, memory, network, and filesystem usage.

**Prometheus** collects and stores those metrics, evaluates alert rules, and provides historical/query access.

**Alertmanager** receives firing alerts from Prometheus and sends them to Argus through an HTTP webhook.

**Argus** uses the alert as the incident trigger and queries Prometheus (Docker to be evaluated) through MCP to collect additional diagnostic evidence.

---

# Definition of Done (DoD)

For any user story, task, or software increment to be considered **Done** in our project, it must strictly satisfy all the criteria outlined below.

## 1. Peer Review & Code Review

* **Assigned Reviewer:** Every Pull Request (PR) or delivery must be assigned to and approved by **at least 1 team member** other than the developer who worked on the task.
* **Approval Criteria:** The reviewer must verify that the code meets all user story requirements, does not break existing functionality, and adheres to the project's technical standards.
* **Comment Resolution:** All comments, findings, or requested changes raised during the review process must be addressed and resolved prior to merging.

## 2. Technical Quality & Implementation

* **Acceptance Criteria:** The implemented feature meets 100% of the acceptance criteria specified in the ticket or user story.
* **Architecture & Patterns:** The code respects the design patterns agreed upon by the team (e.g., *Ports & Adapters* / Hexagonal Architecture).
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