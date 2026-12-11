<p align="center">
  <img src="https://github.com/bcd-Aegora/aegora-frontend/raw/main/public/aeri/aegora-brand-mark.png" alt="Aegora" width="160" />
</p>

# Aegora

Aegora governs payments made by software agents. A workspace sets spending rules and registers services. Before an agent pays a service, Aegora checks the request against the active policy and records whether the payment can proceed, needs human approval, or must stop.

[Live console](https://aegora.cindypua.com/) · [Product requirements](https://github.com/bcd-Aegora/aegora-docs/blob/main/PRD.md) · [System architecture](https://github.com/bcd-Aegora/aegora-docs/blob/main/architecture/ARCHITECTURE.md)

> The Protocol V2 contracts are unaudited and not production-ready.

## Key features

- **Deterministic policy decisions.** Preflight returns `ALLOW`, `REVIEW` or `BLOCK` and stores the decision with its reason codes.
- **Budget reservations.** Eligible requests reserve budget. The reservation is released on a confirmed failure and held while an outcome is uncertain.
- **Human approvals with wallet signatures.** Approvers link a browser wallet and sign EIP-712 payment approvals. The backend verifies the signature before settlement.
- **On-chain governance (Protocol V2).** A registry holds agents, providers, policies and approvers. A payment manager authorizes each payment, and a multi-asset vault settles it.
- **Receipts and recovery.** The backend records transaction outcomes and receipts. Reconciliation resolves uncertain chain outcomes, and it never pays.
- **Operations.** A system status page for owners and admins shows dependency health, the chain head, backend wallet balances and sync jobs.
- **Integrations.** API keys for server-to-server calls, signed webhooks for approval and settlement events, and a TypeScript agent SDK.

## Repositories

| Repository | Responsibility | Stack |
| --- | --- | --- |
| [aegora-frontend](https://github.com/bcd-Aegora/aegora-frontend) | Browser console: sign-in, workspace setup, spending rules, approvals, preflight, system status and transaction history | Next.js 16 App Router, TypeScript, Tailwind CSS 4 |
| [aegora-backend](https://github.com/bcd-Aegora/aegora-backend) | Control-plane API: decisions, budget reservations, approvals, payment orchestration, background workers, webhooks and the agent SDK | NestJS 12, Prisma 7, PostgreSQL, Redis, BullMQ |
| [aegora-contracts](https://github.com/bcd-Aegora/aegora-contracts) | Protocol V2 contracts: registry, payment authorization, vault settlement and evidence anchoring | Solidity, Foundry, OpenZeppelin |
| [aegora-docs](https://github.com/bcd-Aegora/aegora-docs) | Product requirements, architecture, interface ownership and decision records | Markdown |

## How a payment flows

1. **Configure the workspace.** An operator registers an agent and a service with its payout address, then publishes spending rules. People sign in through OpenID Connect (OIDC). The console forwards requests through a same-origin server-side proxy, and the backend checks workspace membership and permissions.
2. **Run preflight.** An integration submits the agent, service, amount, asset, network and idempotency key. Preflight evaluates policy and risk, then records the decision and its reason codes. `ALLOW` permits settlement, `REVIEW` waits for an approver, and `BLOCK` stops the request.
3. **Approve.** For a `REVIEW` decision, an approver signs the EIP-712 payload with a linked wallet. The backend verifies the signer before it records the approval. In `rpc-v2` mode, approval requires that signature. Rejection needs no signature.
4. **Settle.** Agent, provider and policy changes sync to the on-chain registry. In `rpc-v2` mode, `AegoraPaymentManager` authorizes the exact payment, and `AegoraSpendVault` pays from the agent's vault. The default local stack simulates settlement.
5. **Record and recover.** The backend records the transaction outcome and receipt. An uncertain chain result keeps the budget reserved until reconciliation. When `EVIDENCE_ANCHOR_MODE=rpc-v2` is set, receipt hashes can be anchored on chain.

## Components

```mermaid
flowchart LR
  Operator[Workspace operator] --> Console[Next.js console]
  Console --> IdP[OIDC identity provider]
  Console --> API[NestJS API]
  Agent[Agent or SDK] --> API
  API --> DB[(PostgreSQL)]
  API --> Queue[Redis and BullMQ]
  Queue --> Workers[Background workers]
  Workers --> Registry[AegoraRegistry]
  API --> Manager[AegoraPaymentManager]
  API --> Vault[AegoraSpendVault]
  Manager --> Registry
  Vault --> Manager
  API --> Evidence[AegoraEvidenceRegistry]
```

PostgreSQL is the operational record for workspaces, policies, decisions, approvals and payment history. The Protocol V2 contracts enforce the on-chain part of governance: registry state, authorized payment details, approver sets and vault limits. The deployment manifest for Base Sepolia (chain ID `84532`) is in [`aegora-contracts`](https://github.com/bcd-Aegora/aegora-contracts/blob/main/deployments/baseSepolia-84532.json).

## Getting started

1. **Backend.** Follow [run locally](https://github.com/bcd-Aegora/aegora-backend#run-locally) to start PostgreSQL and Redis with Docker, then bootstrap the demo workspace.
2. **Frontend.** Follow [live API (local)](https://github.com/bcd-Aegora/aegora-frontend#live-api-local). `npm run dev:stack` starts the API and the console together.
3. **Contracts.** Follow the [Anvil guide](https://github.com/bcd-Aegora/aegora-contracts#local-deploy-and-verify-anvil-only).
4. **Interfaces and decisions.** Read the [interface ownership guide](https://github.com/bcd-Aegora/aegora-docs/blob/main/architecture/INTERFACES.md) and the [ADR index](https://github.com/bcd-Aegora/aegora-docs/tree/main/adr).

## Tech stack

- **Frontend:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4
- **Backend:** NestJS 12, Prisma 7, PostgreSQL, Redis, BullMQ, ethers 6, viem
- **Contracts:** Solidity, Foundry, OpenZeppelin, Slither
- **Docs:** Markdown for product requirements, architecture and ADRs

## License

Each repository has its own `LICENSE` file.
