# Sarvotham Golla

Infrastructure & Platform Engineer | VMware | Windows | Cloud | AI-Assisted Automation

I build practical infrastructure automation using Python, PowerShell, Ansible, and Terraform. This portfolio uses **fictional personal lab data only** (`example.com`, RFC 5737 documentation CIDRs) to demonstrate repeatable workflows, least-privilege defaults, automated tests, and explicit safety gates.

## Portfolio Architecture

```mermaid
flowchart LR
    subgraph Profile["Portfolio Hub (sarvothamg)"]
        HUB["Profile + Playbook"]
    end

    subgraph Labs["Active Infrastructure & AI Labs"]
        VMW["vmware-automation<br/>Ansible (vmware.vmware) + PowerCLI<br/>Migration Readiness API + AI Advisor"]
        CLD["cloud-infrastructure-automation<br/>AWS/Azure Terraform (Least Privilege)<br/>Policy-as-Code + Offline Ansible"]
        WIN["ansible-windows-automation<br/>WinRM HTTPS + TLS Validation<br/>Gated Playbooks + Syntax CI"]
    end

    subgraph Gates["Automated Offline Verification"]
        CI["GitHub Actions<br/>Python unittest · Terraform validate<br/>Ansible syntax · PowerShell AST"]
    end

    HUB --> VMW
    HUB --> CLD
    HUB --> WIN
    VMW -.-> CI
    CLD -.-> CI
    WIN -.-> CI
```

## Featured Repositories & Key Milestones

| Repository | What It Demonstrates | Pull Requests |
| --- | --- | --- |
| [vmware-automation](https://github.com/sarvothamg/vmware-automation) | `vmware.vmware` Ansible playbooks & `vmware_info` role, hardened PowerCLI scripts (`SupportsShouldProcess`), offline VM migration readiness simulator, loopback REST API, and deterministic AI triage advisor | [PR #1: Migration lab](https://github.com/sarvothamg/vmware-automation/pull/1) · [PR #2: Lab hardening & syntax CI](https://github.com/sarvothamg/vmware-automation/pull/2) · [PR #3: REST API & AI advisor](https://github.com/sarvothamg/vmware-automation/pull/3) |
| [cloud-infrastructure-automation](https://github.com/sarvothamg/cloud-infrastructure-automation) | Non-overlapping AWS (`10.10.0.0/16`) & Azure (`10.20.0.0/16`) Terraform skeletons, least-privilege SG/NSG rules, CIDR planner, offline Python policy-as-code checker, and localhost Ansible compliance playbooks | [PR #1: CIDR planner](https://github.com/sarvothamg/cloud-infrastructure-automation/pull/1) · [PR #2: Terraform hardening & Ansible lab](https://github.com/sarvothamg/cloud-infrastructure-automation/pull/2) |
| [ansible-windows-automation](https://github.com/sarvothamg/ansible-windows-automation) | WinRM HTTPS Windows Server playbooks with TLS certificate validation, env-var credentials, explicit change-approval gates, and syntax CI | [PR #1: Lab safety & CI](https://github.com/sarvothamg/ansible-windows-automation/pull/1) · [PR #2: Architecture docs](https://github.com/sarvothamg/ansible-windows-automation/pull/2) |

> **Validation note:** GitHub Actions runs offline unit tests, HTTP loopback integration tests, Terraform `fmt`/`validate`, Python policy checks, Ansible syntax/local checks, and PowerShell AST parsing. Offline checks are explicitly separated from live infrastructure execution.

## Technical Focus

- **Virtualization & Migration:** VMware vSphere, vCenter, PowerCLI, migration preflight automation
- **Windows & Automation:** Windows Server, Active Directory, PowerShell, Ansible, WinRM
- **Cloud & IaC:** AWS, Azure, Terraform, policy-as-code, CI/CD with GitHub Actions
- **Software & AI Engineering:** Python REST APIs, OpenAPI schemas, deterministic triage advisors, pluggable LLM safety boundaries

## Currently Learning & Building

- Terraform security hardening, policy-as-code, and Kubernetes fundamentals
- VMware Cloud Foundation (VCF) workflows
- AI-assisted engineering with strict verification gates and offline testability

[LinkedIn](https://linkedin.com/in/sarvotham) · [Portfolio development playbook](PORTFOLIO_PLAYBOOK.md)

## Phase 2 — Standalone offline engineering and AI prototypes

- [HCX-style readiness](https://github.com/sarvothamg/hcx-readiness-agent) — Six tests; fictional capacity and evidence gates.
- [AI job alert](https://github.com/sarvothamg/ai-job-alert-agent) — Four tests; synthetic job ranking, no live feeds.
- [Kestra orchestration](https://github.com/sarvothamg/kestra-orchestration) — Four tests; Python dry-run only; YAML not executed in Kestra.
- [Infrastructure ops advisor](https://github.com/sarvothamg/ai-infra-ops-agent) — Three tests; deterministic read-only alert triage.
- [Personal planning assistant](https://github.com/sarvothamg/personal-ai-assistant) — Three tests; synthetic time-budgeted planning.
- [Secondary brain](https://github.com/sarvothamg/rag-secondary-brain) — Three tests; lexical SQLite retrieval, no vector/LLM.
- [Mock interview practice](https://github.com/sarvothamg/ai-interview-practice) — Two tests; deterministic rubric.
- [Job and interview dashboard](https://github.com/sarvothamg/job-interview-dashboard) — Two tests; static fictional HTML and JSON input.

All eight are synthetic-data personal lab prototypes; no live systems, job feeds, paid services or hosted AI inference. The original grouped labs remain in the VMware and cloud repositories as historical integration examples.

[Phase 2 scope and validation](PORTFOLIO_PHASE2.md)
