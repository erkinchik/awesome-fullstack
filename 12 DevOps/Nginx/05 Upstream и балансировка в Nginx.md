---
status: 🔴 не начал
---
# Upstream и балансировка в Nginx

> [!core] Одной фразой
> Блок `upstream` описывает группу экземпляров приложения, а `proxy_pass` на эту группу распределяет запросы между ними. Упавший экземпляр nginx временно исключает сам.

## Как работает

Теория алгоритмов — в [[04 Балансировка нагрузки|Балансировка нагрузки]]. Здесь — как это пишется в nginx:
- **round robin** — по умолчанию, по кругу. `weight=3` даёт серверу втрое больше запросов;
- **`least_conn`** — серверу с наименьшим числом активных соединений;
- **`ip_hash`** — клиент с одного IP всегда попадает на один сервер (sticky sessions);
- **`hash $key consistent`** — по любому ключу, например по URL.

**Пассивные health checks.** Open-source nginx не опрашивает серверы сам. Он смотрит на реальные запросы:
- запрос к серверу завершился ошибкой или таймаутом — это неудачная попытка;
- `max_fails` неудачных попыток за `fail_timeout` — сервер исключается на `fail_timeout`;
- по умолчанию `max_fails=1`, `fail_timeout=10s`;
- запрос, на котором случилась ошибка, nginx повторяет на следующем сервере (`proxy_next_upstream`).

Активные проверки (`health_check`, опрос `/health` по таймеру) есть только в платной NGINX Plus.

## Пример: три экземпляра NestJS

```nginx
upstream api {
    least_conn;
    server 10.0.0.1:3000 max_fails=3 fail_timeout=30s;
    server 10.0.0.2:3000 max_fails=3 fail_timeout=30s;
    server 10.0.0.3:3000 backup;     # used only when others are down
    keepalive 32;                    # reuse connections to Node.js
}

server {
    location / {
        proxy_pass http://api;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

**Почему так:**
1. `least_conn` лучше round robin, когда запросы разные по длительности.
2. Три ошибки за 30 секунд — сервер исключается на 30 секунд, потом nginx снова пробует его.
3. `keepalive 32` держит до 32 свободных соединений с приложением в каждом worker. Без этого nginx открывает новое TCP-соединение на каждый запрос.
4. Для keepalive нужен HTTP/1.1 и пустой заголовок `Connection`. С версии 1.29.7 HTTP/1.1 — значение по умолчанию, в старых версиях `proxy_http_version 1.1` обязателен.

> [!interview] На собесе спросят
> - **«Как nginx понимает, что сервер упал?»** По реальным запросам: `max_fails` ошибок за `fail_timeout` — и сервер исключён. Активного опроса в open-source версии нет.
> - **«Чем плох `ip_hash`?»** Нагрузка распределяется неравномерно, если много клиентов за одним NAT. Лучше хранить сессии в Redis и не привязывать клиента к серверу.
> - **«Не будет ли POST выполнен дважды?»** Неидемпотентные запросы (POST) nginx по умолчанию не повторяет на другом сервере, если запрос уже ушёл в upstream.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие методы балансировки есть в nginx и чем они отличаются?
> - Как работают `max_fails` и `fail_timeout`?
> - Почему `ip_hash` — не лучший способ хранить сессии?
> - Зачем `keepalive` в upstream и что для него нужно ещё?
>
> Ответы — в [[Nginx — карточки|карточках]] (колода `devops/nginx`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Reverse proxy в Nginx для Node.js\|Reverse proxy]] | [[00 Nginx\|Nginx]] | [[06 TLS termination и HTTPS в Nginx\|TLS и HTTPS]] |

**Подробно в документации:**
- [Using nginx as HTTP load balancer](https://nginx.org/en/docs/http/load_balancing.html)
- [ngx_http_upstream_module](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)

**Связанные темы:**
- [[04 Балансировка нагрузки|Балансировка нагрузки]]
