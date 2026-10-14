**Last updated:** 2026-10-14
**Applies to:** Argus v1.8 on the two VMs described in [[System Architecture]], read-only (write gate closed).

This page explains how to reach Argus, start an investigation and read the result. Real addresses, passwords and tokens are not in this wiki: addresses live in each developer's `~/.ssh/config` (template `brain/infrastructure/ssh-config.example`) and in `/opt/argus-v18/hosts.env` on each VM; secrets live in `/opt/argus-v18/secrets/` (root only). Placeholders look like `<argus-url>`.

The step-by-step operating guides (deploy, rollback, scenarios, troubleshooting) are in the repository's Brain: `brain/README.md`, `brain/infrastructure/environment.md` and `brain/guides/`.

## 1. What runs where

| VM | Folder | What runs there |
|---|---|---|
| vm-095 (Host A) | `/opt/argus-v18/app` (a git checkout of `argus_production`) | `argus-v18-agent` (API), `-worker`, `-scheduler`, `-postgres`, `-tunnel`, `-ui`, plus its own gateway, probes and monitoring |
| vm-166 (Host T) | `/opt/argus-v18/app` | read gateway, host, network and DB probes, exporter, node-exporter, cAdvisor, Prometheus, Alertmanager, and the lab workloads `argus-lab-*` |

Argus objects are always named `argus-v18-*` (platform) or `argus-lab-*` (synthetic workloads). Another, older Argus deployment also runs on both VMs and must never be touched. After any change on a VM, `sudo bash /opt/argus-v18/app/ops/nonint-check.sh after` must print `NO INTERFERENCE`.

## 2. Check what is deployed

```sh
ssh argus-vm095
sudo bash /opt/argus-v18/app/ops/deploy.sh status     # deployed commit and ref (read-only)
sudo docker ps --format '{{.Names}}\t{{.Status}}' | grep argus-v18
sudo docker exec argus-v18-agent argus db check < /dev/null
```

`deploy.sh <commit> --as <github-handle>` puts an exact commit on a VM. It never restarts anything: it prints which services to rebuild. Only the developer holding the VM's session (`/opt/argus-v18/SESSION`) may deploy.

## 3. Open the web UI

Open `https://<argus-url>` in a browser and log in with your Argus user (your GitHub handle). The UI is read-only: it shows the dashboard, the incident list (refreshed every 30 s), each incident with its outcome, root cause, node timeline, evidence and audit, the escalations, and the runbooks.

The public edge only issues read logins. After several failed logins the user or address is locked for a while (`429` with `Retry-After`).

## 4. Use the API or Swagger

The API listens only on vm-095's loopback. From a laptop:

```sh
ssh -N -L 18000:127.0.0.1:18000 argus-vm095
```

Then open http://127.0.0.1:18000/docs, or log in with curl:

```sh
API=http://127.0.0.1:18000
TOK=$(curl -s -X POST $API/api/v1/auth/token -d username=<you> -d password=<team password> | jq -r .access_token)
```

A login without `scope=read` gives a full token, which may start investigations. The routes a UI may rely on are listed in `docs/API-FOR-UI.md`.

## 5. Ask Argus to investigate

| Trigger | How | What happens |
|---|---|---|
| **Alert** | automatic: the scheduler pulls each host's Alertmanager every 60 s | an incident per new alert; a repeat or a related alert joins the open incident |
| **Schedule** | `deploy/scheduler/schedules.yaml` (cron, at least 300 s) | a `check`, at most once per slot; coalesced if the target is busy |
| **Check** | an operator names a target, `request_kind: check` | detection; a healthy target ends with no model call |
| **Report** | an operator describes a problem, `request_kind: report` (default) | detection; with no matching class, a fixed evidence pack and an escalation, no diagnosis claimed |

Targets are always host-qualified, `<host>/<kind>:<name>`, and must be in `config/inventory.yaml`; anything else is refused before any read.

```sh
curl -s -X POST $API/api/v1/investigations -H "Authorization: Bearer $TOK" \
     -H "Content-Type: application/json" \
     -d '{"target":"vm-166/container:argus-lab-api","reason":"the api restarts","request_kind":"check"}'
```

The answer (202) carries the `incident_id`. The worker picks it up; follow it with the routes in section 6.

From the CLI on vm-095 (the investigation runs inside the agent container and prints each stage):

```sh
sudo docker exec -it -e ARGUS_USER=<your-github-handle> argus-v18-agent \
     argus diagnose vm-166/container:argus-lab-api --reason "the api restarts"        # --raw for JSON lines
```

## 6. Read the result

```sh
curl -s $API/api/v1/incidents?limit=30          -H "Authorization: Bearer $TOK"
curl -s $API/api/v1/incidents/<incident_id>     -H "Authorization: Bearer $TOK"
curl -s "$API/api/v1/incidents/<incident_id>/events?after=0" -H "Authorization: Bearer $TOK"
sudo docker exec argus-v18-agent argus incident <incident_id> < /dev/null          # same view from the CLI
```

The formatted view follows the graph: `DETECT` (class, findings) → `RECALL` (runbooks with ID and version) → `INVESTIGATE` (the strategy's decision) → `ACT` (each read: host, executor, status, result) → `RECORD` (outcome, root cause, diagnosis, cited evidence). Outcomes: `diagnosed`, `no_incident`, `unsupported_escalated`, `undiagnosable`, `refused`, `no_action_escalated`.

Evidence and audit are shown only to operators and approvers. Every read, refusal and decision is also in PostgreSQL, insert-only.

## 7. Run a lab scenario

Each scenario (SC-01 to SC-12, H-1/H-2, the identity proof) starts and resets with one command, and the runner repeats it and records the result:

```sh
python ops/e2e/run.py --help        # scenarios are declared in ops/e2e/scenarios.yaml
```

Run scenarios only while you hold the VM's session, and check `NO INTERFERENCE` afterwards.

## 8. Run the tests and the evaluation (laptop)

```sh
python -m venv .venv
.venv/bin/python -m pip install -e ".[test,dev]"
.venv/bin/python -m pytest -q
```

Postgres tests need Docker (see `brain/policies/TDD.md`). The frontend has its own Vitest and Playwright suites in `frontend/`. The §21.2 model evaluation and its reports are under `brain/execution/history/EVAL-*`.

## 9. Stop or roll back

Stopping or rebuilding a container on a VM follows the steps of the task that changed it, in `brain/execution/`. Never stop the protected deployment, never reboot a VM, and keep `write_gate.open` empty in `config/policy.yaml`: a non-empty list refuses startup.
