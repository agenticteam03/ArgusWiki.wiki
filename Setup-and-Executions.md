# How alerts reach Argus (v1.8)

**Last updated:** 2026-10-14. This page replaces the Sprint 2 guide for the first webhook receiver; that version is in the page history.

See also: [Monitoring Architecture](https://github.com/agenticteam03/ArgusWiki/wiki/Technical-Decisions#monitoring-architecture) and [[Running Argus]].

## Overview

Between the two VMs only port 22 is open, so this deployment uses the transport profile `restricted-ssh` (ACR-0003): **Argus pulls the alerts**. Nothing on vm-166 sends anything to vm-095.

```text
Prometheus (per host) ──alert rules──► Alertmanager (per host, 127.0.0.1 only, empty receiver)
                                              ▲
                                              │ GET /api/v2/alerts?active=true  every 60 s
                                              │ (vm-166 through argus-v18-tunnel, port 18091)
                                     argus-v18-scheduler on vm-095
                                              │
                                              ▼
                        PostgreSQL: a new incident, or an occurrence on the open one
                                              │
                                              ▼
                                  argus-v18-worker investigates
```

## Configuration in the repository

| File | What it holds |
|---|---|
| `deploy/monitoring/alerts.yml` | The alert rules, one per enabled class plus platform rules |
| `deploy/monitoring/alertmanager.yml` | Grouping by `alertname`, `argus_host` and `container`; the only receiver is empty (`argus-pull`) |
| `deploy/monitoring/prometheus-vm-095.yml`, `prometheus-vm-166.yml` | Scrape jobs and the `argus_host` label per host |
| `deploy/scheduler/schedules.yaml` | `reconcile_firing_alerts` (every 60 s) and the monitoring heartbeat; scheduled checks (none enabled by default) |
| `config/inventory.yaml` | Each host's `alertmanager` endpoint |

## Alert rules

| Alert | Fires when | Class / runbook |
|---|---|---|
| `ContainerRestartLoop` | a container restarts 3 or more times in 10 minutes | `container_restart_loop` (RB-001, RB-008) |
| `ContainerUnhealthy` | a container's health check fails for 1 minute | `health_check_failed` (RB-002) |
| `DependencyProbeFailed` | a declared dependency probe fails for 1 minute | `dependency_unavailable` (RB-003) |
| `DbConnectionsExhausted` | ordinary database slots above 90 % for 5 minutes | `postgresql_connection_exhaustion` (RB-004) |
| `HostDiskPressure` | a real filesystem above 90 % for 5 minutes | `disk_pressure` (RB-005) |
| `ContainerCpuThrottled` | a container throttled at its CPU quota for 5 minutes | `cpu_saturation` (RB-006) |
| `HttpGatewayErrors` | half or more of the probes through a declared proxy fail for 2 minutes | `nginx_upstream_failure` (RB-015) |
| `ArgusScrapeTargetDown`, `ArgusScrapeTargetMissing` | an Argus scrape target is down, or a job has no series at all | `monitoring_blind_spot` (RB-014) |
| `ArgusMonitoringHeartbeat` | always, while the host's Prometheus evaluates rules | heartbeat only, never an investigation (ACR-0009) |

## What Argus does with an alert

1. **Identity.** Each alert is keyed by `fingerprint + startsAt` (milliseconds). The same alert seen again only updates `last_seen_at`; it never starts a second investigation.
2. **Correlation.** A firing alert on the target and class of an open incident, or of the incident of the same episode, is attached to it as an `alert_occurrence` (ACR-0004).
3. **Resolution.** When an alert stops firing, the occurrence is marked resolved (ACR-0005). While a host's heartbeat is missing, nothing on that host is resolved.
4. **Heartbeat.** If a host's heartbeat is older than 180 s, alerts on that host are not resolved; after another 300 s Argus opens a "host monitoring unavailable" incident.

## Check it

On vm-095:

```sh
sudo docker logs --since 5m argus-v18-scheduler 2>&1 | tail -20                # one reconcile pass per minute
```

To prove the whole path, run a scenario (for example SC-01) with the runner: the incident must appear with `trigger=alert` without anyone asking (see [[Running Argus]]).

## The webhook (push profile)

`POST /api/v1/alerts` still exists on the agent's internal port 8001 (bearer token, the same `fingerprint + startsAt` idempotency). It is not published and not used in `restricted-ssh`. If the hosts ever share a private network (`private-network` profile), Alertmanager gets a webhook receiver and the pull is switched off, without duplicating incidents.
