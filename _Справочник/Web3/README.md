> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Web3]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Web3 — Index

> [!important]
> Web3 = building apps on a **shared, public database that no single party owns** (a blockchain). For a full-stack dev the mental model is friendlier than it sounds: the chain is just a *very slow, very expensive, globally-replicated backend* with unusual rules — you still write a frontend (React + a wallet) and a "backend" (a smart contract), you just deploy the backend to a network of strangers. This section takes you from "what is a block" → Ethereum/EVM → smart contracts → L2 scaling (Optimism/OP Stack) → wiring it into a React app.

> **Related:** [[distributed-systems]] | [[_Справочник/backend/architecture|architecture]] | [[_Справочник/backend/security|security]] | [[data-representation]] | [[_Справочник/frontend/interview-react|React]]

---

## Files in This Section

| File | Topics | Why it matters |
|------|--------|----------------|
| [[blockchain-fundamentals]] | Blocks, hashing, consensus (PoW→PoS), decentralization, immutability | The shared-ledger primitive under everything |
| [[ethereum-and-evm]] | Accounts (EOA vs contract), gas, transactions, the EVM, RPC nodes | Ethereum is the default Web3 backend |
| [[smart-contracts-and-solidity]] | Solidity, storage/memory, ERC-20/721/1155, events, security | Your on-chain "backend code" |
| [[layer2-and-rollups]] | Scaling, optimistic vs zk rollups, **Optimism / OP Stack**, bridges | Where real apps actually run (cheap + fast) |
| [[web3-frontend-integration]] | Wallets (EIP-1193), **viem**, **wagmi**, read vs write, signing | The full-stack React ↔ chain glue |
| [[backend-integration-nodejs]] | viem in Node, event indexing, reorgs, relayers, key mgmt, SIWE | The Node/Nest backend around a dApp |
| [[account-abstraction]] | ERC-4337 (bundlers, paymasters), EIP-7702 smart accounts | The UX layer making wallets usable |
| [[interview-web3]] | 17 Q&A with answer templates across the whole section | Interview prep, quotable answers |

---

## Priority Breakdown

### 🔴 Know These Cold
- What a blockchain is + why it's immutable (hash-linked blocks)
- Proof of Work vs Proof of Stake (Ethereum is PoS since the Merge)
- EOA vs contract account, gas, what a transaction contains
- The EVM as a global state machine; reading vs writing state
- ERC-20 (fungible) and ERC-721 (NFT) token standards
- Optimistic rollups + why L2 exists; Optimism/OP Stack basics
- Wallet connection flow: EIP-1193 provider → viem/wagmi → sign & send

### 🟡 Good to Have
- Reentrancy + access control (the two biggest exploit classes)
- Checks-Effects-Interactions, OpenZeppelin, ReentrancyGuard
- Dencun blobs (EIP-4844) and why they cut L2 fees 10–100×
- Fault proofs / the 7-day challenge window; Stage 1 vs Stage 2 decentralization
- Account abstraction: ERC-4337 vs EIP-7702

### 🟢 Easy — Nice to Know
- zk-rollups vs optimistic trade-offs
- The Superchain vision; sequencers and decentralization
- Merkle trees / Merkle-Patricia trie under the state root

---

> [!tip]
> **How to target Op Labs / any Web3 role:** blockchain experience is usually "not required but highly valued." That means a strong Node/React dev who can *talk fluently* about EVM, gas, an ERC-20, an optimistic rollup, and wiring a wallet with wagmi already clears the bar. Read [[layer2-and-rollups]] and [[web3-frontend-integration]] hardest — that's where a full-stack dev adds value on day one.
