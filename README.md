<h1 align="center">Sarvotham Golla</h1>
<p align="center"><strong>Infrastructure &amp; Platform Engineer</strong><br/>Virtualization · Systems Engineering · Infrastructure Automation · Applied AI Labs</p>

<p align="center">
  <a href="https://linkedin.com/in/sarvotham"><strong>LinkedIn</strong></a>
  &nbsp;·&nbsp;
  <a href="PORTFOLIO_PLAYBOOK.md"><strong>Engineering Playbook</strong></a>
  &nbsp;·&nbsp;
  <a href="PORTFOLIO_PHASE2.md"><strong>Lab Validation</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/sarvothamg?tab=repositories"><strong>All Repositories</strong></a>
</p>

<p align="center"><img src="assets/section-divider.svg" alt="" width="100%" /></p>

<h2 align="center">Featured Engineering Projects</h2>

<p align="center">Virtualization &amp; Migration · Cloud &amp; Systems · AI &amp; Automation</p>

<table>
  <tr>
    <td width="33%" valign="top" align="center">
      <a href="https://github.com/sarvothamg/vmware-automation"><img src="assets/cinematic/vmware.jpg" width="100%" alt="VMware Automation concept illustration" /></a><br/>
      <strong><a href="https://github.com/sarvothamg/vmware-automation">VMware Automation</a></strong><br/>
      <sub>vSphere • PowerCLI • Ansible</sub><br/>
      <a href="https://github.com/sarvothamg/vmware-automation">Explore source code →</a>
    </td>
    <td width="33%" valign="top" align="center">
      <a href="https://github.com/sarvothamg/hcx-readiness-agent"><img src="assets/cinematic/hcx.jpg" width="100%" alt="HCX Migration Readiness concept illustration" /></a><br/>
      <strong><a href="https://github.com/sarvothamg/hcx-readiness-agent">HCX Migration Readiness</a></strong><br/>
      <sub>Python • HCX • Validation</sub><br/>
      <a href="https://github.com/sarvothamg/hcx-readiness-agent">Explore source code →</a>
    </td>
    <td width="33%" valign="top" align="center">
      <a href="https://github.com/sarvothamg/cloud-infrastructure-automation"><img src="assets/cinematic/iac.jpg" width="100%" alt="Cloud Infrastructure concept illustration" /></a><br/>
      <strong><a href="https://github.com/sarvothamg/cloud-infrastructure-automation">Cloud Infrastructure</a></strong><br/>
      <sub>Terraform • AWS • Azure</sub><br/>
      <a href="https://github.com/sarvothamg/cloud-infrastructure-automation">Explore source code →</a>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top" align="center">
      <a href="https://github.com/sarvothamg/ansible-windows-automation"><img src="assets/cinematic/windows.jpg" width="100%" alt="Windows Automation concept illustration" /></a><br/>
      <strong><a href="https://github.com/sarvothamg/ansible-windows-automation">Windows Automation</a></strong><br/>
      <sub>Windows Server • AD • Ansible</sub><br/>
      <a href="https://github.com/sarvothamg/ansible-windows-automation">Explore source code →</a>
    </td>
    <td width="33%" valign="top" align="center">
      <a href="https://github.com/sarvothamg/ai-infra-ops-agent"><img src="assets/cinematic/ai-operator.png" width="100%" alt="AI Infrastructure Operations concept illustration" /></a><br/>
      <strong><a href="https://github.com/sarvothamg/ai-infra-ops-agent">AI Infrastructure Platform Lab</a></strong><br/>
      <sub>Multi-agent routing · live vLLM gateway lab · GPU scheduling simulation</sub><br/>
      <sub>FastAPI • Kubernetes policies • Prometheus / Grafana</sub><br/>
      <a href="https://github.com/sarvothamg/ai-infra-ops-agent">Explore source code →</a>
    </td>
    <td width="33%" valign="top" align="center">
      <a href="https://github.com/sarvothamg/rag-secondary-brain"><img src="assets/cinematic/rag.jpg" width="100%" alt="Knowledge Retrieval concept illustration" /></a><br/>
      <strong><a href="https://github.com/sarvothamg/rag-secondary-brain">Knowledge Retrieval</a></strong><br/>
      <sub>Python • SQLite • Retrieval</sub><br/>
      <a href="https://github.com/sarvothamg/rag-secondary-brain">Explore source code →</a>
    </td>
  </tr>
</table>

*Concept illustrations for personal lab projects; not production screenshots. AI platform uses deterministic specialist routing, synthetic GPU telemetry and default mock inference with an optional tested local vLLM backend, not a production deployment.*

## Flagship: AI Infrastructure Platform Lab

