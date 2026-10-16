# Layer 2 и Account Abstraction

> **Одной фразой:** Layer 2 делает Ethereum дешёвым — rollup выполняет транзакции у себя и публикует данные на L1, а account abstraction делает его удобным — кошелёк становится программируемым контрактом с восстановлением, пакетными действиями и газом без ETH.

Для чего нужно: это мир Optimism и OP Stack. На собесе в такие команды спрашивают, как работает rollup, почему вывод занимает неделю и как сделать dApp без газа для пользователя.

## Читай по порядку

1. [[01 Зачем Layer 2 и что делает rollup|Зачем Layer 2 и что делает rollup]]
2. [[02 Optimistic и ZK rollups|Optimistic и ZK rollups]]
3. [[03 Optimism OP Stack и Superchain|Optimism, OP Stack и Superchain]]
4. [[04 Fault proofs и стадии L2|Fault proofs и стадии децентрализации]]
5. [[05 Мосты и вывод из L2|Мосты и вывод из L2 — почему 7 дней]]
6. [[06 Blobs и Dencun|Blobs и Dencun — почему L2 подешевели]]
7. [[07 Account abstraction и ERC-4337|Account abstraction и ERC-4337]]
8. [[08 Paymaster и газ без ETH|Paymaster — газ без ETH]]
9. [[09 EIP-7702 и сравнение с ERC-4337|EIP-7702 и сравнение с ERC-4337]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "11 Web3/Layer 2 и Account Abstraction"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "11 Web3/Layer 2 и Account Abstraction"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **2, 3, 5 и 9** — по ним спрашивают почти всегда.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[Layer 2 и AA — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `web3/l2`.

---
**Подробно в справочнике:**
- [[layer2-and-rollups|Layer 2 & Rollups — все детали]]
- [[account-abstraction|Account Abstraction — все детали]]
- [[interview-web3|Web3 — вопросы с собеседований]]

**Связанные темы:**
- [[00 Блокчейн и Ethereum|Блокчейн и Ethereum]]
- [[00 Интеграция dApp|Интеграция dApp]]

**Назад:** [[00 Web3|Web3]]
