<p align="center">
  <img src="https://github.com/bcd-Aegora/aegora-frontend/raw/main/public/aeri/aegora-brand-mark.png" alt="Aegora" width="128" />
</p>

# bcd-Aegora — Organization GitHub Defaults

Organization-wide GitHub contribution policies, community templates, and the **org profile README** shown on the [bcd-Aegora](https://github.com/bcd-Aegora) organization page.

**Live console:** [https://aegora.cindypua.com/](https://aegora.cindypua.com/)

Canonical product architecture and ADRs live in [aegora-docs](https://github.com/bcd-Aegora/aegora-docs). This repository stays thin and GitHub-facing; the profile README carries the public system overview and diagrams.

## Product in one line

Aegora is a **governance control plane** for AI-agent payments: agents propose spends; preflight returns `ALLOW` / `REVIEW` / `BLOCK`; humans approve when required; settlement and evidence follow under hybrid off-chain + on-chain enforcement.

## Repositories

| Repository | Responsibility | Stack |
| --- | --- | --- |
| [aegora-frontend](https://github.com/bcd-Aegora/aegora-frontend) | Browser console: sign-in, workspace setup, spending rules, approvals, preflight, system status and transaction history | Next.js 16 App Router, TypeScript, Tailwind CSS 4 |
| [aegora-backend](https://github.com/bcd-Aegora/aegora-backend) | Control-plane API: decisions, budget reservations, approvals, payment orchestration, background workers, webhooks and the agent SDK | NestJS 12, Prisma 7, PostgreSQL, Redis, BullMQ |
| [aegora-contracts](https://github.com/bcd-Aegora/aegora-contracts) | Protocol V2 contracts: registry, payment authorization, vault settlement and evidence anchoring | Solidity, Foundry, OpenZeppelin |
| [aegora-docs](https://github.com/bcd-Aegora/aegora-docs) | Product requirements, architecture, interface ownership and decision records | Markdown |
| This repo ([`.github`](https://github.com/bcd-Aegora/.github)) | Organization profile, contribution policies and GitHub templates | GitHub community health files |

## System architecture

Hybrid **on-chain / off-chain** control plane. Humans use the Next.js console; agents use the SDK or API keys. Both call the NestJS modular monolith. PostgreSQL is the operational system of record; Redis coordinates queues and short-lived state; Protocol V2 contracts enforce registry commitments, bound payment authorization, and vault settlement.

```mermaid
flowchart TB
  subgraph Actors
    Human[Workspace humans]
    Agent[AI agent / SDK]
  end

  subgraph Presentation
    Console[Next.js console]
    IdP[OIDC IdP]
  end

  subgraph Backend["aegora-backend — modular monolith"]
    API["API /v1"]
    Core[Preflight · Policy · Risk · Trust<br/>Approvals · Payments · Audit]
    API --> Core
  end

  PG[(PostgreSQL)]
  Redis[(Redis / BullMQ)]

  subgraph Contracts["aegora-contracts — Protocol V2"]
    Registry[Registry]
    PM[PaymentManager]
    Vault[SpendVault]
  end

  Human --> Console
  Console --> IdP
  Console --> API
  Agent --> API
  Core --> PG
  Core --> Redis
  Core --> Registry
  Core --> PM
  Core --> Vault
```

```mermaid
flowchart LR
  Intent[Payment intent] --> PF[Preflight]
  PF --> D{ALLOW / REVIEW / BLOCK}
  D -->|BLOCK| Stop[No settlement]
  D -->|REVIEW| Hum[Human approval]
  Hum -->|APPROVED| Settle[Settle]
  D -->|ALLOW| Settle
  Settle --> Ev[Receipt / audit / chain evidence]
```

Full write-up: [org profile README](profile/README.md) · [ARCHITECTURE.md](https://github.com/bcd-Aegora/aegora-docs/blob/main/architecture/ARCHITECTURE.md)

## What belongs here

- `profile/README.md`: organization profile (system overview + architecture diagrams)
- Root community health files (`CONTRIBUTING.md`, `SECURITY.md`, …): defaults for repos that do not define their own
- `.github/ISSUE_TEMPLATE/` and `.github/PULL_REQUEST_TEMPLATE.md`: default issue and pull request forms
- `GOVERNANCE.md`: team engineering governance (human-facing; not enforced by GitHub)
- `AGENTS.md`: rules for coding agents working in this repo
- `LICENSE`: the license for this repo

## What does **not** belong here

- Application source, deep ADR drafts as the only copy, or Solidity
- Per-repo CI workflows (those live in each product repository)
- Per-repo `CODEOWNERS` (path owners belong in `aegora-backend`, `aegora-frontend`, `aegora-contracts`, and so on)

Deep engineering workflow: [`aegora-docs/engineering`](https://github.com/bcd-Aegora/aegora-docs/tree/main/engineering).

## Shared GitHub files

| File | Purpose |
| --- | --- |
| [Organization profile](profile/README.md) | System overview and architecture diagrams on the GitHub org page |
| [Contribution guide](CONTRIBUTING.md) | Team contribution process |
| [Security policy](SECURITY.md) | Vulnerability reporting |
| [Governance](GOVERNANCE.md) | Team engineering and review expectations |
| [Issue forms](.github/ISSUE_TEMPLATE) and [pull request template](.github/PULL_REQUEST_TEMPLATE.md) | Shared issue intake and review prompts |

Each implementation repository owns its CI workflows and path-level code ownership. Canonical product decisions live in [aegora-docs](https://github.com/bcd-Aegora/aegora-docs).
