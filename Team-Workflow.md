# Team Workflow

## How we write user stories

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