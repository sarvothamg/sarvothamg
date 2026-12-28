# Phase 2 standalone portfolio scope

Each project has its own repository, README, example, unit tests and CI workflow. All use fictional data only.

| Project | Repository | Validation scope |
|---|---|---|
| HCX-style readiness | [hcx-readiness-agent](https://github.com/sarvothamg/hcx-readiness-agent) | Six tests; fictional capacity and evidence gates |
| AI job alert | [ai-job-alert-agent](https://github.com/sarvothamg/ai-job-alert-agent) | Four tests; synthetic job ranking, no live feeds |
| Kestra orchestration | [kestra-orchestration](https://github.com/sarvothamg/kestra-orchestration) | Four tests; Python dry-run only; YAML not executed in Kestra |
| Infrastructure ops advisor | [ai-infra-ops-agent](https://github.com/sarvothamg/ai-infra-ops-agent) | Three tests; deterministic read-only alert triage |
| Personal planning assistant | [personal-ai-assistant](https://github.com/sarvothamg/personal-ai-assistant) | Three tests; synthetic time-budgeted planning |
| Secondary brain | [rag-secondary-brain](https://github.com/sarvothamg/rag-secondary-brain) | Three tests; lexical SQLite retrieval, no vector/LLM |
| Mock interview practice | [ai-interview-practice](https://github.com/sarvothamg/ai-interview-practice) | Two tests; deterministic rubric |
| Job and interview dashboard | [job-interview-dashboard](https://github.com/sarvothamg/job-interview-dashboard) | Seven tests; static fictional HTML, career snapshot renderer, and JSON input |

32 local standalone tests passed. Each repository has its own Actions workflow; see its Actions tab for run results. No live external integrations, credentials, deployments, or paid services. Original grouped implementations remain intact.
