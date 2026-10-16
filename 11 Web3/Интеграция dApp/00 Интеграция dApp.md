# Интеграция dApp

> **Одной фразой:** интеграция dApp — это три глагола на фронте (подключить кошелёк, читать бесплатно, писать через подписанную транзакцию) и обычный Node-бэкенд вокруг блокчейна: индексация событий, авторизация по подписи и отправка транзакций.

Для чего нужно: это та часть Web3, где фуллстек-разработчик полезен с первого дня. React Query, очереди, идемпотентность и Postgres переносятся сюда почти один в один.

## Читай по порядку

1. [[01 Кошелёк и EIP-1193|Кошелёк и провайдер EIP-1193]]
2. [[02 viem ethers и wagmi|viem, ethers и wagmi — что выбрать]]
3. [[03 Public и wallet client|Public client и wallet client — чтение и запись]]
4. [[04 wagmi в React-приложении|wagmi в React-приложении]]
5. [[05 Вход через кошелёк SIWE|Вход через кошелёк — Sign-In with Ethereum]]
6. [[06 Зачем dApp бэкенд|Зачем децентрализованному приложению бэкенд]]
7. [[07 Индексация событий и reorg|Индексация событий, reorg и идемпотентность]]
8. [[08 Отправка транзакций с бэкенда|Отправка транзакций с бэкенда и ключи]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "11 Web3/Интеграция dApp"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "11 Web3/Интеграция dApp"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **1, 2, 6 и 7** — по ним спрашивают почти всегда.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[Интеграция dApp — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `web3/integration`.

---
**Подробно в справочнике:**
- [[web3-frontend-integration|Web3 Frontend Integration — все детали]]
- [[backend-integration-nodejs|Backend & Node.js Integration — все детали]]
- [[interview-web3|Web3 — вопросы с собеседований]]

**Связанные темы:**
- [[00 Блокчейн и Ethereum|Блокчейн и Ethereum]]
- [[00 Смарт-контракты|Смарт-контракты]]
- [[00 Layer 2 и Account Abstraction|Layer 2 и Account Abstraction]]

**Назад:** [[00 Web3|Web3]]
