# Sarvotham Golla

**Infrastructure & Platform Engineer | VMware | Windows | Cloud | AI-Assisted Automation**

I build practical infrastructure automation using Python, PowerShell, Ansible and Terraform, with an emphasis on repeatability, least privilege, and verifiable changes.

[LinkedIn](https://linkedin.com/in/sarvotham) · [Portfolio playbook](PORTFOLIO_PLAYBOOK.md) · [Lab validation details](PORTFOLIO_PHASE2.md)

## Portfolio at a glance

**12 repositories** — 11 technical project repositories and this profile hub. The eight standalone Python lab prototypes have 32 passing local tests and green GitHub Actions workflows on their main branches.

| Area | Projects |
| --- | ---: |
| Infrastructure & Virtualization | 3 |
| Cloud & DevOps | 2 |
| AI & Intelligent Automation | 3 |
| Career & Productivity | 3 |

## Portfolio architecture

```mermaid
flowchart TD
    HUB["Portfolio hub"]
    HUB --> INF["Infrastructure and virtualization<br/>VMware automation · HCX readiness<br/>Windows automation"]
    HUB --> CLD["Cloud and DevOps<br/>Cloud infrastructure · Kestra"]
    HUB --> AI["AI and intelligent automation<br/>Infra ops · Secondary brain<br/>Personal assistant"]
    HUB --> CAREER["Career and productivity<br/>Job alert · Interview practice<br/>Job dashboard"]
    INF --> CI["Offline verification<br/>GitHub Actions · Python tests<br/>Terraform validation · Syntax checks"]
    CLD --> CI
    AI --> CI
    CAREER --> CI
```

## Projects

### Infrastructure & Virtualization

| Repository | What it demonstrates |
| --- | --- |
| [vmware-automation](https://github.com/sarvothamg/vmware-automation) | Ansible and PowerCLI labs, migration readiness API and deterministic triage. |
| [hcx-readiness-agent](https://github.com/sarvothamg/hcx-readiness-agent) | Offline HCX-style evidence and capacity preflight; six tests. |
| [ansible-windows-automation](https://github.com/sarvothamg/ansible-windows-automation) | WinRM HTTPS, TLS validation, approval-gated Windows playbooks. |

### Cloud & DevOps

| Repository | What it demonstrates |
| --- | --- |
| [cloud-infrastructure-automation](https://github.com/sarvothamg/cloud-infrastructure-automation) | AWS/Azure Terraform skeletons, CIDR planning, policy-as-code and localhost Ansible. |
| [kestra-orchestration](https://github.com/sarvothamg/kestra-orchestration) | Fail-closed Python dry run and Kestra YAML template; no Kestra runtime execution. |

### AI & Intelligent Automation

| Repository | What it demonstrates |
| --- | --- |
| [ai-infra-ops-agent](https://github.com/sarvothamg/ai-infra-ops-agent) | Read-only deterministic infrastructure alert triage. |
| [rag-secondary-brain](https://github.com/sarvothamg/rag-secondary-brain) | SQLite lexical retrieval with source references; no vector model or LLM. |
| [personal-ai-assistant](https://github.com/sarvothamg/personal-ai-assistant) | Offline time-budgeted planning of fictional tasks. |

### Career & Productivity

| Repository | What it demonstrates |
| --- | --- |
| [ai-job-alert-agent](https://github.com/sarvothamg/ai-job-alert-agent) | Synthetic job ranking, skill gaps and eligibility review; no live job feeds. |
| [ai-interview-practice](https://github.com/sarvothamg/ai-interview-practice) | Mock questions and deterministic practice rubric. |
| [job-interview-dashboard](https://github.com/sarvothamg/job-interview-dashboard) | Portable static HTML and career snapshot dashboard with fictional job and interview records. |

## Engineering and validation

- Infrastructure safety: fictional data, TLS validation, explicit approval checks and least-privilege defaults.
- Automated verification: Python unit and HTTP loopback tests, Terraform formatting and validation, Ansible syntax/local checks, PowerShell AST parsing.
- AI lab boundaries: deterministic triage, mock interview rubrics and lexical retrieval, not hosted AI inference or live external integrations.

**Personal lab portfolio only.** All examples use fictional data; they do not connect to real employer systems or provision paid resources. The HCX and Kestra projects model workflows offline; their real service integrations have not been validated. Original grouped examples remain in their source repositories for historical reference.

## Technical focus and learning

- VMware vSphere, PowerCLI, vCenter and migration readiness
- Windows Server, Active Directory, WinRM and Ansible
- AWS, Azure, Terraform and GitHub Actions
- Python APIs, automation safety and AI engineering fundamentals
- Currently learning: VMware Cloud Foundation, Kubernetes and policy-as-code

[Project validation details](PORTFOLIO_PHASE2.md)
