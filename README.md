# Sarvotham Golla

**Infrastructure & Platform Engineer**  
Virtualization · Infrastructure Automation · Cloud & DevOps · Applied AI Labs

I work across VMware infrastructure, Windows platforms and automation, with a focus on reliable migrations, repeatable operations and safe, verifiable changes.

[LinkedIn](https://linkedin.com/in/sarvotham) · [All repositories](https://github.com/sarvothamg?tab=repositories) · [Technical validation](PORTFOLIO_PHASE2.md)

---

## Featured engineering projects

| Project | Engineering focus |
| :--- | :--- |
| **[VMware Automation](https://github.com/sarvothamg/vmware-automation)** | Ansible and PowerCLI, migration readiness REST API, deterministic risk triage |
| **[HCX Readiness Agent](https://github.com/sarvothamg/hcx-readiness-agent)** | Offline migration preflight, capacity assessment and evidence-based approval gates |
| **[Windows Automation](https://github.com/sarvothamg/ansible-windows-automation)** | Windows Server administration, WinRM HTTPS, TLS validation and approval-gated playbooks |
| **[Cloud Infrastructure Automation](https://github.com/sarvothamg/cloud-infrastructure-automation)** | AWS/Azure Terraform examples, CIDR planning, policy-as-code and Ansible compliance |

## Technical toolkit

| Domain | Technologies |
| :--- | :--- |
| Virtualization | VMware vSphere, ESXi, vCenter, PowerCLI, HCX |
| Systems | Windows Server, Active Directory, WinRM, PowerShell |
| Automation | Python, Ansible, REST APIs |
| Cloud & delivery | AWS, Azure, Terraform, GitHub Actions |
| Current learning | VMware Cloud Foundation, Kubernetes, applied AI engineering |

## Additional projects

**Operations & orchestration**  
[Infrastructure Ops Advisor](https://github.com/sarvothamg/ai-infra-ops-agent) — offline alert triage · [Kestra Orchestration](https://github.com/sarvothamg/kestra-orchestration) — workflow templates and Python dry runs.

**AI-inspired productivity**  
[Secondary Brain](https://github.com/sarvothamg/rag-secondary-brain) — SQLite lexical retrieval with sources · [Personal AI Assistant](https://github.com/sarvothamg/personal-ai-assistant) — deterministic task planning.

**Career tools**  
[Job Alert Agent](https://github.com/sarvothamg/ai-job-alert-agent) — synthetic job ranking · [Interview Practice](https://github.com/sarvothamg/ai-interview-practice) — mock interview rubrics · [Career Dashboard](https://github.com/sarvothamg/job-interview-dashboard) — static HTML and JSON snapshot renderer.

## Engineering standards

- Explicit approval gates, least-privilege defaults and secure transport.
- Automated checks: Python unit and loopback HTTP tests, Terraform validation, Ansible syntax/local checks and PowerShell parsing.
- **11 project repositories** · **8 standalone prototypes** · **32 passing standalone lab tests reported in the [validation record](PORTFOLIO_PHASE2.md)**.

<details>
<summary><strong>Portfolio architecture and validation scope</strong></summary>

```mermaid
flowchart TD
    HUB["Portfolio hub"]
    HUB --> INF["Infrastructure & virtualization<br/>VMware · HCX · Windows"]
    HUB --> CLD["Cloud & DevOps<br/>Terraform · Kestra"]
    HUB --> AI["AI-inspired tools<br/>Ops · Retrieval · Planning"]
    HUB --> CAREER["Career tools<br/>Job alerts · Interviews · Dashboard"]
    INF --> CI["Offline verification<br/>Tests · Syntax checks · CI"]
    CLD --> CI
    AI --> CI
    CAREER --> CI
```

These are personal lab projects using fictional data, not employer systems or production deployments. AI-inspired examples use deterministic logic or lexical retrieval rather than hosted LLM inference. Live HCX, vCenter, WinRM and Kestra service execution is outside the current offline validation scope. Original grouped examples are retained in their source repositories.

[Portfolio playbook](PORTFOLIO_PLAYBOOK.md) · [Detailed lab validation](PORTFOLIO_PHASE2.md)

</details>
