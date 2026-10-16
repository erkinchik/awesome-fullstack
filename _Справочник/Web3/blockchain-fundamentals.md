> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Блокчейн и Ethereum]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Blockchain Fundamentals — Web3

> [!important]
> A blockchain is an **append-only ledger that thousands of strangers keep an identical copy of**, where nobody is in charge and everyone still agrees on the same history. Strip the hype and it's two old ideas glued together: a **hash-linked list** (so the past can't be edited) plus a **consensus rule** (so a leaderless crowd agrees what comes next). This note is the primitive under everything in [[_Справочник/Web3/README|Web3]].

> **Related:** [[distributed-systems]] | [[data-representation]] | [[ethereum-and-evm]] | [[_Справочник/backend/security|security]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#Why a blockchain at all]] | 🔴 High |
| 2 | [[#Blocks and hash-linking (immutability)]] | 🔴 High |
| 3 | [[#Consensus — agreeing without a boss]] | 🔴 High |
| 4 | [[#Proof of Work vs Proof of Stake]] | 🔴 High |
| 5 | [[#Keys, addresses, and signatures]] | 🔴 High |
| 6 | [[#What decentralization actually buys you]] | 🟡 Medium |
| 7 | [[#Merkle trees — the integrity shortcut]] | 🟢 Easy |

---

## Why a blockchain at all
🔴 High

Normal apps have a **trusted owner** — a bank's database says what your balance is, and you trust the bank. A blockchain answers a different question: *how do mutually-distrusting people share one database when there is no trusted owner?* That's the whole point. You pay a steep price (slow, expensive, public) to remove the need to trust a middleman.

> [!tip]
> If a single company could just run the database, **you don't need a blockchain** — a Postgres table is faster and cheaper. Blockchains only earn their cost when *removing the trusted party* is the actual feature (money, ownership, rules no one can secretly change).

---

## Blocks and hash-linking (immutability)
🔴 High

A **block** is a batch of transactions. Each block stores the **hash** of the previous block (see [[data-representation|hashing]]) — so blocks form a chain where every block "points back" to its parent by fingerprint.

Why that makes history tamper-evident: change one old transaction → that block's hash changes → the next block's stored "parent hash" no longer matches → the mismatch cascades down the entire chain. To rewrite the past you'd have to redo **every block after it**, faster than the rest of the network extends the honest chain. Practically impossible.

> [!example]
> Like a stack of numbered, wax-sealed envelopes where each seal is pressed from the previous envelope's contents. Swap one envelope and every seal after it is visibly wrong. The chain doesn't *prevent* edits — it makes them **impossible to hide**.

---

## Consensus — agreeing without a boss
🔴 High

Thousands of nodes each receive transactions in slightly different order (the [[distributed-systems|network is unreliable]]). **Consensus** is the rule that makes them all commit to *one* ordered history anyway. It answers: "who gets to append the next block, and how does everyone accept it?"

The two dominant answers:
- **Proof of Work (PoW)** — win the right to append by burning electricity on a puzzle.
- **Proof of Stake (PoS)** — win the right by locking up (staking) money as collateral.

Both make cheating **more expensive than the reward**. That's the trick behind all of it: honesty is simply the profitable strategy.

---

## Proof of Work vs Proof of Stake
🔴 High

| | Proof of Work | Proof of Stake |
|---|---|---|
| Win the block by… | Solving a hash puzzle (mining) | Being randomly picked among stakers |
| Cost to attack | Buy >50% of hashpower | Buy & stake >⅓–½ of all coin, riskiing **slashing** |
| Energy | Enormous | Tiny |
| Used by | Bitcoin | **Ethereum (since the Merge, Sept 2022)**, most modern chains |

**Slashing** is the PoS enforcement: misbehave (e.g., sign two conflicting blocks) and the protocol *destroys* your staked collateral. Skin in the game replaces electricity.

> [!tip]
> One line for interviews: "**PoW buys security with electricity; PoS buys it with capital at risk.**" Ethereum switched PoW→PoS in "the Merge," cutting its energy use ~99.9% without changing any app-level behavior.

---

## Keys, addresses, and signatures
🔴 High

There are no usernames/passwords. Identity is a **keypair** (asymmetric crypto):
- **Private key** — a secret number. Whoever holds it controls the funds. *There is no password reset.*
- **Public key → address** — derived from the private key; your public "account number" (on Ethereum, a `0x…` 20-byte address).
- **Signature** — you sign a transaction with your private key; anyone can verify it came from your address **without seeing the key**. This is how the network authorizes actions.

> [!important]
> "Not your keys, not your coins." Custody = whoever holds the private key. Losing it = losing the funds forever; leaking it = someone else drains you. Wallets exist to guard this one secret. Ties into [[web3-frontend-integration|wallet integration]] and [[_Справочник/backend/security|security]].

---

## What decentralization actually buys you
🟡 Medium

Three properties, in exchange for cost:
- **Censorship-resistance** — no one can block your valid transaction.
- **Immutability** — deployed rules and settled history can't be quietly changed.
- **Permissionless-ness** — anyone can read, transact, or build without asking.

The cost side (the **blockchain trilemma**): you can't max out **decentralization, security, and scalability** all at once. Ethereum L1 picks decentralization + security and sacrifices scalability — which is exactly why [[layer2-and-rollups|Layer 2s]] exist.

---

## Merkle trees — the integrity shortcut
🟢 Easy

A block may hold thousands of transactions. A **Merkle tree** hashes them in pairs, then hashes the hashes, up to a single **Merkle root** stored in the block header. Benefit: you can prove "transaction X is in this block" by showing a tiny path of hashes (a **Merkle proof**) instead of the whole block — `O(log n)` data. Ethereum uses a variant (Merkle-Patricia trie) for its global state root.

> [!tip]
> This is *why* light clients and [[layer2-and-rollups|rollups]] work: you can verify inclusion/state against one small root without downloading everything.

---

## Sources & further reading
- [How Ethereum works / intro to Ethereum — ethereum.org](https://ethereum.org/en/developers/docs/intro-to-ethereum/)
- [Proof of Stake explained — ethereum.org](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/)
- [The Merge — ethereum.org](https://ethereum.org/en/roadmap/merge/)
- [Blockchain 101 (visual demo) — Anders Brownworth](https://andersbrownworth.com/blockchain/)
- [Vitalik Buterin — the blockchain trilemma](https://vitalik.eth.limo/general/2021/04/07/sharding.html)
