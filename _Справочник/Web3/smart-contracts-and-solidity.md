> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Смарт-контракты]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Smart Contracts & Solidity — Web3

> [!important]
> A smart contract is **backend code you deploy to a network of strangers, that then runs exactly as written and can never be secretly changed or taken down.** That superpower (unstoppable, trustless) is also the curse: bugs are permanent and public, and the money is right there. This note is the "on-chain backend" — the [[_Справочник/frontend/interview-react|React app]] and [[web3-frontend-integration|wallet]] are just clients calling it.

> **Related:** [[ethereum-and-evm]] | [[_Справочник/backend/security|security]] | [[_Справочник/backend/architecture|architecture]] | [[account-abstraction]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#What a smart contract is]] | 🔴 High |
| 2 | [[#Solidity in one screen]] | 🔴 High |
| 3 | [[#Storage vs memory vs calldata]] | 🟡 Medium |
| 4 | [[#Events — the chain's logging]] | 🔴 High |
| 5 | [[#Token standards (ERC-20 / 721 / 1155)]] | 🔴 High |
| 6 | [[#Security — where the money leaks]] | 🔴 High |
| 7 | [[#Upgradeability and the deploy loop]] | 🟡 Medium |

---

## What a smart contract is
🔴 High

Code + data living at an address on-chain. Once deployed:
- It runs **deterministically** on the [[ethereum-and-evm|EVM]] whenever someone calls a function.
- Its code is **immutable** by default — you can't patch it (you redeploy a new one).
- It has **no owner unless the code says so**; it just reacts to calls.
- **Anyone** can read it and call its public functions.

> [!tip]
> "Smart" is marketing — it's neither smart nor a legal contract. It's a stored procedure that anyone can trigger and no one can stop. Treat it like shipping code straight to prod with no hotfix button and real money attached.

---

## Solidity in one screen
🔴 High

Solidity is the dominant contract language — statically typed, curly-brace, compiles to EVM bytecode. A minimal contract:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract Counter {
    uint256 public count;            // stored in state; auto-getter created
    address public owner;

    event Incremented(address by, uint256 newCount);   // log

    constructor() { owner = msg.sender; }              // runs once, at deploy

    modifier onlyOwner() {                             // reusable guard
        require(msg.sender == owner, "not owner");
        _;
    }

    function increment() external {                    // changes state → costs gas
        count += 1;
        emit Incremented(msg.sender, count);
    }

    function reset() external onlyOwner { count = 0; } // access-controlled write
}
```

Things worth knowing: **`msg.sender`** (who called), **`msg.value`** (ETH sent), **`require(cond, "msg")`** (revert if false), **`view`/`pure`** (read-only, free to call), **`payable`** (may receive ETH). Since **Solidity 0.8**, arithmetic is **checked** — over/underflow reverts automatically (a whole 2017-era bug class, gone).

---

## Storage vs memory vs calldata
🟡 Medium

Where data lives dictates cost and lifetime — the #1 gas lever:
- **storage** — persistent contract state, written to the chain. **Very expensive** (`SSTORE`). Minimize writes.
- **memory** — temporary, wiped after the call. Cheap; for scratch work inside a function.
- **calldata** — read-only incoming arguments; cheapest, no copy.

> [!tip]
> Interview one-liner: **"gas optimization is mostly about touching storage as little as possible."** Cache a storage var into a local (`memory`) variable inside loops instead of re-reading/writing state each iteration.

---

## Events — the chain's logging
🔴 High

Contracts can't push data to your frontend, and reading storage for history is slow/costly. **Events** solve both: `emit` writes a cheap **log** entry that lives in the transaction receipt. Frontends and indexers **subscribe** to them.

```solidity
event Transfer(address indexed from, address indexed to, uint256 value);
```

`indexed` fields become **filterable topics** — you can query "all `Transfer`s to my address" via `eth_getLogs`. Events are how a dApp UI updates after a transaction, and how indexers (**The Graph**) build queryable databases from chain activity.

> [!example]
> Events are the chain's equivalent of structured application logs + a webhook: emit on state change, and off-chain listeners react. Your React app listening for `Transfer` is just [[_Справочник/backend/architecture|event-driven architecture]] with the chain as the broker.

---

## Token standards (ERC-20 / 721 / 1155)
🔴 High

A "token" is just a contract following an agreed **interface** so wallets/exchanges can treat them uniformly.

| Standard | For | Mental model | Key functions |
|---|---|---|---|
| **ERC-20** | Fungible tokens (USDC, UNI) | A shared spreadsheet of balances | `balanceOf`, `transfer`, `approve` / `transferFrom` |
| **ERC-721** | NFTs (unique items) | A registry of one-of-a-kind deeds | `ownerOf(tokenId)`, `safeTransferFrom` |
| **ERC-1155** | Multi-token (games, mixed) | One contract, many item types + quantities | `balanceOf(owner, id)`, `safeBatchTransferFrom` |

The **approve / transferFrom** pattern (ERC-20) trips people up: to let a contract (e.g. a DEX) move your tokens, you first `approve` it a spending allowance, then it calls `transferFrom`. Two transactions, and the source of the classic "infinite approval" security risk.

> [!tip]
> **Never hand-write these** — inherit from [OpenZeppelin](https://www.openzeppelin.com/contracts). Audited, standard, and the single biggest "don't reinvent the wheel" rule in the space.

---

## Security — where the money leaks
🔴 High

Smart contract bugs are irreversible and directly monetizable, so security is a first-class concern. The two heavy hitters (per the OWASP Smart Contract Top 10):

1. **Access control** — the #1 loss category ($900M+/yr). A missing `onlyOwner` / broken role check lets anyone call an admin function. Fix: proper RBAC, OpenZeppelin `Ownable`/`AccessControl`, and **negative tests** (a non-owner call must revert).
2. **Reentrancy** — a contract you call *calls you back* mid-execution, before your state updated, letting it re-enter and drain funds (the 2016 DAO hack). Fix: **Checks-Effects-Interactions** (update your state *before* the external call) + `ReentrancyGuard`.

Other classics: **oracle/price manipulation** (flash-loan attacks), **front-running/MEV** (someone sees your pending tx and jumps ahead), unchecked external calls.

> [!important]
> Checks-Effects-Interactions in one line: **validate → update your own state → *then* talk to other contracts.** Doing the external call last removes the window a reentrant attacker needs. This + OpenZeppelin + an audit covers most of the risk surface. Ties into [[_Справочник/backend/security|security]] fundamentals.

---

## Upgradeability and the deploy loop
🟡 Medium

Code is immutable — so how do teams "upgrade"? The **proxy pattern**: users interact with a thin **proxy** contract that `delegatecall`s to a separate **logic** contract; to upgrade, point the proxy at new logic (state stays in the proxy). Powerful but risky (storage-layout clashes, admin key = a central point of trust). Dev loop today: write in Solidity → test/deploy with **Foundry** (`forge`) or **Hardhat** → deploy to a **testnet** (Sepolia) → verify on **Etherscan** → mainnet/L2.

> [!tip]
> Upgradeable proxies quietly reintroduce a trusted admin — worth calling out, since it partly defeats "immutable & trustless." Many serious protocols deliberately deploy **non-upgradeable** contracts or gate upgrades behind a timelock + multisig.

---

## Sources & further reading
- [Smart contracts intro — ethereum.org](https://ethereum.org/en/developers/docs/smart-contracts/)
- [Solidity official docs](https://docs.soliditylang.org/)
- [OpenZeppelin Contracts (audited standards)](https://docs.openzeppelin.com/contracts)
- [OWASP Smart Contract Top 10](https://owasp.org/www-project-smart-contract-top-10/)
- [Token standards (ERC-20/721/1155) — ethereum.org](https://ethereum.org/en/developers/docs/standards/tokens/)
- [Foundry Book (forge/cast)](https://book.getfoundry.sh/)
