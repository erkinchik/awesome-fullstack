---
status: 🔴 не начал
---
# WebSocket через Nginx

> [!core] Одной фразой
> WebSocket начинается с HTTP-запроса с заголовком `Upgrade`, но nginx не передаёт этот заголовок в приложение сам. Его нужно передать явно и увеличить таймаут, иначе nginx закроет тихое соединение через 60 секунд.

## Как работает

1. Браузер шлёт обычный HTTP-запрос с заголовками `Upgrade: websocket` и `Connection: Upgrade`.
2. Сервер отвечает `101 Switching Protocols`, и дальше по этому TCP-соединению идут кадры WebSocket в обе стороны.
3. `Upgrade` и `Connection` — hop-by-hop заголовки: они относятся к одному участку пути, и прокси их не пересылает. Nginx должен передать их сам.
4. После переключения nginx просто гоняет байты между клиентом и приложением.

**Таймаут.** `proxy_read_timeout` (по умолчанию 60 секунд) — это максимальная пауза между двумя чтениями от приложения. Если в чате минуту тишина, nginx закроет соединение. Два решения:
- увеличить `proxy_read_timeout` для этого `location`;
- слать ping от сервера раньше, чем истечёт таймаут. Это надёжнее: заодно видно, что клиент ещё жив.

## Пример: Socket.IO за nginx

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    location /socket.io/ {
        proxy_pass http://app:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host       $host;
        proxy_read_timeout 1h;
    }
}
```

**Почему так:**
1. `map` ставит `Connection: upgrade` только если клиент прислал `Upgrade`. Обычные запросы (long polling у Socket.IO) идут с `Connection: close`.
2. `proxy_http_version 1.1` обязателен: в HTTP/1.0 нет механизма `Upgrade`. С nginx 1.29.7 это значение по умолчанию, но явная строка не мешает.
3. `proxy_read_timeout 1h` — соединение живёт час без данных. Ping от Socket.IO по умолчанию приходит раньше, так что таймаут — запас.
4. При нескольких экземплярах приложения Socket.IO требует sticky sessions (например, `ip_hash`), иначе long polling попадает на разные серверы.

> [!interview] На собесе спросят
> - **«Почему WebSocket за nginx не подключается?»** Nginx не передал `Upgrade` и `Connection`, и приложение получило обычный HTTP-запрос. Нужны `proxy_set_header Upgrade` и `Connection`.
> - **«Почему WebSocket отваливается ровно через минуту?»** Сработал `proxy_read_timeout` в 60 секунд. Увеличить его или слать ping чаще.
> - **«Что происходит с WebSocket при reload nginx?»** Старый worker держит открытые соединения до их закрытия. Долгие соединения могут держать старые workers очень долго; это ограничивает `worker_shutdown_timeout`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Почему WebSocket за nginx не подключается без дополнительной настройки?
> - Почему WebSocket отваливается ровно через минуту и как это исправить?
> - Зачем `map $http_upgrade $connection_upgrade`?
> - Зачем Socket.IO sticky sessions при нескольких экземплярах?
>
> Ответы — в [[Nginx — карточки|карточках]] (колода `devops/nginx`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 Статика сжатие и кэш в Nginx\|Статика и кэш]] | [[00 Nginx\|Nginx]] | [[09 Rate limiting в Nginx\|Rate limiting]] |

**Подробно в документации:**
- [WebSocket proxying](https://nginx.org/en/docs/http/websocket.html)
