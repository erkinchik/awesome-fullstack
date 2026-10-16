---
status: 🔴 не начал
---
# TLS termination и HTTPS в Nginx

> [!core] Одной фразой
> Nginx принимает HTTPS, расшифровывает его и передаёт приложению обычный HTTP по внутренней сети. Сертификат бесплатно выдаёт Let's Encrypt, а certbot сам его получает и продлевает.

## Как работает

**TLS termination** — TLS-соединение заканчивается на nginx:
- сертификаты и ключи лежат в одном месте, а не в каждом экземпляре приложения;
- шифрование — работа CPU, nginx делает её эффективнее Node.js;
- приложение не знает о HTTPS, протокол клиента узнаёт из `X-Forwarded-Proto`.

**Let's Encrypt и certbot:**
1. `certbot --nginx -d example.com` запрашивает сертификат.
2. Let's Encrypt проверяет, что домен твой: кладёт токен, который должен открыться по `http://example.com/.well-known/acme-challenge/...` (HTTP-01). Поэтому порт 80 должен быть открыт.
3. Certbot прописывает сертификат в конфиг nginx и ставит таймер на продление.
4. Сертификат живёт 90 дней, поэтому продлевают только автоматически. Проверка: `certbot renew --dry-run`.

В Docker обычно используют режим `--webroot`: nginx отдаёт `/.well-known/acme-challenge/` из общего volume, а certbot работает в соседнем контейнере.

## Пример: редирект и HTTPS

```nginx
server {
    listen 80;
    server_name example.com;
    location /.well-known/acme-challenge/ { root /var/www/certbot; }
    location / { return 301 https://$host$request_uri; }
}

server {
    listen 443 ssl;
    http2 on;
    server_name example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    add_header Strict-Transport-Security "max-age=31536000" always;

    location / {
        proxy_pass http://app:3000;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Почему так:**
1. Сервер на порту 80 отдаёт проверку Let's Encrypt, а всё остальное перенаправляет на HTTPS с тем же путём (`301`).
2. `fullchain.pem` содержит сертификат вместе с промежуточными. С одним `cert.pem` часть клиентов не сможет проверить цепочку.
3. Старые TLS 1.0 и 1.1 отключены.
4. HSTS говорит браузеру больше не ходить на сайт по HTTP. Подробнее — [[13 HTTPS TLS и HSTS|HTTPS, TLS и HSTS]].
5. `X-Forwarded-Proto` нужен, чтобы приложение не строило ссылки и редиректы на `http://`.

> [!interview] На собесе спросят
> - **«Что такое TLS termination и зачем он?»** HTTPS расшифровывается на nginx или балансировщике. Сертификаты в одном месте, приложение не тратит CPU на шифрование.
> - **«Трафик от nginx до приложения не зашифрован — это нормально?»** Внутри одной машины или закрытой сети — да. Если трафик идёт через чужую сеть, шифруют и этот участок.
> - **«Почему certbot требует открытый порт 80?»** HTTP-01 проверка идёт по HTTP. Без порта 80 нужна DNS-01 проверка через запись в DNS.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое TLS termination и какие у него плюсы?
> - Как Let's Encrypt проверяет, что домен твой?
> - Как настроить редирект с HTTP на HTTPS, не сломав продление сертификата?
> - Почему в `ssl_certificate` указывают `fullchain.pem`, а не `cert.pem`?
>
> Ответы — в [[Nginx — карточки|карточках]] (колода `devops/nginx`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Upstream и балансировка в Nginx\|Upstream]] | [[00 Nginx\|Nginx]] | [[07 Статика сжатие и кэш в Nginx\|Статика и кэш]] |

**Подробно в документации:**
- [Configuring HTTPS servers](https://nginx.org/en/docs/http/configuring_https_servers.html)
- [Certbot instructions](https://certbot.eff.org/instructions)
