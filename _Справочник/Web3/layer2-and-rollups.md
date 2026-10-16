> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Layer 2 и Account Abstraction]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Layer 2 & Rollups (Optimism / OP Stack) — Web3

> [!important]
> Ethereum L1 is secure and decentralized but **slow and expensive** — it can't scale to millions of users without breaking one of those properties (the [[blockchain-fundamentals#What decentralization actually buys you|trilemma]]). **Rollups** are the accepted fix: do the computation *off* L1, cheaply, then post a compressed proof/record *to* L1 so you inherit its security. **Optimism** is the leading optimistic rollup and **OP Stack** is its open-source blueprint — this is the exact world Op Labs builds.

> **Related:** [[ethereum-and-evm]] | [[blockchain-fundamentals]] | [[distributed-systems]] | [[_Справочник/backend/architecture|architecture]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#Why Layer 2 exists]] | 🔴 High |
| 2 | [[#What a rollup actually does]] | 🔴 High |
| 3 | [[#Optimistic vs ZK rollups]] | 🔴 High |
| 4 | [[#Optimism and the OP Stack]] | 🔴 High |
| 5 | [[#Fault proofs and decentralization stages]] | 🟡 Medium |
| 6 | [[#Bridges and the withdrawal delay]] | 🟡 Medium |
| 7 | [[#Blobs — why L2 got cheap (Dencun)]] | 🟡 Medium |

---

## Why Layer 2 exists
🔴 High

L1 Ethereum processes ~15 transactions/sec, and when it's busy, [[ethereum-and-evm#Gas — metering computation|gas]] spikes to dollars per action. You can't onboard mainstream users at those numbers. Rather than make L1 bigger (which hurts decentralization — fewer people could run a node), the strategy is **"keep L1 as the secure settlement court, move the day-to-day activity to L2."**

> [!tip]
> The mental model: **L1 is the supreme court (slow, expensive, final, trusted); L2 is the local court that handles volume and only escalates to L1 when challenged.** Users live on L2; L1 is the backstop.

---

## What a rollup actually does
🔴 High

A rollup runs its own EVM chain and, for each batch of transactions:
1. Executes them off-chain (fast, cheap) and updates its own state.
2. **"Rolls up"** the batch — compresses the transaction data — and **posts it to L1**.
3. Posts the resulting **state root** (the new balances/state summary) to an L1 contract.

The critical property: **transaction data is published to L1**, so anyone can independently re-derive and verify L2 state. L2 doesn't ask you to *trust* it — it gives you the data to *check* it. That data-availability-on-L1 is what separates a real rollup from a mere side-chain (which has its own separate security).

---

## Optimistic vs ZK rollups
🔴 High

Both post data to L1; they differ in **how they convince L1 the state is correct.**

| | **Optimistic** (Optimism, Base, Arbitrum) | **ZK** (zkSync, Starknet, Scroll) |
|---|---|---|
| Assumption | Batches are valid **unless proven fraudulent** | Every batch ships a **cryptographic validity proof** |
| Proof | **Fault/fraud proof** — challenged only if someone disputes | **Zero-knowledge proof** — verified on L1 every time |
| Withdraw to L1 | Slow (**~7-day** challenge window) | Fast (once proof verified) |
| Trade-off | Simple, fully EVM-equivalent, cheap | Faster finality, but proving is complex/compute-heavy |

> [!example]
> Optimistic = **"innocent until proven guilty"**: publish results, and anyone has a week to submit a fault proof if they're wrong. ZK = **"prove it upfront"**: attach a math proof so L1 needs zero trust and zero waiting. Optimism bets that fraud is rare, so paying the cost of proving *every* batch is wasteful — challenge only when needed.

---

## Optimism and the OP Stack
🔴 High

**Optimism** is an optimistic rollup; **OP Mainnet** is its flagship chain. **OP Stack** is the open-source, modular codebase for launching an OP-based L2 — the thing that turns "a rollup" into "a rollup anyone can deploy." Key pieces/ideas:

- **Sequencer** — the node that orders L2 transactions and gives users near-instant confirmations (today run by the Optimism team — a known centralization point being decentralized over time).
- **EVM-equivalence** — OP Stack aims to match L1 EVM exactly, so Solidity contracts and tooling (viem, Foundry, MetaMask) "just work" with almost no changes.
- **The Superchain** — a network of OP Stack chains (OP Mainnet, Mode, Zora, …) sharing standards, bridging, and security, so many L2s feel like one ecosystem. **Base** by Coinbase was the largest member until **February 2026**, when it announced moving off the OP Stack to its own unified `base/base` stack (own proofs, Optimism removed from its Security Council) and leaving the Superchain.

> [!important]
> For an Op Labs–style role, be able to say: **"OP Stack is the open blueprint for optimistic rollups; the Superchain is many OP chains sharing a security + interop standard; Base was the biggest OP Stack chain until it announced its own stack in February 2026."** That framing shows you understand the product, not just the buzzwords.

---

## Fault proofs and decentralization stages
🟡 Medium

Early Optimism relied on a trusted party to post state — you had to trust it wasn't lying. **Permissionless fault proofs** (live on OP Mainnet since **June 2024**) fixed this: **anyone** can now challenge an invalid state root, and honest withdrawals can proceed without a trusted third party. The proof program is **Cannon**; a **Security Council** can still revert to a safe state in an emergency (a deliberate training-wheel).

L2Beat grades decentralization in **stages**:
- **Stage 0** — training wheels, operator can override.
- **Stage 1** — fault proofs live + a security council backstop (Optimism is here).
- **Stage 2** — fully trustless, minimal human override (the endgame; also where "multi-proof" — adding ZK proofs alongside Cannon — is headed).

---

## Bridges and the withdrawal delay
🟡 Medium

To move assets L1↔L2 you use a **bridge**: lock/deposit on L1 → mint/credit on L2 (fast), and the reverse to withdraw. For optimistic rollups the **withdrawal back to L1 takes ~7 days** — the challenge window must pass before L1 trusts the exit. Users who want out faster use **liquidity/"fast" bridges** (a third party fronts you the funds on L1 and waits out the window for a fee).

> [!tip]
> "Why does withdrawing from Optimism take a week?" → because an optimistic rollup must leave time for a **fault proof** to challenge the exit. Deposits (L1→L2) are fast; only exits (L2→L1) wait. Bridges are also the single biggest hack target in crypto — treat bridge security as [[_Справочник/backend/security|critical]].

---

## Blobs — why L2 got cheap (Dencun)
🟡 Medium

An L2's main cost is *posting data to L1*. The **Dencun** upgrade (**March 2024**, EIP-4844 "proto-danksharding") added **blobs** — a cheap, temporary data lane on L1 built specifically for rollups. Blobs are pruned after ~18 days (rollups only need them briefly for verification), so they're far cheaper than permanent calldata. Result: **L2 fees dropped ~10–100×**, turning many transactions from cents into fractions of a cent.

> [!tip]
> This is the highest-leverage recent fact: **"Dencun/blobs made L2s dramatically cheaper by giving rollups a dedicated, ephemeral data space on L1."** It's why L2 UX suddenly felt viable in 2024.

---

## Sources & further reading
- [Layer 2 / rollups — ethereum.org](https://ethereum.org/en/layer-2/)
- [OP Stack docs — Optimism](https://docs.optimism.io/)
- [Permissionless Fault Proofs & Stage 1 — Optimism blog](https://www.optimism.io/blog/permissionless-fault-proofs-and-stage-1-arrive-to-the-op-stack)
- [Fault proofs explainer — Optimism docs](https://docs.optimism.io/stack/fault-proofs/explainer)
- [EIP-4844 (blobs / proto-danksharding)](https://www.eip4844.com/)
- [L2Beat — rollup risk & decentralization stages](https://l2beat.com/)
