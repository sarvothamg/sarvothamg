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

<p align="center"><strong>12 repositories · 32 standalone tests · GitHub Actions · Personal lab scope</strong></p>

<p align="center">
  <img src="assets/section-divider.svg" alt="" width="100%" />
</p>

## Featured Projects

<p align="center">
  <a href="https://github.com/sarvothamg/vmware-automation"><img src="assets/featured-vmware-v2.svg" alt="VMware Automation — vSphere automation with Ansible, PowerCLI and offline migration readiness APIs." width="48%" /></a>
  <a href="https://github.com/sarvothamg/hcx-readiness-agent"><img src="assets/featured-hcx-v2.svg" alt="HCX Readiness Agent — Capacity and evidence preflight with fail-closed approval gates." width="48%" /></a>
</p>

<p align="center">
  <a href="https://github.com/sarvothamg/cloud-infrastructure-automation"><img src="assets/featured-cloud-v2.svg" alt="Cloud Infrastructure — AWS and Azure Terraform templates, CIDR planning and policy checks." width="48%" /></a>
  <a href="https://github.com/sarvothamg/ansible-windows-automation"><img src="assets/featured-windows-v2.svg" alt="Windows Automation — Windows Server playbooks with WinRM HTTPS and explicit change approvals." width="48%" /></a>
</p>

<p align="center">
  <a href="https://github.com/sarvothamg/ai-infra-ops-agent"><img src="assets/featured-ops-v2.svg" alt="AI Infrastructure Ops — Read-only fictional alert triage and deterministic recommendations." width="48%" /></a>
  <a href="https://github.com/sarvothamg/rag-secondary-brain"><img src="assets/featured-rag-v2.svg" alt="Secondary Brain — Local SQLite lexical retrieval with source references and evidence excerpts." width="48%" /></a>
</p>

## Portfolio Architecture

**Personal or fictional inputs → validation and policy checks → read-only recommendations or approved lab operations → automated verification.**

[Explore the engineering playbook](PORTFOLIO_PLAYBOOK.md) for the detailed architecture and validation boundaries.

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
- **Offline verification:** Python `unittest` and HTTP loopback tests, `terraform fmt`/`validate`, `ansible-playbook --syntax-check`, and PowerShell AST parsing are configured in GitHub Actions. See individual repository runs for the latest results.
- **Personal lab scope:** All repositories use fictional datasets and `example.com` hostnames. They do not connect to employer systems, provision paid cloud infrastructure, or invoke hosted AI APIs. Currently exploring VMware Cloud Foundation, Kubernetes, and policy-as-code.