[Explore the architecture, API, tests and runbook →](https://github.com/sarvothamg/ai-infra-ops-agent/tree/main/platform_lab)

| Engineering module | Verified scope |
| --- | --- |
| Specialist orchestration | GPU, Kubernetes, virtualization and SRE handoffs; read-only recommendations |
| Inference gateway | OpenAI-style chat; optional real loopback vLLM backend (non-streaming smoke passed); buffered SSE and lab canary routing |
| GPU resource scheduling | Synthetic best-fit allocation, atomic rollback, queue recovery |
| Kubernetes platform | Tenant quota, isolation and read-only RBAC manifests |
| Observability | Prometheus metrics and Grafana dashboard configuration |

**39 local platform tests + live loopback HTTP smoke checks passed.** Docker Compose and ephemeral Kubernetes deployment, tenant objects and read-only RBAC [passed in CI](https://github.com/sarvothamg/ai-infra-ops-agent/actions/runs/52616875586). [Separate real GPU inference tests passed](https://github.com/sarvothamg/ai-infra-ops-agent/tree/main/platform_lab/gpu_validation): 2× Tesla T4 CUDA computation, Transformers and vLLM 0.36.0 offline inference in a personal notebook. [Real FastAPI-to-vLLM gateway smoke passed](https://github.com/sarvothamg/ai-infra-ops-agent/blob/main/platform_lab/gateway/EVIDENCE.md) in the owner's personal Kaggle GPU notebook (2026-12-29); gateway defaults to simulation, GPU scheduling remains simulated. All inputs are fictional.

## Portfolio Architecture

**Personal or fictional inputs → validation and policy checks → read-only recommendations or approved lab operations → automated verification.**

[Explore the engineering playbook](PORTFOLIO_PLAYBOOK.md) for the detailed architecture and validation boundaries.

<p align="center">
  <img src="assets/section-divider.svg" alt="" width="100%" />
</p>

## Technical Capabilities

| Infrastructure | Automation | Cloud &amp; Platform | Operations |
| --- | --- | --- | --- |
| VMware vSphere, HCX, Windows Server, AD | Python, PowerShell, Ansible | Terraform, AWS, Azure | GitHub Actions, policy checks, migration readiness |


<p align="center">
  <img src="assets/section-divider.svg" alt="" width="100%" />
</p>

## Standalone Automation & AI Lab Prototypes

The original 8 Phase 2 standalone Python prototypes (including [hcx-readiness-agent](https://github.com/sarvothamg/hcx-readiness-agent) featured above) are self-contained, dependency-free, and verified by **32 unit and loopback tests** with GitHub Actions CI on `main`.

- **Cloud & Orchestration**
  - [**kestra-orchestration**](https://github.com/sarvothamg/kestra-orchestration) — Fail-closed Python migration review dry run and declarative Kestra YAML template *(4 tests; YAML parsed, not executed in a live Kestra server)*.
- **AI-Assisted Infrastructure & Retrieval**
  - [**ai-infra-ops-agent**](https://github.com/sarvothamg/ai-infra-ops-agent) — [Integrated AI infrastructure platform lab](https://github.com/sarvothamg/ai-infra-ops-agent/tree/main/platform_lab) *(39 platform tests; optional live vLLM gateway and GPU scheduling simulation)*, plus original read-only triage advisor *(3 tests)*.
  - [**rag-secondary-brain**](https://github.com/sarvothamg/rag-secondary-brain) — SQLite lexical baseline plus persisted semantic vectors, MiniLM embeddings and FLAN-T5-small local generation *(9 unit tests; [real CPU inference smoke passed](https://github.com/sarvothamg/rag-secondary-brain/actions/runs/52625810337); no hosted LLM API)*.
  - [**personal-ai-assistant**](https://github.com/sarvothamg/personal-ai-assistant) — Offline time-budgeted planner for synthetic task lists *(3 tests)*.
- **Career & Productivity Systems**
  - [**ai-job-alert-agent**](https://github.com/sarvothamg/ai-job-alert-agent) — Synthetic job ranking, skill-gap analysis, and eligibility review *(4 tests; no live feeds)*.
  - [**ai-interview-practice**](https://github.com/sarvothamg/ai-interview-practice) — Mock technical questions with a transparent keyword rubric *(2 tests)*.
  - [**job-interview-dashboard**](https://github.com/sarvothamg/job-interview-dashboard) — Portable static HTML dashboard and career snapshot renderer with XSS-safe escaping *(7 tests)*.

<p align="center">
  <img src="assets/section-divider.svg" alt="" width="100%" />
</p>

## Engineering Standards & Lab Boundaries

- **Safety by default:** TLS certificate validation enabled, explicit `lab_change_approved=true` gates on mutating playbooks, least-privilege CIDR/security-group rules, and keeping credentials out of source control.
- **Offline verification:** Python `unittest` and HTTP loopback tests, `terraform fmt`/`validate`, `ansible-playbook --syntax-check`, and PowerShell AST parsing are configured in GitHub Actions. See individual repository runs for the latest results.
- **Personal lab scope:** All repositories use fictional datasets and `example.com` hostnames. They do not connect to employer systems, provision paid cloud infrastructure, or invoke hosted AI APIs. Currently exploring VMware Cloud Foundation, Kubernetes, and policy-as-code.
