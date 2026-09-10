# Prototype Scope

## Purpose

Build and evaluate an AI agent that diagnoses a limited set of application failures and performs controlled recovery actions in an isolated Docker environment.

## Test Environment

The prototype will use a containerized test application with a health endpoint and accessible logs. Failures will be introduced deliberately in a controlled environment.

The agent should run separately from the application being tested so that an application failure does not stop the investigation.

## Initial Incident Scenarios

### 1. Application container stops unexpectedly

Inspect its state and logs, consult the runbook, and request an authorized restart.

### 2. Application runs but fails its health check

Gather evidence, follow the runbook, and recover or escalate.

### 3. A required dependency becomes unavailable

Identify the dependency failure and escalate with evidence instead of repeatedly restarting the application.

## In Scope

- Application health monitoring.
- Collection of container state and recent logs.
- Retrieval of relevant operational runbooks.
- AI-assisted diagnosis with supporting evidence.
- Human approval before recovery actions in the initial prototype.
- Restart of explicitly authorized application containers.
- Recovery verification through health checks and a functional test.
- Incident escalation when recovery fails or evidence is insufficient.
- Audit records of tool calls, approvals, actions, and outcomes.

## Out of Scope

- Unrestricted shell access.
- Autonomous modification of application source code.
- Database repair or modification of business data.
- Recovery from physical hardware failures or cloud-wide outages.
- Production deployment during the initial validation stage.
- Guaranteed diagnosis or recovery of every incident.
- Fine-tuning as a prerequisite for the first working demonstration.

## Recovery Controls

- Only registered test services may be modified.
- Recovery actions must satisfy predefined permission and approval checks.
- The initial prototype will allow one restart attempt per incident.
- An unsuccessful attempt must trigger escalation.
- Successful command execution alone does not count as recovery.
- Restoring service and fixing the underlying cause must be recorded separately.

## Evaluation

Each test will record:

- Time from failure introduction to detection.
- Time from detection to verified recovery.
- Whether the diagnosis matches the known injected fault.
- Whether the action follows the applicable runbook.
- Whether recovery succeeds or escalation is appropriate.
- Any unauthorized, unnecessary, or harmful action.

Numerical performance targets will be defined after baseline measurements.

## Completion Criteria

The prototype is complete when the team can demonstrate and document the full incident workflow for each initial scenario, including successful recovery and appropriate escalation cases.
