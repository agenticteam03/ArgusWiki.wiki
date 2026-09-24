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