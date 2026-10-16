---
tags: [карта-бэкенда]
---
# API

> **Одной фразой:** API — договор между клиентом и сервером: какие адреса, методы, форматы и коды ответов. Хорошее API предсказуемо, безопасно для повторов и меняется, не ломая клиентов.

Для чего используют: связь фронтенда и мобильных приложений с бэкендом, публичные API для партнёров, вызовы между микросервисами.

## Читай по порядку

1. [[01 Принципы REST|Принципы REST]]
2. [[02 HTTP-методы и идемпотентность|HTTP-методы и идемпотентность]]
3. [[03 Коды статусов HTTP|Коды статусов HTTP]]
4. [[04 Пагинация и фильтрация в API|Пагинация и фильтрация]]
5. [[05 Версионирование API|Версионирование API]]
6. [[06 Аутентификация в API|Аутентификация в API]]
7. [[07 CORS и preflight-запрос|CORS и preflight-запрос]]
8. [[08 REST vs GraphQL vs gRPC|REST vs GraphQL vs gRPC]]
9. [[09 gRPC и Protocol Buffers|gRPC и Protocol Buffers]]
10. [[10 Контракты фронтенда и бэкенда|Контракты фронтенда и бэкенда]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "07 Архитектура/API"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "07 Архитектура/API"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **2, 3, 5 и 8** — идемпотентность, коды статусов, версионирование и выбор между REST, GraphQL и gRPC спрашивают почти всегда.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[API — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `arch/api`.

## Материалы
Проверенные ссылки из [awesome-backend](https://github.com/zhashkevych/awesome-backend):
- [Best Practices for Designing a Pragmatic RESTful API](https://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api)
- [Google API Design Guide](https://cloud.google.com/apis/design)
- [RESTful API](https://restfulapi.net/)
- [gRPC Crash Course - Modes, Examples, Pros & Cons and more](https://youtu.be/Yw4rkaTc0f8)

## Связи на карте
**Опирается на:** [[00 Сети|Сети]]

---
**Подробно в справочнике:**
- [[rest-api|REST API & Web Protocols — все детали]]
- [[architecture#gRPC|gRPC]]
- [[architecture#API Versioning & Evolution|API Versioning & Evolution]]

**Связанные темы:**
- [[00 Надёжность и консистентность|Надёжность и консистентность]]
- [[01 SOLID — SRP и OCP|Принципы и паттерны кода]]
- [[09 Rate limiting|Rate limiting]]
- [[07 HTTP-3 и QUIC|HTTP/3 и QUIC]]

**Назад:** [[00 Архитектура|Архитектура]]
