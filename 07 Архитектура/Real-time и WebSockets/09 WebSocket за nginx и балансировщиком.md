---
status: 🔴 не начал
---
# WebSocket за nginx и балансировщиком

> [!core] Одной фразой
> Прокси по умолчанию не передаёт заголовки `Upgrade` и `Connection` дальше и закрывает «молчащие» соединения через минуту. Для WebSocket их пробрасывают явно и увеличивают таймауты.

## Как работает

1. `Upgrade` и `Connection` — hop-by-hop заголовки: каждый прокси обрабатывает их сам и не передаёт дальше. Без явной настройки бэкенд получит обычный `GET` и не сделает upgrade.
2. Upgrade работает только в HTTP/1.1, поэтому до бэкенда нужен `proxy_http_version 1.1`.
3. `proxy_read_timeout` по умолчанию 60 секунд: если за это время бэкенд ничего не отправил, nginx закрывает соединение. Лечат heartbeat чаще таймаута и увеличенным таймаутом.
4. Для SSE отключают буферизацию ответа (`proxy_buffering off`), иначе nginx копит события и отдаёт их пачкой.
5. Облачные балансировщики (AWS ALB и подобные) закрывают соединение после простоя (idle timeout). При reload nginx старые воркеры ждут, пока закроются их WebSocket-соединения, — это ограничивает `worker_shutdown_timeout`.

## Пример

```nginx
map $http_upgrade $connection_upgrade {
  default upgrade;
  ''      close;
}

upstream realtime {
  ip_hash;                     # sticky: needed for Socket.IO long polling
  server app1:3000;
  server app2:3000;
}

server {
  location /socket.io/ {
    proxy_pass http://realtime;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_read_timeout 120s;
  }

  location /events/ {          # SSE
    proxy_pass http://realtime;
    proxy_buffering off;
    proxy_read_timeout 1h;
  }
}
```

**Почему так:**
1. `map` ставит `Connection: upgrade` только если клиент прислал `Upgrade`. Обычные запросы на этот location получают `close` и не ломаются.
2. `ip_hash` нужен только из-за long polling. Если в Socket.IO включён только транспорт `websocket`, можно обычный round robin.
3. `proxy_read_timeout 120s` вместе с ping раз в 25–30 секунд даёт запас: соединение не закроется, пока клиент жив.
4. `X-Forwarded-For` нужен, чтобы бэкенд видел реальный IP клиента, а не адрес nginx.

> [!interview] На собесе спросят
> - **«WebSocket за nginx рвётся ровно через минуту. Почему?»** `proxy_read_timeout` 60 секунд по умолчанию, а сообщений за это время не было. Нужен heartbeat или больший таймаут.
> - **«Почему без настройки nginx handshake не проходит?»** `Upgrade` и `Connection` — hop-by-hop заголовки, nginx их не передаёт, и бэкенд не видит запроса на upgrade. К тому же nginx по умолчанию ходит к бэкенду по HTTP/1.0.
> - **«SSE приходит пачками с задержкой. Что не так?»** nginx буферизует ответ. Нужен `proxy_buffering off` или заголовок `X-Accel-Buffering: no` от бэкенда.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие директивы nginx нужны, чтобы проксировать WebSocket?
> - Почему WebSocket за nginx рвётся ровно через минуту?
> - Почему SSE через nginx приходит пачками и как это исправить?
> - Когда за балансировщиком нужен `ip_hash`, а когда нет?
>
> Ответы — в [[Real-time и WebSockets — карточки|карточках]] (колода `arch/realtime`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 Server-Sent Events\|Server-Sent Events]] | [[00 Real-time и WebSockets\|Real-time]] | — |

**Подробно в документации:**
- [nginx — WebSocket proxying](https://nginx.org/en/docs/http/websocket.html)

**Связанные темы:**
- [[00 Nginx|Nginx]]
- [[04 Балансировка нагрузки|Балансировка нагрузки]]
