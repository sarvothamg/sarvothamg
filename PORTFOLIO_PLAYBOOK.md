# Personal Portfolio Development Playbook

Use this playbook with an AI coding assistant for one task at a time.

## Rules

- Use only fictional datasets, example.com hostnames, and authorized personal lab resources.
- Never use employer source code, exports, internal infrastructure, tickets, credentials or screenshots.
- Never commit real credentials, local environment files, state files or logs containing secrets.
- Start by inspecting existing files and open pull requests; preserve working code.
- Work on a feature branch. Do not force-push, deploy infrastructure or merge into main without owner review.
- No real API calls or paid cloud resources unless separately authorized.
- Explain assumptions, report actual test output and distinguish offline validation from live execution.

## Definition of done

1. A small working feature with clear input/output and error handling.
2. Synthetic examples and tests for success, failure and edge cases.
3. README with exact run commands, expected output and limitations.
4. Local tests executed and results recorded.
5. CI configured where useful; inspect the actual run and correct failures.
6. Reviewable pull request with test evidence, scope and open risks.

## Next tasks, in priority order

- Review the existing VMware, Windows and cloud draft pull requests and actual CI results.
- Fix remaining VMware example issues: credential placeholders, TLS validation, controller delegation, and explicit change approval. Test syntax without contacting real infrastructure.
- Develop an offline API layer for the readiness lab, then test it with fictional data.
- Verify Windows playbooks only in an authorized personal Windows lab.
- Improve Terraform examples with least-privilege networking and provider validation; do not apply automatically.
- Replace cloud Ansible placeholder directories with a small testable lab example.
- Add screenshots or a demo only after reproducible evidence is available.
