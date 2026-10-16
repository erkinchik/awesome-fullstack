---
status: 🔴 не начал
---
# Reentrancy: атака повторного входа

> [!core] Одной фразой
> Контракт делает внешний вызов **до** того, как обновил своё состояние, а вызванный контракт злоумышленника снова входит в ту же функцию и списывает деньги, пока баланс ещё не уменьшен.

## Как работает

Когда контракт отправляет ETH другому контракту, у получателя срабатывает функция `receive` (или `fallback`). В ней может быть любой код — в том числе повторный вызов твоей функции.

Если ты обнуляешь баланс **после** отправки, то при повторном входе баланс ещё старый, и проверка снова проходит. Цикл продолжается, пока контракт не опустеет. Так в 2016 году взломали **The DAO**.

**Защита — Checks-Effects-Interactions (CEI):**
1. **Checks** — проверь условия (`require`).
2. **Effects** — обнови своё состояние.
3. **Interactions** — только теперь вызывай внешние контракты.

Вторая линия защиты — `ReentrancyGuard` от OpenZeppelin: модификатор `nonReentrant` откатывает повторный вход в функцию.

## Пример: уязвимый и исправленный вывод

```solidity
mapping(address => uint256) public balances;

// ❌ vulnerable: external call before the state update
function withdrawBad() external {
    uint256 amount = balances[msg.sender];
    require(amount > 0, "nothing");
    // attacker re-enters here
    (bool ok, ) = msg.sender.call{value: amount}("");
    require(ok, "send failed");
    balances[msg.sender] = 0;                          // too late
}

// ✅ Checks-Effects-Interactions + guard
function withdraw() external nonReentrant {
    uint256 amount = balances[msg.sender];             // checks
    require(amount > 0, "nothing");
    balances[msg.sender] = 0;                          // effects
    (bool ok, ) = msg.sender.call{value: amount}("");  // interactions
    require(ok, "send failed");
}
```

**Почему так:**
1. В `withdrawBad` атакующий контракт в `receive()` снова вызывает `withdrawBad`. Баланс ещё не обнулён, проверка проходит, и ETH уходит повторно.
2. В `withdraw` баланс обнулён до отправки: при повторном входе `amount == 0`, и `require` откатывает вызов.
3. `nonReentrant` — страховка на случай, если порядок где-то нарушат при доработках.

> [!interview] На собесе спросят
> - **«Объясни reentrancy и как защититься.»** Внешний вызов до обновления состояния позволяет вызванному контракту войти повторно и списать средства. Защита — CEI плюс `nonReentrant`.
> - **«Хватит ли только `nonReentrant`?»** Он защищает одну функцию, но не спасает от cross-function reentrancy, когда атакующий входит в **другую** функцию с общим состоянием. Поэтому основа — CEI.
> - **«Какие уязвимости приносят больше всего потерь?»** Ошибки контроля доступа и reentrancy — см. [[06 Контроль доступа и уязвимости контрактов|уязвимости]].

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое reentrancy-атака?
> - Что такое Checks-Effects-Interactions?
> - Почему одного `nonReentrant` может не хватить?
>
> Ответы — в [[Смарт-контракты — карточки|карточках]] (колода `web3/contracts`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Стандарты токенов ERC\|Стандарты токенов]] | [[00 Смарт-контракты\|Смарт-контракты]] | [[06 Контроль доступа и уязвимости контрактов\|Уязвимости]] |

**Подробно в справочнике:**
- [[smart-contracts-and-solidity#Security — where the money leaks|Security — where the money leaks]]
- [[interview-web3#8. Explain a reentrancy attack and how to prevent it 🔴|Вопрос 8: reentrancy]]
