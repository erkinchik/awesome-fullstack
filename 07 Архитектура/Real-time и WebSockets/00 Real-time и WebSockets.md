---
tags: [карта-бэкенда]
---
# Real-time и WebSockets

> **Одной фразой:** Real-time — это когда сервер сам сообщает клиенту о событии, не дожидаясь запроса. Выбор между polling, SSE и WebSocket зависит от того, кто и как часто отправляет данные, а самая сложная часть — масштабирование и надёжность долгих соединений.

Для чего используют: чаты, уведомления, статусы заказов и доставки, live-дашборды, совместное редактирование, онлайн-игры, стриминг ответов LLM.

## Читай по порядку

1. [[01 Способы real-time связи|Способы real-time связи — polling, SSE, WebSocket, WebRTC]]
2. [[02 WebSocket handshake и фреймы|WebSocket handshake и фреймы]]
3. [[03 ws vs Socket.IO|ws vs Socket.IO]]
4. [[04 WebSocket gateways в NestJS|Gateways в NestJS]]
5. [[05 Аутентификация WebSocket|Аутентификация WebSocket]]
6. [[06 Масштабирование WebSocket|Масштабирование WebSocket — sticky sessions и Redis adapter]]
7. [[07 Надёжность WebSocket-соединения|Надёжность соединения — heartbeat, reconnect, доставка, backpressure]]
8. [[08 Server-Sent Events|Server-Sent Events — простая альтернатива]]
9. [[09 WebSocket за nginx и балансировщиком|WebSocket за nginx и балансировщиком]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "07 Архитектура/Real-time и WebSockets"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "07 Архитектура/Real-time и WebSockets"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **1, 2, 6 и 7** — выбор между polling, SSE и WebSocket, handshake, масштабирование на несколько серверов и гарантии доставки спрашивают почти всегда.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[Real-time и WebSockets — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `arch/realtime`.

## Материалы
В [awesome-backend](https://github.com/zhashkevych/awesome-backend) материалов по WebSocket и SSE нет, поэтому здесь официальная документация:
- [MDN — The WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
- [RFC 6455 — The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
- [Socket.IO — Documentation](https://socket.io/docs/v4/)
- [NestJS — Gateways](https://docs.nestjs.com/websockets/gateways)

## Связи на карте
**Опирается на:** [[00 API|API]] · [[00 Node.js|Node.js]]

---
**Подробно в справочнике:**
- [[interview-web-protocols#WebSockets 🔴|WebSockets — все детали]]
- [[rest-api#WebSockets|WebSockets vs SSE vs Long Polling]]

**Связанные темы:**
- [[00 API|API]]
- [[10 Pub-Sub и Streams|Redis Pub/Sub и Streams]]
- [[04 Балансировка нагрузки|Балансировка нагрузки]]
- [[01 Веб-сервер reverse proxy и forward proxy|Nginx]]

**Назад:** [[00 Архитектура|Архитектура]]
