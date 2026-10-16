---
status: 🔴 не начал
---
# WebSocket handshake и фреймы

> [!core] Одной фразой
> WebSocket начинается как обычный HTTP-запрос с заголовком `Upgrade: websocket`. Сервер отвечает `101 Switching Protocols`, и дальше по тому же TCP-соединению ходят уже не HTTP-сообщения, а фреймы WebSocket.

## Как работает

1. Клиент отправляет `GET` с заголовками `Upgrade: websocket`, `Connection: Upgrade`, `Sec-WebSocket-Version: 13` и случайным `Sec-WebSocket-Key`.
2. Сервер склеивает ключ с фиксированным GUID из RFC 6455, берёт SHA-1, кодирует в base64 и возвращает в `Sec-WebSocket-Accept`.
3. Клиент проверяет `Accept`. Это доказывает, что ответил настоящий WebSocket-сервер, а не кэш или случайный HTTP-сервер. Это **не** аутентификация и не шифрование.
4. Дальше данные идут **фреймами**. Тип фрейма задаёт opcode: `0x1` текст, `0x2` бинарные данные, `0x8` close, `0x9` ping, `0xA` pong.
5. Фреймы от клиента к серверу всегда маскируются. Это защита от отравления кэша промежуточных прокси, а не шифрование. Шифрует только `wss://`, то есть TLS.
6. Закрытие — обмен фреймами close с кодом: `1000` нормальное закрытие, `1001` уход со страницы, `1008` нарушение политики, `1011` ошибка сервера.

## Пример: что идёт по сети

```ts
const ws = new WebSocket('wss://api.example.com/ws');
ws.onopen = () =>
  ws.send(JSON.stringify({ type: 'join', room: 'general' }));
ws.onmessage = (e) => console.log(JSON.parse(e.data));
ws.onclose = (e) => console.log('closed', e.code, e.reason);
```

```http
GET /ws HTTP/1.1
Host: api.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Origin: https://app.example.com

HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

**Почему так:**
1. Рукопожатие сделано через HTTP, чтобы WebSocket работал на портах 80/443 и проходил через существующую инфраструктуру.
2. Браузер сам добавляет `Origin`. На WebSocket не действует [[07 CORS и preflight-запрос|CORS]], поэтому сервер должен проверять `Origin` сам.
3. После `101` HTTP заканчивается: нет заголовков, статусов и cookie на каждое сообщение. Накладные расходы на фрейм — от 2 байт.
4. Код `1006` по сети не передаётся. Браузер показывает его, когда соединение оборвалось без фрейма close.

> [!interview] На собесе спросят
> - **«Зачем `Sec-WebSocket-Key`, если это не безопасность?»** Чтобы сервер доказал, что понимает протокол WebSocket, и чтобы прокси не отдал закэшированный ответ.
> - **«Действует ли CORS на WebSocket?»** Нет. Браузер отправляет `Origin`, но не блокирует соединение, поэтому проверять `Origin` должен сервер. Иначе возможен Cross-Site WebSocket Hijacking.
> - **«Работает ли WebSocket поверх HTTP/2?»** Классический Upgrade — только HTTP/1.1. Для HTTP/2 есть RFC 8441 (extended CONNECT), но поддерживают его не все прокси и серверы.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Опиши WebSocket handshake по шагам.
> - Зачем `Sec-WebSocket-Key` и `Sec-WebSocket-Accept`?
> - Действует ли CORS на WebSocket и что проверять на сервере?
> - Какие типы фреймов бывают и что значит код закрытия `1006`?
>
> Ответы — в [[Real-time и WebSockets — карточки|карточках]] (колода `arch/realtime`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 Способы real-time связи\|Способы real-time]] | [[00 Real-time и WebSockets\|Real-time]] | [[03 ws vs Socket.IO\|ws vs Socket.IO]] |

**Подробно в справочнике:**
- [[interview-web-protocols#WebSocket handshake|WebSocket handshake]]
- [[interview-web-protocols#Client API|WebSocket Client API]]

**Подробно в документации:**
- [RFC 6455 — The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
