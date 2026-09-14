**Status:** Draft v0.1 — architecture decided, storage/memory and full incident coverage still open
**Last updated:** 2026-09-14
**Pattern:** React+HITL

```mermaid
flowchart TD
    A[App under test<br/>Docker] --> B[Prometheus]
    B --> C[Alertmanager]
    C --> D[Webhook receiver]

    subgraph Agent [Agent - Python]
        D --> E[Evidence collector<br/>state + logs]
        E --> F[Framework<br/>LangGraph]
        F --> G[Diagnosis<br/>Qwen2.5-7B + runbooks/RAG]
    end

    F -.-> H[LangFuse<br/>traces every step]

    G --> I[Human review<br/>findings + proposed procedure]

    I -.planned.-> J[Execute action]
    J -.-> K[History / audit log]
```