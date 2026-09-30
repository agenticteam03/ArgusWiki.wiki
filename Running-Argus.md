**Last updated:** 2026-09-30
**Applies to:** the two-host deployment described in [[System Architecture]], with the write gate closed.

This page explains how to start Argus, how to ask it to investigate, and how to read the result. Real addresses, tokens and keys are not in this wiki: they live in each host's `.env` file (mode 600) and in the team's private deployment notes. Placeholders look like `<HOST_A_TUNNEL_IP>`.

## 1. What runs where

| Host | Folder | What starts there |
|---|---|---|
| Host A (agent) | `/opt/argus` | PostgreSQL, `argus-api`, `argus-worker` (with its MCP tools child), `argus-scheduler` |
| Host T (target) | `/opt/argus-lab/monitoring` | Prometheus, Alertmanager, cAdvisor, node-exporter |
| Host T | `/opt/argus-lab/gateways` | `docker-read-gateway` (the restart gateway stays off while the write gate is closed) |
| Host T | `/opt/argus-lab/probes` | `host-probe`, `network-probe` |
| Host T | `~/lab-agent` | the monitored lab workload (`lab-victim`) and its exporter |

Both hosts talk only through the WireGuard tunnel. Set it up once per host with `deploy/wireguard/setup.sh` and check it with `sudo wg show wg0`.

## 2. Configure Host A

Create `/opt/argus/.env` from `.env.example` and fill in at least:

| Variable | What it is |
|---|---|
| `ARGUS_DB_OWNER_PASSWORD`, `ARGUS_DB_APP_PASSWORD` | passwords of the migration role and the runtime role |
| `ARGUS_DB_OWNER_URL` | owner connection string, used only by `migrate` |
| `ARGUS_WEBHOOK_TOKEN` | bearer token Alertmanager sends; the same value goes to Host T |
| `ARGUS_OPERATOR_TOKENS` | `name:token` pairs for people using the API |
| `ARGUS_API_BIND`, `ARGUS_METRICS_BIND` | the tunnel address of Host A, so nothing listens on a public interface |
| `PROMETHEUS_URL` | Prometheus on Host T, through the tunnel |
| `ARGUS_DOCKER_READ_URL` | the read gateway on Host T |
| `ARGUS_HOST_PROBE_URL`, `ARGUS_NETWORK_PROBE_URL` | the probes on Host T |
| `ARGUS_WRITE_GATE` | keep `closed` |
| `LLM_PROVIDER`, `LLM_BASE_URL`, `LLM_MODEL` and the key | the model; see section 8 |

Read-only credentials are files, not variables: put `docker_read_token`, `host_probe_token` and `network_probe_token` in `/opt/argus/secrets/tools/`, owned by uid 10002 (`argus-tools`), folder mode 0500, files mode 0400.

## 3. Start Host A

```sh
cd /opt/argus
C="docker compose --env-file .env -f deploy/compose.argus.yml --profile app"
$C up -d postgres
$C run --rm --no-deps -e ARGUS_DB_OWNER_URL="<owner URL pointing at postgres:5432>" api python -m argus migrate
$C up -d --build
python3 scripts/check_write_gate_closed.py      # must report 4 OK
```

`migrate` applies any versioned migration that is missing and refuses to run if an applied one was altered.

To update the code: unpack a fresh `git archive` in a clean folder, copy `.env` and `secrets/` into it, run `migrate` and `$C up -d --build` again.

## 4. Start Host T

```sh
cd /opt/argus-lab/monitoring && docker compose -f compose.yml up -d
cd /opt/argus-lab/gateways   && docker compose --env-file .env -f compose.gateways.yml up -d
cd /opt/argus-lab/probes     && docker compose --env-file .env -f compose.probes.yml up -d
```

The monitoring configuration comes from `deploy/host-t/` in the Argus repository. Alertmanager reads the webhook token from a file (`argus_webhook_token`, owned by uid 65534, mode 400).

## 5. Check that everything is up

From Host A:

```sh
sudo wg show wg0                                          # recent handshake
curl -s http://<HOST_A_TUNNEL_IP>:8000/healthz            # {"status":"ok"}
curl -s "http://<HOST_T_TUNNEL_IP>:9090/api/v1/alerts"    # Prometheus answers through the tunnel
docker logs -f argus-worker-1                             # the worker is claiming intake
```

From outside both hosts, none of the Argus or monitoring ports should answer.

## 6. Ask Argus to investigate

There are four ways to start an investigation. All of them are stored first and run by the worker, so the call returns immediately.

| Trigger | How | What happens |
|---|---|---|
| **Alert** | automatic: Alertmanager posts to `/api/v1/alerts` | detection, then investigation if a detector confirms an incident |
| **Manual check** | an operator names a target | same as an alert; a healthy target ends without calling the model |
| **Problem reported by a user** | an operator describes a symptom | investigated even if no detector fires, read-only, with half the token budget |
| **Schedule** | `deploy/scheduler/schedules.yml` | same as a manual check, at most once per time slot |

