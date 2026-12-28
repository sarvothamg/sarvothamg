<p align="center">
  <img src="assets/hero-banner.svg" alt="Sarvotham Golla — Infrastructure & Platform Engineer" width="100%" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/sarvotham"><strong>LinkedIn</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="PORTFOLIO_PLAYBOOK.md"><strong>Engineering Playbook</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="PORTFOLIO_PHASE2.md"><strong>Phase 2 Validation</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/sarvothamg?tab=repositories"><strong>All 12 Repositories</strong></a>
</p>

<p align="center">
  <img src="assets/metrics-strip.svg" alt="Portfolio Metrics: 12 Repositories, 32 Standalone Tests, Offline Lab Scope, GitHub Actions CI" width="100%" />
</p>

<p align="center">
  <img src="assets/section-divider.svg" alt="" width="100%" />
</p>

## Featured Engineering Systems

<p align="center">
  <a href="https://github.com/sarvothamg/vmware-automation">
    <img src="assets/card-vmware.svg" alt="vmware-automation: Ansible, PowerCLI, Loopback REST API, and Deterministic Triage" width="49%" />
  </a>
  <a href="https://github.com/sarvothamg/hcx-readiness-agent">
    <img src="assets/card-hcx.svg" alt="hcx-readiness-agent: Offline HCX-Style Evidence and Capacity Preflight (6 Tests)" width="49%" />
  </a>
  <br />
  <a href="https://github.com/sarvothamg/cloud-infrastructure-automation">
    <img src="assets/card-cloud.svg" alt="cloud-infrastructure-automation: AWS & Azure Terraform, CIDR Planner, Policy-as-Code, Localhost Ansible" width="49%" />
  </a>
  <a href="https://github.com/sarvothamg/ansible-windows-automation">
    <img src="assets/card-windows.svg" alt="ansible-windows-automation: WinRM HTTPS, TLS Validation, Approval-Gated Windows Playbooks" width="49%" />
  </a>
</p>

<p align="center">
  <img src="assets/section-divider.svg" alt="" width="100%" />
</p>

## Portfolio Architecture

<p align="center">
  <img src="assets/architecture.svg" alt="Portfolio Engineering and Offline Verification Architecture" width="100%" />
</p>

<p align="center">
  <img src="assets/section-divider.svg" alt="" width="100%" />
</p>

## Technical Capabilities

<p align="center">
  <img src="assets/skills-matrix.svg" alt="Technical Capabilities across Virtualization, Automation, Cloud, and AI-Assisted Ops" width="100%" />
</p>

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
- **Offline verification:** Python `unittest` and HTTP loopback tests, `terraform fmt`/`validate`, `ansible-playbook --syntax-check`, and PowerShell AST parsing run via GitHub Actions.
- **Personal lab scope:** All repositories use fictional datasets and `example.com` hostnames. They do not connect to employer systems, provision paid cloud infrastructure, or invoke hosted AI APIs. Currently exploring VMware Cloud Foundation, Kubernetes, and policy-as-code.
