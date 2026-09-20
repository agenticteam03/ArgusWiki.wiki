# Argus Alertmanager Integration | Usage Guide

## Overview

Refer to: [Monitoring Architecture] (https://github.com/agenticteam03/Agent/wiki/Technical-Decisions#monitoring-architecture)

At this stage, Argus receives monitoring events through an HTTP webhook sent by Alertmanager.

```text
Alertmanager
    |
    | HTTP POST
    v
Argus
/api/v1/alerts
```

Argus currently acts only as the receiver of alert events. It does not perform automatic remediation yet.

## Argus Endpoint

Argus exposes:

```http
POST /api/v1/alerts
```

Current development URL:

```text
http://ARGUS_IP:8000/api/v1/alerts
```

Health endpoint:

```http
GET /health
```

Expected response:

```json
{"status":"ok"}
```

## Start the Argus Receiver

On the Argus VM:

```bash
cd ~/argus
source .venv/bin/activate
uvicorn main:app --host 0.0.0.0 --port 8000
```

Uvicorn should report:

```text
Uvicorn running on http://0.0.0.0:8000
```

## Test Connectivity

From the monitoring server:

```bash
curl http://ARGUS_IP:8000/health
```

Expected response:

```json
{"status":"ok"}
```

If it does not respond, verify that Argus is running, port `8000` is listening, the VM firewall allows the connection, and the cloud/network rules allow TCP `8000` from the monitoring server.

## Alertmanager Webhook Configuration

Example `alertmanager.yml`:

```yaml
global:

route:
  receiver: argus

receivers:
  - name: argus
    webhook_configs:
      - url: "http://ARGUS_IP:8000/api/v1/alerts"
        send_resolved: true
        timeout: 10s
```

`send_resolved: true` makes Alertmanager notify Argus both when an alert starts and when it is resolved.

## Webhook Payload

Alertmanager sends a JSON payload similar to:

```json
{
  "receiver": "argus",
  "status": "firing",
  "alerts": [
    {
      "status": "firing",
      "labels": {
        "alertname": "ContainerHighCPU",
        "instance": "cadvisor:8080",
        "severity": "warning"
      },
      "annotations": {
        "summary": "Container CPU usage is high"
      },
      "startsAt": "2026-09-20T17:10:47.26Z",
      "endsAt": "0001-01-01T00:00:00Z",
      "fingerprint": "1fcbac28db014880"
    }
  ]
}
```

Important fields:

- `status`: current alert state.
- `alerts`: list of alerts in the notification.
- `labels`: identifiers and metadata.
- `annotations`: human-readable context.
- `startsAt`: when the alert started.
- `endsAt`: when the alert ended, if resolved.
- `fingerprint`: unique identifier useful for deduplication.

## Alert States

### Firing

```json
"status": "firing"
```

The condition is active. Argus should create or update an incident.

### Resolved

```json
"status": "resolved"
```

The condition is no longer active. Argus should update the existing incident instead of creating a new one.

## HTTP 200 OK

When Argus logs:

```text
POST /api/v1/alerts HTTP/1.1 200 OK
```

this does not mean the alert is resolved.

It only means Argus successfully received and accepted the HTTP request.

The real alert state is the `status` field inside the webhook payload.

## Manual Test

```bash
curl -X POST http://ARGUS_IP:8000/api/v1/alerts   -H "Content-Type: application/json"   -d '{
    "status": "firing",
    "alerts": [
      {
        "status": "firing",
        "labels": {
          "alertname": "TestAlert",
          "instance": "demo"
        },
        "annotations": {
          "summary": "Manual test alert"
        },
        "fingerprint": "manual-test-001"
      }
    ]
  }'
```

Expected response:

```json
{"status":"received"}
```

## Idempotency

Alertmanager may deliver the same alert more than once.

Argus should use the alert `fingerprint` as the primary deduplication key.

```text
Same fingerprint
      |
      v
Update existing incident
Do not create a duplicate
```

This becomes important when retries and repeated notifications are processed.

## Basic Troubleshooting

Verify Argus locally:

```bash
curl http://localhost:8000/health
```

Verify it is listening externally:

```bash
sudo ss -ltnp | grep 8000
```

Expected:

```text
0.0.0.0:8000
```

Then test from the monitoring server:

```bash
curl http://ARGUS_IP:8000/health
```

Also verify the Alertmanager configuration contains the correct Argus URL and check the Argus/Uvicorn terminal for incoming requests.

## Current Responsibility

At this stage, the integration does only:

```text
Receive alert
    |
    v
Parse HTTP POST
    |
    v
Return HTTP 200
```

The next step is to connect this inbound adapter to Argus's incident-management layer so alerts can be persisted and deduplicated by `fingerprint`.

---

## Prometheus Alert Rules

Prometheus alert rules are currently stored on the monitoring VM at:

```text
/opt/argus-lab/monitoring/alerts.yml
```

Example:

```yaml
groups:
  - name: docker-alerts
    rules:

      - alert: PrometheusTargetDown
        expr: up == 0
        for: 30s
        labels:
          severity: warning
        annotations:
          summary: "A Prometheus target is down"

      - alert: ContainerHighMemory
        expr: container_memory_working_set_bytes{name!=""} > 500 * 1024 * 1024
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Container memory usage is above 500 MB"

      - alert: ContainerHighCPU
        expr: rate(container_cpu_usage_seconds_total{name!=""}[2m]) > 0.8
        for: 30s
        labels:
          severity: warning
        annotations:
          summary: "Container CPU usage is high"
```

### Load the rules in Prometheus

In `prometheus.yml`:

```yaml
rule_files:
  - /etc/prometheus/alerts.yml
```

In `compose.yml`, under the Prometheus service:

```yaml
volumes:
  - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
  - ./alerts.yml:/etc/prometheus/alerts.yml:ro
```

### Validate the rules

Before reloading Prometheus:

```bash
docker exec prometheus promtool check rules /etc/prometheus/alerts.yml
```

Expected:

```text
SUCCESS
```

### Reload the configuration

For the current lab setup:

```bash
cd /opt/argus-lab/monitoring
docker compose restart prometheus
```

### Verify loaded rules

```bash
curl -s http://localhost:9090/api/v1/rules | \
  jq '.data.groups[] | {name: .name, rules: [.rules[].name]}'
```

### Alert states

A rule can move through these states:

```text
inactive
   |
   v
pending
   |
   | condition remains true for the configured `for` duration
   v
firing
   |
   | condition becomes false
   v
resolved / inactive
```

- `pending`: the condition is true, but the `for` duration has not elapsed yet.
- `firing`: the condition has remained true long enough and should be notified.
- `resolved`: the condition is no longer true.

Alertmanager receives notifications once the alert is in the `firing` state, and can also notify Argus when it is resolved if:

```yaml
send_resolved: true
```

is enabled in the Alertmanager webhook configuration.