With the HTTP API (the token is one of `ARGUS_OPERATOR_TOKENS`):

```sh
TOK=<operator token>
API=http://<HOST_A_TUNNEL_IP>:8000

# manual check of a target
curl -X POST $API/api/v1/investigations -H "Authorization: Bearer $TOK" \
     -H "Content-Type: application/json" \
     -d '{"target":"container:lab-victim","reason":"restarts reported by the team"}'

# a problem the user sees, which no alert reports
curl -X POST $API/api/v1/investigations -H "Authorization: Bearer $TOK" \
     -H "Content-Type: application/json" \
     -d '{"target":"container:lab-victim","reason":"user report","symptom":"the app cannot reach its database on 5432"}'
```

The answer carries an `intake_id`. Follow it with `GET $API/api/v1/intake/<intake_id>`, which shows the status and, once processed, the `incident_id`.

The CLI has the same two commands, `python -m argus run --target ... --reason ...` and `python -m argus report --target ... --symptom ...`. On the deployed hosts use the HTTP API to start investigations: the CLI runs the investigation in its own process, and only the worker container holds the model and tool configuration.

**Shortcut.** `scripts/argus-ask.sh` in the Argus repository does all of the above in one step: it reads your token from `/opt/argus/.env`, starts the investigation, waits for the worker and prints the incident. Copy it to `/opt/argus` on Host A:

```sh
./argus-ask.sh                                             # manual check of lab-victim
./argus-ask.sh lab-victim "the app does not respond"       # investigate a reported symptom
```

`ARGUS_USER`, `ARGUS_API` and `ARGUS_WAIT` change the user, the API address and the wait (600 s by default).

To ask again about an incident that is still open, send `"reinvestigate": true` (API) or `--reinvestigate` (CLI). It is accepted only if detection still confirms the incident, 10 minutes have passed since the last investigation and there is capacity.

## 7. Read the result

```sh
curl $API/api/v1/incidents/<INCIDENT_ID> -H "Authorization: Bearer $TOK"
$C exec api python -m argus incident <INCIDENT_ID>   # same view from the CLI
```

The view depends on the caller's role (`viewer`, `operator`, `approver`). An incident outside the caller's scope answers 404. Every step, tool call and refusal is also in the `audit` table in PostgreSQL.

**Approvals.** While the write gate is closed, Argus never proposes a restart, so there is nothing to approve. When the gate opens, pending approvals appear in `GET /api/v1/approvals` and in `python -m argus approvals`, and are answered with the approval ID and the proposal digest shown there.

**Indeterminate restarts.** If a restart result cannot be established, the target stays locked until a person checks it and runs `python -m argus action release <ACTION_ID> --reason "<what you checked>"`.

## 8. Choose the model

The model is configured in Host A's `.env` and needs a worker restart (`$C up -d worker`). Both models under evaluation use the same adapter:

| Model | Settings |
|---|---|
| OpenAI gpt-5.6-luna | `LLM_PROVIDER=openai`, `LLM_BASE_URL=https://api.openai.com/v1`, `LLM_MODEL=gpt-5.6-luna`, `OPENAI_API_KEY`, `LLM_REASONING_EFFORT=none` |
| deepseek-coder-v2:16b (local, through LiteLLM/Ollama) | `LLM_PROVIDER=openai`, `LLM_BASE_URL` of the gateway, `LLM_MODEL`, the gateway credentials, `LLM_NATIVE_TOOLS=false`, `LLM_RESPONSE_FORMAT=json_object` |

`LLM_PROVIDER=mock` runs Argus with a scripted model and no cost.

## 9. Run the tests and the evaluation

On any machine with Python 3.12:

```sh
pip install -e .
pytest              # offline and free: unit, component, contract and security tests
pytest -m eval tests/eval   # evaluation with the deterministic baseline, no model calls
```

Against a real model, on Host A, in a disposable container that does not touch the database or Host T:

```sh
$C run --rm --no-deps -T -u 10001:10001 -w /tmp -e PYTHONPATH=/app \
   -v /opt/argus/scripts:/app/scripts:ro worker \
   python /app/scripts/run_eval.py --model real --trials 1 --max-calls 250 > pilot.json
```

Results are recorded in `docs/eval-report.md`; see [[Technical Decisions]] for the current numbers.

## 10. Stop Argus

```sh
cd /opt/argus && $C down        # keeps the database volume
```

Stopping Argus fires the `ArgusDown` alert on Host T after one minute. For now it is visible only in Prometheus and Alertmanager, because no receiver outside Argus is configured yet.
