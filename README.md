# disputeiq-io/.github (`diq-org-github`)

Organization profile, shared governance templates, and reusable GitHub Actions CI workflows for **DisputeIQ**.

## Contents

- **Organization Profile**: [`profile/README.md`](profile/README.md) — displayed on the `disputeiq-io` GitHub organization overview page.
- **Reusable Workflows** (`.github/workflows/`):
  - `java-service.yml` — Gradle 8.10.2 / Java 21 build, Checkstyle, test, and container image workflow.
  - `web-app.yml` — Node 20 / Vite build, ESLint, Prettier, TypeScript, and Vitest workflow.
  - `helm-chart.yml` — Helm chart lint and packaging workflow.
- **Governance & Tooling Hygiene**: `AGENTS.md`, `commitlint.config.mjs`, `renovate.json`, `.editorconfig`, `.github/CODEOWNERS`, `.github/pull_request_template.md`.
