**Status:** Draft v0.1  architecture decided; storage/memory and full incident coverage still open
**Last updated:** 2026-09-14

[App under test: Docker]
        ↓
[Prometheus] → [Alertmanager]
        ↓
[Agent (Python)]                    [Observability]
  Webhook receiver                    LangFuse
  → Evidence collector                (traces every agent step)
  → Orchestrator (LangGraph)
  → Diagnosis (Qwen2.5-7BLocal + runbooks/RAG)
        ↓
[Human review: findings + proposed procedure]
        ┊ (planned)