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