---
status: 🔴 не начал
---
# Upgradeable proxy и цикл деплоя

> [!core] Одной фразой
> Код контракта изменить нельзя, поэтому «обновление» делают через proxy: пользователи вызывают постоянный proxy, а он через `delegatecall` выполняет код сменяемого контракта логики. Состояние живёт в proxy.

## Как работает

1. Пользователи всегда обращаются к адресу **proxy**. В нём хранится всё состояние и адрес текущего **контракта логики** (implementation).
2. Proxy пересылает каждый вызов в implementation через **`delegatecall`**: код берётся из implementation, а читает и пишет он storage **proxy**.
3. Чтобы обновиться, деплоят новую implementation и переключают на неё адрес в proxy. Адрес для пользователей и данные остаются прежними.

Распространённые варианты от OpenZeppelin: **Transparent proxy** и **UUPS** (логика обновления лежит в самой implementation).

**Цикл разработки:** Solidity → тесты и деплой через **Foundry** (`forge`) или **Hardhat** → тестовая сеть (Sepolia) → верификация исходников на Etherscan → mainnet или L2.

## Пример: как ломается storage при обновлении

```solidity
// V1
contract VaultV1 {
    address public owner;      // slot 0
    uint256 public total;      // slot 1
}

// ❌ V2: a new variable inserted at the top
contract VaultV2Bad {
    uint256 public fee;        // slot 0  ← now reads the old owner bits
    address public owner;      // slot 1  ← now reads the old total
    uint256 public total;      // slot 2  ← empty
}

// ✅ V2: only append new variables at the end
contract VaultV2 {
    address public owner;      // slot 0
    uint256 public total;      // slot 1
    uint256 public fee;        // slot 2
}
```

**Почему так:**
1. Переменные состояния лежат в storage по номерам слотов в порядке объявления.
2. Данные физически в proxy и не двигаются при обновлении. Новый код просто читает те же слоты.
3. Если вставить переменную в начало, все слоты сдвинутся, и `owner` превратится в мусор — это **storage collision**. Новые переменные только дописывают в конец; плагин OpenZeppelin Upgrades проверяет это автоматически.

> [!interview] На собесе спросят
> - **«Контракты неизменяемы — как их обновлять?»** Через proxy и `delegatecall`: состояние в proxy, логика в сменяемом контракте.
> - **«Какие риски у proxy?»** Коллизии storage между версиями и админский ключ обновления — снова доверенная сторона. Поэтому обновления закрывают multisig'ом и timelock'ом (задержкой, за которую пользователи успеют выйти).
> - **«Всегда ли нужна возможность обновления?»** Нет. Серьёзные протоколы часто деплоят неизменяемые контракты намеренно, чтобы пользователям не нужно было доверять админу.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как работает upgradeable proxy?
> - Что делает `delegatecall` и где хранится состояние?
> - Что такое storage collision и как её избежать?
> - Почему возможность обновления — это риск доверия?
>
> Ответы — в [[Смарт-контракты — карточки|карточках]] (колода `web3/contracts`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Контроль доступа и уязвимости контрактов\|Уязвимости]] | [[00 Смарт-контракты\|Смарт-контракты]] | — |

**Подробно в справочнике:**
- [[smart-contracts-and-solidity#Upgradeability and the deploy loop|Upgradeability and the deploy loop]]
- [[interview-web3#10. Contracts are immutable — how do you upgrade one? 🔴|Вопрос 10: обновление контрактов]]
