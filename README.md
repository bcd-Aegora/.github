<p align="center">
  <img src="https://github.com/bcd-Aegora/aegora-frontend/raw/main/public/aeri/aegora-brand-mark.png" alt="Aegora" width="128" />
</p>

# bcd-Aegora — Organization GitHub Defaults

Organization-wide GitHub contribution policies, community templates, and the org profile README.

**Live console:** [https://aegora.cindypua.com/](https://aegora.cindypua.com/)

## Repositories

| Repository | Responsibility | Stack |
| --- | --- | --- |
| [aegora-frontend](https://github.com/bcd-Aegora/aegora-frontend) | Browser console: sign-in, workspace setup, spending rules, approvals, preflight, system status and transaction history | Next.js 16 App Router, TypeScript, Tailwind CSS 4 |
| [aegora-backend](https://github.com/bcd-Aegora/aegora-backend) | Control-plane API: decisions, budget reservations, approvals, payment orchestration, background workers, webhooks and the agent SDK | NestJS 12, Prisma 7, PostgreSQL, Redis, BullMQ |
| [aegora-contracts](https://github.com/bcd-Aegora/aegora-contracts) | Protocol V2 contracts: registry, payment authorization, vault settlement and evidence anchoring | Solidity, Foundry, OpenZeppelin |
| [aegora-docs](https://github.com/bcd-Aegora/aegora-docs) | Product requirements, architecture, interface ownership and decision records | Markdown |
| This repo ([`.github`](https://github.com/bcd-Aegora/.github)) | Organization profile, contribution policies and GitHub templates | GitHub community health files |

## What belongs here

- `profile/README.md`: the organization profile shown on the GitHub organization page
- Root community health files (`CONTRIBUTING.md`, `SECURITY.md`, …): defaults for repos that do not define their own
- `.github/ISSUE_TEMPLATE/` and `.github/PULL_REQUEST_TEMPLATE.md`: default issue and pull request forms
- `GOVERNANCE.md`: team engineering governance (human-facing; not enforced by GitHub)
- `AGENTS.md`: rules for coding agents working in this repo
- `LICENSE`: the license for this repo

## What does **not** belong here

- Application source, PRDs, ADRs, or Solidity
- Per-repo CI workflows, which live in each product repository
- Per-repo `CODEOWNERS`. Path owners belong in `aegora-backend`, `aegora-frontend`, `aegora-contracts`, and so on.

Deep engineering workflow lives in [`aegora-docs/engineering`](https://github.com/bcd-Aegora/aegora-docs/tree/main/engineering). Keep this repository thin and GitHub-facing.

## Shared GitHub files

| File | Purpose |
| --- | --- |
| [Organization profile](profile/README.md) | System overview displayed on the GitHub organization page |
| [Contribution guide](CONTRIBUTING.md) | Team contribution process |
| [Security policy](SECURITY.md) | Vulnerability reporting |
| [Governance](GOVERNANCE.md) | Team engineering and review expectations |
| [Issue forms](.github/ISSUE_TEMPLATE) and [pull request template](.github/PULL_REQUEST_TEMPLATE.md) | Shared issue intake and review prompts |

Each implementation repository owns its CI workflows and path-level code ownership. Canonical product architecture and decisions live in [aegora-docs](https://github.com/bcd-Aegora/aegora-docs).
