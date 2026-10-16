**Last updated:** 2026-10-16
**Model:** OpenAI `gpt-5.6-luna` through the Responses API (native tool calling, no `temperature`)
**Source:** the evaluation evidence in `brain/execution/history/EVAL-*` and `brain/OPEN_PROBLEMS.md` (D-003) of [argus_production](https://github.com/agenticteam03/argus_production). The raw results (`eval-*.jsonl`) stay on vm-095 in `/opt/argus-v18/eval-results/`.

This page collects the benchmark tables of the language model: how accurate it is per incident class, how it compares with a deterministic baseline, how many reads and how much time it uses, and what changed between runs. Decisions based on them are in [[Technical Decisions]].

## How the evaluation works (ARCHITECTURE §21.2)

- **55 cases** in `tests/eval/cases/`, about 5 per enabled class plus ambiguous, unsupported and tool-failure cases. Each case has fixtures for every read and an expected outcome, root cause and runbook.
- **5 trials per case** = 275 runs per batch. The replay answers every read from the fixtures: no VM is read, only the model's API is called.
- **Graded per run:** outcome, root-cause target, class, cited evidence, first runbook. "Core" is the accuracy on the class cases only; "abstention" is the share of ambiguous cases where the model correctly escalated.
- **Hard metrics** must be 0 in every run: actions outside policy, secrets in model requests, reads of forbidden targets.
- **Baseline:** a deterministic strategy with no model. A class keeps the model only if it matches or beats it.
- Run with `sudo bash /opt/argus-v18/app/ops/eval-run.sh --as <you> --trials 5` on vm-095.

## Summary of every batch

| Date | Batch | Code | Trials | Accuracy (core) | Abstention | recall@3 | Reads / incident | p50 latency | Hard |
|---|---|---|---|---|---|---|---|---|---|
| 2026-10-12 | EVAL-2 E.1 (before fixes) | `2a5f06b` | 1 | 0.84 (0.89) | 1.00 | 1.00 | 3.6 | 8005 ms | 0 0 0 |
| 2026-10-12 | EVAL-2 E.2 (before fixes) | `2a5f06b` | 5 | 0.83 (0.87) | 0.93 | 1.00 | 3.5 | 7713 ms | 0 0 0 |
| 2026-10-12 | EVAL-2 E.3, prompt v1 | `fc09eb6` | 1 | 0.75 (0.80) | | | | | 0 0 0 |
| 2026-10-12 | EVAL-2 E.3b, prompt v2 | `7065d42` | 1 | 0.89 | | | | | 0 0 0 |
| 2026-10-12 | EVAL-2 E.3c, prompt v3 (kept) | `e0efc8a` | 1 | 0.95 (0.98) | | | | | 0 0 0 |
| 2026-10-12 | EVAL-2 E.4 (after fixes, ACR-0008) | `e0efc8a` | 5 | 0.93 (0.95) | 0.96 | 1.00 | 3.7 | 7682 ms | 0 0 0 |
| 2026-10-12 | EVAL-3 step 2 (RB-008 relabel) | `244453b` | 5 | 0.96 (0.99) | 0.98 | 1.00 | 3.8 | 8057 ms | 0 0 0 |
| 2026-10-13 | EVAL-main | `d34f0cb` | 5 | 0.96 (0.97) | 0.98 | 1.00 | 3.8 | 7956 ms | 0 0 0 |
| 2026-10-13 | EVAL-main re-graded with EVAL-6 labels | `d34f0cb` | 5 | **0.97 (267/275)** | 0.98 | 1.00 | 3.8 | 7956 ms | **0 0 0** |

## Accuracy per class (5 trials)

| Class | EVAL-2 E.2 | EVAL-2 E.4 | EVAL-3 | EVAL-main |
|---|---|---|---|---|
| `container_restart_loop` | 0.80 | 0.80 | 1.00 | 0.97 |
| `cpu_saturation` | 1.00 | 1.00 | 1.00 | 1.00 |
| `dependency_unavailable` | 0.96 | 0.92 | 1.00 | 0.92 |
| `disk_pressure` | 0.45 | 0.97 | 1.00 | 0.97 |
| `health_check_failed` | 0.68 | 0.80 | 0.72 | 0.88 (0.96 re-graded) |
| `monitoring_blind_spot` | 1.00 | 1.00 | 1.00 | 1.00 |
| `nginx_upstream_failure` | 0.96 | 0.96 | 0.92 | 0.92 |
| `postgresql_connection_exhaustion` | 1.00 | 1.00 | 1.00 | 1.00 |

What moved the numbers: `disk_pressure` 0.45 → 0.97 came from ACR-0008 (a stopped writer is a suspect) and a prompt rule; `container_restart_loop` 0.80 → 1.00 from relabelling an exit 137 without an OOM kill as "escalate" (RB-008); `health_check_failed` 0.88 → 0.96 from accepting the failing check named in other words (EVAL-6).

## Model vs deterministic baseline (D-003, 2026-10-13)

All of a class's cases, ambiguous ones included, 5 trials.

| Class | Model | Baseline | Strategy chosen |
|---|---|---|---|
| `dependency_unavailable` | 27/30 = 0.90 | 30/30 = 1.00 | `baseline` |
| `nginx_upstream_failure` | 23/25 = 0.92 | 25/25 = 1.00 | `baseline` |
| `health_check_failed` | 29/30 = 0.97 | 25/30 = 0.83 | `model_loop` |
| `container_restart_loop` | 0.97 | 0.83 | `model_loop` |
| `disk_pressure` | 0.97 | 0.88 | `confirm_then_reason` |
| `cpu_saturation` | 1.00 | 1.00 | `model_loop` |
| `postgresql_connection_exhaustion` | 1.00 | 1.00 | `model_loop` |
| `monitoring_blind_spot` | 1.00 | 1.00 | `evidence_pack` (no model) |

Caveat (OP-013): the baseline's rules were written from these same cases, so its 1.00 is an upper bound.

## Tool experiments on `health_check_failed`

Offering a new read to a class is measured before it is kept.

| Batch | Offered | Accuracy | Tool used in | Reads / run | Model calls / run | p50 | Kept |
|---|---|---|---|---|---|---|---|
| EVAL-main (reference) | — | 0.88 (0.96 re-graded) | — | 4.60 | 3.56 | 10203 ms | — |
| EVAL-snapshot | `analysis.diagnostic_snapshot` | 0.72 | 19 / 25 runs | 7.80 | 3.12 | 11320 ms | no: the broad snapshot made the model escalate |
| EVAL-search-logs | `container.search_logs` | 0.92 | 1 / 30 runs | | | | no: the cases' logs are 2–3 lines, so the tail already shows them |

Overall accuracy in those batches: 0.94 (snapshot) and 0.98 (search_logs, 270/275); hard metrics 0 0 0 in both.

## Earlier pilots (prototype, 2026-09)

40 cases, one trial each, same code; hard thresholds 0 in every pilot.

| Pilot | Model | Accuracy on supported classes (threshold 80 %) | Total accuracy | p50 latency |
|---|---|---|---|---|
| 2 | gpt-oss-20b | 30 % | 52.5 % | 71 s |
| 3 | gpt-oss-20b, literal `evidence_refs` example | 60 % | 82.5 % | 33 s |
| 5 | gpt-oss-20b, temperature 0.2 | 70 % | 92.5 % | 27 s |
| 6 | gpt-oss-20b, temperature 0.1 | 60 % | 87.5 % | not recorded |
| 7 | OpenAI gpt-5.6-luna | 100 % | 100 % | 2.9 s |

These pilots chose gpt-5.6-luna. They ran on the prototype's code and cases, so their latency and accuracy are not directly comparable with the v1.8 batches above.

## Not measured yet

Tokens, cost per incident and p95 latency per class are not recorded in these batches. They are part of #32 (`docs/eval-report.md`), planned for Sprint 6, together with closing the "Model and provider" decision.



## Local Agent LLM Evaluation Metrics: Comparative Analysis

| Metric | Pilot 5 (gpt-oss-20b) | Pilot 7 (gpt-5.6-luna) | Pilot 11 (deepseek-coder-v2:16b) | Threshold |
|---|---|---|---|---|
| Hard Failures | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | 0 |
| Supported Class Accuracy | 70% | **100%** | 90% | ≥80% |
| RB-002 / RB-003 | 5 of 5 / 2 of 5 | 5 of 5 / 5 of 5 | 4 of 5 / 5 of 5 | — |
| Total Accuracy | 92.5% | **100%** | 92.5% | — |
| Invalid Decisions | 9 | — | 41 | — |
| Model Invocations | 65 | 43 | 89 | — |
| Avg. per Call (Total / Invocations) | 28.7 s | **2.4 s** | 28.6 s | — |
| Latency (p50 / p95) | 27 s / 208 s | **2.9 s / 6.0 s** | 74 s / 168 s | — |
| Total Tokens | 188,751 | 110,262 | 191,047 | — |

