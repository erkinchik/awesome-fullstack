> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Layer 2 и Account Abstraction]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Account Abstraction — Web3

> [!important]
> Normal wallets ([[ethereum-and-evm#Two account types (EOA vs contract)|EOAs]]) are brutal UX: one secret key = total control, no recovery, you must hold ETH for gas, and every action is a separate popup. **Account abstraction (AA)** makes an account **programmable** — a smart contract *is* your wallet — so you can add recovery, gasless transactions, batching, spending limits, and passkey/biometric login. It's the "make crypto usable" layer, and it comes in two flavors: **ERC-4337** and **EIP-7702**.

> **Related:** [[ethereum-and-evm]] | [[smart-contracts-and-solidity]] | [[web3-frontend-integration]] | [[_Справочник/backend/security|security]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#The problem AA solves]] | 🔴 High |
| 2 | [[#ERC-4337 — AA without changing Ethereum]] | 🔴 High |
| 3 | [[#Paymasters — gasless and pay-in-token]] | 🟡 Medium |
| 4 | [[#EIP-7702 — upgrade your existing EOA]] | 🟡 Medium |
| 5 | [[#4337 vs 7702 — which when]] | 🟡 Medium |

---

## The problem AA solves
🔴 High

An EOA's rules are hard-coded by the protocol: *one ECDSA key authorizes everything, and you must pre-hold ETH to pay gas.* That blocks the features mainstream users expect:
- **Social/seed recovery** if you lose your key
- **Gasless** onboarding (app sponsors fees) or **paying gas in USDC**
- **Batching** many actions into one confirmation
- **Session keys / limits** ("this game can spend up to 10 USDC for 24h")
- **Passkeys / biometrics** instead of a seed phrase

AA's core move: **replace "an account is a keypair" with "an account is code you control"** — then all of the above is just contract logic.

> [!tip]
> One-liner: **account abstraction turns your wallet from a fixed keypair into a programmable smart contract** — so wallets can finally behave like modern apps (recovery, sponsorship, one-click flows).

---

## ERC-4337 — AA without changing Ethereum
🔴 High

The clever constraint: deliver smart-contract wallets **without a hard fork**, by building a parallel system *on top* of the chain. Live on mainnet since **March 2023**. The pieces:

- **UserOperation** — a "pseudo-transaction" object describing what the user wants (not a normal tx).
- **Bundlers** — actors who collect UserOperations from a separate mempool, bundle them, and submit them as real transactions.
- **EntryPoint** — a single audited singleton contract that validates and executes each UserOperation against the user's **smart account**.
- **Smart account** — the user's wallet-as-contract, holding the custom rules (which signatures count, limits, etc.).

> [!example]
> Think of it as a **meta-transaction relay layer**: users sign *intents*, bundlers act as the "mempool + relayer," and the EntryPoint is the trusted referee that runs them. All app-layer — the base protocol never had to change.

---

## Paymasters — gasless and pay-in-token
🟡 Medium

A **paymaster** is a contract that agrees to **pay gas on the user's behalf** inside ERC-4337. Two headline UX wins:
- **Sponsored transactions** — your dApp eats the gas so a brand-new user with zero ETH can transact (huge for onboarding).
- **Pay gas in ERC-20** — user pays fees in USDC; the paymaster covers the ETH and takes the token.

> [!tip]
> Paymasters are why "gasless" dApps exist. For a product engineer this is the most tangible AA feature — it removes the "buy ETH before you can do anything" wall that kills mainstream conversion.

---

## EIP-7702 — upgrade your existing EOA
🟡 Medium

Shipped in the **Pectra** upgrade (**May 2025**), EIP-7702 takes the opposite route from 4337: a **protocol-level** change (it needed a hard fork) that lets an **existing EOA temporarily delegate to smart-contract code**. Your normal `0x…` address keeps working, but for a transaction it can *act like* a smart account — enabling batching, sponsorship, and passkeys **without migrating to a new address**.

> [!important]
> The key difference: **ERC-4337 = a brand-new smart-contract account (new address, app-layer); EIP-7702 = your current EOA borrowing contract superpowers (same address, protocol-layer).** They share bundler/paymaster infrastructure and are **complementary, not competitors.**

---

## 4337 vs 7702 — which when
🟡 Medium

| | **ERC-4337** | **EIP-7702** |
|---|---|---|
| Layer | Application (no fork) | Protocol (Pectra hard fork) |
| Account | New smart-contract wallet, new address | Existing EOA, same address |
| Best for | Purpose-built smart wallets from day one | Upgrading the millions of existing EOAs |
| Live since | March 2023 | May 2025 |
| Infra | UserOps, bundlers, EntryPoint, paymasters | Type-4 tx delegating to contract code; reuses 4337 infra |

> [!tip]
> Interview-ready summary: *"AA makes accounts programmable. ERC-4337 does it app-side with new smart accounts, bundlers and paymasters; EIP-7702 (Pectra) does it protocol-side by letting existing EOAs delegate to contract code. Together they enable gasless, recoverable, one-click wallets."*

---

## Sources & further reading
- [Account abstraction — ethereum.org](https://ethereum.org/en/roadmap/account-abstraction/)
- [ERC-4337 spec](https://eips.ethereum.org/EIPS/eip-4337)
- [ERC-4337 documentation (bundlers, paymasters)](https://docs.erc4337.io/)
- [EIP-7702 spec](https://eips.ethereum.org/EIPS/eip-7702)
- [Pectra upgrade — ethereum.org](https://ethereum.org/en/roadmap/pectra/)
