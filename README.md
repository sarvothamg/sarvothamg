<h1 align="center">Sarvotham Golla</h1>
<p align="center"><strong>Infrastructure &amp; Platform Engineer</strong><br/>VMware · HCX · Windows · Cloud · Automation</p>

<p align="center">
  <a href="https://linkedin.com/in/sarvotham"><strong>LinkedIn</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="PORTFOLIO_PLAYBOOK.md"><strong>Engineering Playbook</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="PORTFOLIO_PHASE2.md"><strong>Phase 2 Validation</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/sarvothamg?tab=repositories"><strong>All 12 Repositories</strong></a>
</p>

<p align="center"><strong>12 repositories · 32 standalone tests · GitHub Actions · Personal lab scope</strong></p>

<p align="center">
  <img src="assets/section-divider.svg" alt="" width="100%" />
</p>

## Featured Projects

<p align="center">
  <a href="https://github.com/sarvothamg/vmware-automation"><img src="assets/cinematic/vmware.jpg" width="32%" alt="VMware Automation — vSphere automation with Ansible, PowerCLI and readiness APIs." /></a>
  <a href="https://github.com/sarvothamg/hcx-readiness-agent"><img src="assets/cinematic/hcx.jpg" width="32%" alt="HCX Readiness Agent — Offline capacity and evidence checks with fail-closed approval gates." /></a>
  <a href="https://github.com/sarvothamg/cloud-infrastructure-automation"><img src="assets/cinematic/iac.jpg" width="32%" alt="Cloud Infrastructure — Terraform templates, network planning and policy checks for AWS and Azure." /></a>
</p>

<p align="center">
  <a href="https://github.com/sarvothamg/ansible-windows-automation"><img src="assets/cinematic/windows.jpg" width="32%" alt="Windows Automation — Windows Server playbooks with WinRM HTTPS and explicit change approvals." /></a>
  <a href="https://github.com/sarvothamg/ai-infra-ops-agent"><img src="assets/cinematic/ops.jpg" width="32%" alt="AI Infrastructure Ops — Read-only alert triage and deterministic recommendations using fictional data." /></a>
  <a href="https://github.com/sarvothamg/rag-secondary-brain"><img src="assets/cinematic/rag.jpg" width="32%" alt="Secondary Brain — Local SQLite search with source IDs and evidence excerpts." /></a>
</p>

*Concept illustrations for personal lab projects; click any card to explore its source code.*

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

All 8 Phase 2 standalone Python prototypes (including [hcx-readiness-agent](https://github.com/sarvothamg/hcx-readiness-agent) featured above) are self-contained, dependency-free, and verified by **32 unit and loopback tests** with GitHub Actions CI on `main`.

- **Cloud & Orchestration**
  - [**kestra-orchestration**](https://github.com/sarvothamg/kestra-orchestration) — Fail-closed Python migration review dry run and declarative Kestra YAML template *(4 tests; YAML parsed, not executed in a live Kestra server)*.
- **AI-Assisted Infrastructure & Retrieval**
  - [**ai-infra-ops-agent**](https://github.com/sarvothamg/ai-infra-ops-agent) — Deterministic, read-only alert deduplication and triage advisor *(3 tests; fictional alerts only)*.
  - [**rag-secondary-brain**](https://github.com/sarvothamg/rag-secondary-brain) — SQLite-backed lexical retrieval with source IDs and evidence excerpts *(3 tests; no vector embeddings or hosted LLM)*.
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
