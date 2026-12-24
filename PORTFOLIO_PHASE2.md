# Phase 2 portfolio scope

All examples use fictional personal lab data and run without accounts or paid services. They are prototypes, not production integrations.

| Project | Evidence | Validation scope |
|---|---|---|
| HCX-style readiness | [Preflight lab](https://github.com/sarvothamg/vmware-automation/blob/main/migration_lab/HCX_READINESS.md) | Six local Python tests; no HCX connection |
| AI job alert | [Lab guide](https://github.com/sarvothamg/cloud-infrastructure-automation/tree/main/personal_ai_labs) | Synthetic posting ranking, no external feed |
| Kestra orchestration | [Flow template](https://github.com/sarvothamg/cloud-infrastructure-automation/blob/main/kestra/migration_review.yml) | YAML parsed; independent Python dry-run tested; no Kestra runtime |
| Infrastructure ops advisor | [Lab guide](https://github.com/sarvothamg/cloud-infrastructure-automation/tree/main/personal_ai_labs) | Deterministic fictional alert triage, read-only |
| Personal assistant | [Lab guide](https://github.com/sarvothamg/cloud-infrastructure-automation/tree/main/personal_ai_labs) | Time-budgeted planning |
| Secondary brain | [Lab guide](https://github.com/sarvothamg/cloud-infrastructure-automation/tree/main/personal_ai_labs) | SQLite lexical retrieval, no generative or vector model |
| Interview practice | [Lab guide](https://github.com/sarvothamg/cloud-infrastructure-automation/tree/main/personal_ai_labs) | Mock question bank and deterministic rubric |
| Job and interview dashboard | [Lab guide](https://github.com/sarvothamg/cloud-infrastructure-automation/tree/main/personal_ai_labs) | Local static HTML and JSON output |

The seven shared labs have 15 local Python tests; together with the HCX-style lab, 21 new tests passed locally. See [cloud PR #3](https://github.com/sarvothamg/cloud-infrastructure-automation/pull/3) and [VMware PR #4](https://github.com/sarvothamg/vmware-automation/pull/4) for CI records. No live infrastructure, external accounts, credentials, or deployments are required.
