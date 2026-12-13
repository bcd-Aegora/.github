<p align="center">
  <img src="https://github.com/bcd-Aegora/aegora-frontend/raw/main/public/aeri/aegora-brand-mark.png" alt="Aegora" width="160" />
</p>

# Aegora

Aegora is a **governance and trust control plane** for payments made by AI agents. It sits between an agent and the payment rail: the agent proposes a spend; Aegora decides whether that spend is permitted, needs a human, or must stop — then keeps verifiable evidence of why.

A workspace registers agents and paid services, publishes versioned spending policies, and runs **preflight** before settlement. Decisions are deterministic: `ALLOW`, `REVIEW`, or `BLOCK`. Humans never hand the agent an ungated org wallet.

[Live console](https://aegora.cindypua.com/) · [Product requirements](https://github.com/bcd-Aegora/aegora-docs/blob/main/PRD.md) · [System architecture](https://github.com/bcd-Aegora/aegora-docs/blob/main/architecture/ARCHITECTURE.md) · [ADR index](https://github.com/bcd-Aegora/aegora-docs/tree/main/adr)

> Protocol V2 contracts are **unaudited** and not production-ready for real funds.

## What problem it solves

Machine-payment protocols (for example x402) answer *how* software can pay. Organizations still need to answer *whether* this agent may pay this amount to this provider under the current policy — with budget limits, risk checks, human escalation, and an audit trail that links policy → decision → approval → settlement.

## Key features

- **Deterministic preflight.** Policy, trust, and risk evaluation returns `ALLOW`, `REVIEW`, or `BLOCK` with reason codes. Model output is never treated as payment authorization.
- **Versioned policies and budget holds.** Eligible requests reserve budget atomically. Holds release on confirmed failure and stay held while an on-chain outcome is uncertain.
- **Human approvals.** `REVIEW` creates an approval ticket. Approvers can link a wallet and sign EIP-712 payloads; settlement waits for a valid approval.
- **Hybrid enforcement.** PostgreSQL is the operational system of record. Protocol V2 contracts add on-chain registry state, bound payment authorization, vault settlement, and optional evidence anchors.
- **Receipts and recovery.** Transactions and receipts are recorded. Reconciliation reads chain state and never starts a second payment.
- **Operations and integrations.** System status for owners/admins, API keys, signed webhooks, and a TypeScript agent SDK that guards tools with preflight before settle.

## Repositories

| Repository | Responsibility | Stack |
| --- | --- | --- |
| [aegora-frontend](https://github.com/bcd-Aegora/aegora-frontend) | Browser console: sign-in, workspace setup, agents, policies, services, approvals, preflight, status, transaction history | Next.js 16 App Router, TypeScript, Tailwind CSS 4 |
| [aegora-backend](https://github.com/bcd-Aegora/aegora-backend) | Control-plane API: RBAC, preflight, budgets, approvals, payment orchestration, workers, webhooks, agent SDK | NestJS 12, Prisma 7, PostgreSQL, Redis, BullMQ |
| [aegora-contracts](https://github.com/bcd-Aegora/aegora-contracts) | Protocol V2: registry, payment authorization, vault settlement, evidence anchoring | Solidity, Foundry, OpenZeppelin |
| [aegora-docs](https://github.com/bcd-Aegora/aegora-docs) | PRD, architecture, interface ownership, ADRs | Markdown |
| [`.github`](https://github.com/bcd-Aegora/.github) | Org profile, contribution defaults, issue/PR templates | GitHub community health files |

## System architecture

Aegora uses a **hybrid on-chain / off-chain** design. The backend is a **modular monolith** with ports-and-adapters boundaries (not microservices).

```mermaid
flowchart TB
  subgraph Actors
    Human[Workspace humans<br/>OWNER / ADMIN / DEVELOPER / REVIEWER]
    Agent[AI agent / integrator]
  end

  subgraph Presentation
    Console[Next.js console]
    SDK[Agent SDK / API keys]
    IdP[OIDC identity provider]
  end

  subgraph ControlPlane["Control plane — NestJS modular monolith"]
    API[HTTP API /v1]
    Gov[Governance core<br/>agents · policies · providers<br/>preflight · risk · trust<br/>approvals · payments · audit]
    API --> Gov
  end

  subgraph Data
    PG[(PostgreSQL<br/>system of record)]
    Redis[(Redis / BullMQ<br/>queues · locks · velocity)]
  end

  subgraph Chain["Blockchain — Protocol V2"]
    Registry[AegoraRegistry]
    Manager[AegoraPaymentManager]
    Vault[AegoraSpendVault]
    Evidence[Evidence anchors]
  end

  subgraph Rails
    X402[x402 / payment adapter]
    Provider[Paid API / service]
  end

  Human --> Console
  Console --> IdP
  Console --> API
  Agent --> SDK
  SDK --> API

  Gov --> PG
  Gov --> Redis
  Redis --> Workers[Background workers]
  Workers --> PG
  Workers --> Registry

  Gov --> Manager
  Gov --> Vault
  Gov --> Evidence
  Manager --> Registry
  Vault --> Manager

  Gov --> X402
  X402 --> Provider
```

### Decision path

```mermaid
flowchart LR
  Intent[Payment intent] --> Preflight[Preflight]
  Preflight --> Decision{ALLOW / REVIEW / BLOCK}
  Decision -->|BLOCK| Stop[Stop · record evidence]
  Decision -->|REVIEW| Approval[Human approval]
  Approval -->|REJECTED / EXPIRED| Stop
  Approval -->|APPROVED| Settle[Settle]
  Decision -->|ALLOW| Settle
  Settle --> Receipt[Receipt · audit · optional on-chain evidence]
```

### Where data lives

| Store | Holds | Does not hold |
| --- | --- | --- |
| **PostgreSQL** | Workspaces, members, agents, full policies, providers, decisions, approvals, transactions, receipts, audit | Raw signing keys |
| **Redis** | Job queues, short locks, velocity / idempotency windows | Authoritative money history |
| **Chain** | Registry commitments, bound payment auth, vault limits, settlement, evidence hashes | PII, prompts, full API payloads |

Base Sepolia (chain ID `84532`) deployment metadata lives in [`aegora-contracts` deployments](https://github.com/bcd-Aegora/aegora-contracts/blob/main/deployments/baseSepolia-84532.json).

## How a payment flows

1. **Configure.** An operator registers an agent and a service (`payTo`), then publishes spending rules. People sign in with OIDC. The console uses a same-origin proxy; the backend enforces workspace membership and RBAC.
2. **Preflight.** An integration submits agent, provider/service, amount (base units), asset, network, and an idempotency key. Preflight evaluates policy, trust, and risk, then persists the decision and reason codes.
3. **Approve (when needed).** `REVIEW` waits for an approver. Wallet-linked EIP-712 signatures are verified before approval is recorded. Rejection needs no signature. `REVIEW` never settles by itself.
4. **Settle.** Lifecycle changes can sync to the on-chain registry. In `rpc-v2` mode, `AegoraPaymentManager` authorizes the exact payment and `AegoraSpendVault` settles. Local defaults can simulate settlement (`inprocess` / stub).
5. **Record and recover.** Outcomes and receipts are stored. Uncertain chain results keep budget held until reconciliation. Optional evidence anchoring writes compact hashes on-chain.

## Workspace roles

| Role | Typical authority |
| --- | --- |
| **OWNER** | Full workspace control: agents lifecycle, members, policies, approvals |
| **ADMIN** | Policies, approvals, providers, payments — finance/admin inside the workspace |
| **DEVELOPER** | Integrate agents, run preflight, execute allowed payments |
| **REVIEWER** | Investigate decisions, risk, and evidence (read-focused) |

UI permission checks are UX only. The backend is authoritative.

## Getting started

1. **Backend** — [Run locally](https://github.com/bcd-Aegora/aegora-backend#run-locally) (PostgreSQL + Redis via Docker, demo workspace bootstrap).
2. **Frontend** — [Live API (local)](https://github.com/bcd-Aegora/aegora-frontend#live-api-local). `npm run dev:stack` starts API + console together.
3. **Contracts** — [Anvil guide](https://github.com/bcd-Aegora/aegora-contracts#local-deploy-and-verify-anvil-only).
4. **Docs** — [Interfaces](https://github.com/bcd-Aegora/aegora-docs/blob/main/architecture/INTERFACES.md) and [ADRs](https://github.com/bcd-Aegora/aegora-docs/tree/main/adr).

## Tech stack

- **Frontend:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4
- **Backend:** NestJS 12, Prisma 7, PostgreSQL, Redis, BullMQ, ethers 6, viem
- **Contracts:** Solidity, Foundry, OpenZeppelin, Slither
- **Docs:** Markdown PRD, architecture, and ADRs

## License

Each repository has its own `LICENSE` file.
