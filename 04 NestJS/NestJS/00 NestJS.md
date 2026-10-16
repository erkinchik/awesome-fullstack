---
tags: [карта-бэкенда]
---
# NestJS

> **Одной фразой:** NestJS — фреймворк для Node.js поверх Express или Fastify с модулями, DI-контейнером и фиксированным конвейером обработки запроса. Он задаёт структуру проекта, поэтому большой backend проще держать в порядке.

Для чего используют: REST и GraphQL API, микросервисы на очередях и gRPC, фоновые workers, backend с несколькими командами, где нужна единая структура.

## Читай по порядку

1. [[01 Модули в NestJS|Модули — imports, exports, dynamic modules]]
2. [[02 DI и providers в NestJS|DI и providers — как Nest внедряет зависимости]]
3. [[03 Custom providers в NestJS|Custom providers — useClass, useValue, useFactory]]
4. [[04 Injection scopes в NestJS|Injection scopes — singleton, request, transient]]
5. [[05 Жизненный цикл запроса в NestJS|Жизненный цикл запроса — порядок слоёв]]
6. [[06 Guards в NestJS|Guards — авторизация и роли]]
7. [[07 Pipes и валидация в NestJS|Pipes и валидация DTO]]
8. [[08 Interceptors в NestJS|Interceptors — до и после handler'а]]
9. [[09 Exception filters в NestJS|Exception filters — формат ошибок]]
10. [[10 Конфигурация и env в NestJS|Конфигурация и валидация env]]
11. [[11 Lifecycle hooks в NestJS|Lifecycle hooks и graceful shutdown]]
12. [[12 Микросервисы в NestJS|Микросервисы — RabbitMQ, gRPC]]
13. [[13 Тестирование в NestJS|Тестирование — TestingModule и e2e]]
14. [[14 Циклические зависимости и ловушки NestJS|Циклические зависимости и ловушки]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "04 NestJS/NestJS"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "04 NestJS/NestJS"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **2, 4, 5, 6 и 7** — по ним спрашивают почти всегда. Порядок слоёв со страницы 5 нужно знать наизусть.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[NestJS — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `nestjs`.

## Материалы
Проверенные ссылки из [awesome-backend](https://github.com/zhashkevych/awesome-backend):
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)
- [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [The Twelve-Factor App](https://12factor.net/)

Официальная документация: [NestJS Documentation](https://docs.nestjs.com/)

## Связи на карте
**Опирается на:** [[00 Node.js|Node.js]] · [[00 TypeScript|TypeScript]] · [[00 Принципы и паттерны кода|Принципы и паттерны кода]]

---
**Подробно в справочнике:**
- [[nestjs|NestJS — все детали]]

**Связанные темы:**
- [[00 Node.js|Node.js]]
- [[00 TypeScript|TypeScript]]
- [[01 Зачем нужен брокер сообщений|RabbitMQ]]
- [[01 Что такое Redis|Redis]]

**Назад:** [[00 Старт|Старт]]
