<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Argus</span></h1><h3><span>Agentic Server Operations</span></h3><p><span>Argus is an AI agent for diagnosing and responding to application incidents in isolated Docker environments.</span></p><p><span>The project aims to reduce detection and recovery times by combining monitoring, operational evidence, and documented recovery procedures. Recovery actions will follow defined permissions, require human approval where appropriate, and be recorded for auditing.</span></p><h2><span>Project Status</span></h2><p><span>Planning and prototype design.</span></p><h2><span>Team</span></h2><ul><li><p><span>Juan Jose Betancur</span></p></li><li><p><span>Juan Daniel Díaz</span></p></li><li><p><span>Luis Chaves</span></p></li></ul><h2><span>Initial Prototype</span></h2><p><span>The first prototype will demonstrate the following workflow:</span></p><ol start="1"><li><p><span>Detect a controlled application failure.</span></p></li><li><p><span>Collect service status and relevant logs.</span></p></li><li><p><span>Diagnose the incident using an LLM and operational runbooks.</span></p></li><li><p><span>Execute an authorized recovery action.</span></p></li><li><p><span>Verify recovery or escalate the incident.</span></p></li><li><p><span>Record the actions and results.</span></p></li></ol><h2><span>Proposed Technology Stack</span></h2>
Component | Proposed Technology | Status
-- | -- | --
Backend | Python | Proposed
Agent orchestration | LangGraph | Proposed
Test environment | Docker | Proposed
Monitoring | Prometheus | Under evaluation
Language model | Qwen2.5-7B-Instruct | Under evaluation
Operational knowledge | Runbooks with RAG | Proposed
Fine-tuning | To be evaluated after baseline testing | Not yet decided
User interface | To be determined | Not yet decided
Storage | To be determined | Not yet decided

<h2><span>Documentation Roadmap</span></h2><ul><li><p><span>Problem Statement and Objectives</span></p></li><li><p><span>Prototype Scope</span></p></li><li><p><span>System Architecture</span></p></li><li><p><span>Setup and Execution</span></p></li><li><p><span>Operational Runbooks</span></p></li><li><p><span>Testing and Results</span></p></li><li><p><span>Technical Decisions</span></p></li></ul><h2><span>Project Resources</span></h2><p><span>Links to the project presentation, task board, and supporting references will be added as they become available.</span></p></body></html><!--EndFragment-->
</body>
</html>