---
status: 🔴 не начал
---
# Статика, сжатие и кэш в Nginx

> [!core] Одной фразой
> Nginx сам отдаёт файлы с диска, сжимает ответы и может кэшировать ответы приложения (`proxy_cache`). Node.js при этом получает только те запросы, которые действительно требуют логики.

## Как работает

**Статика.** Nginx читает файл через `sendfile` прямо из ядра в сокет, без копирования в память процесса. Event loop Node.js не тратится на картинки.
- `root /var/www` — к пути добавляется весь URL: `/static/a.js` → `/var/www/static/a.js`;
- `alias /var/www/files/` — часть URL из `location` заменяется: `/static/a.js` → `/var/www/files/a.js`.

**Сжатие.** `gzip on` сжимает ответ на лету. По умолчанию — только `text/html`, остальные типы перечисляют в `gzip_types`. Brotli сжимает лучше, но в стандартную сборку не входит: нужен модуль `ngx_brotli`.

**Кэш.** Заголовок `Cache-Control` говорит браузеру и CDN, сколько хранить файл. А `proxy_cache` хранит ответы приложения на диске nginx, и повторный запрос вообще не доходит до Node.js.

## Пример: SPA, статика и кэш API

```nginx
proxy_cache_path /var/cache/nginx keys_zone=api_cache:10m max_size=1g inactive=10m;

server {
    gzip on;
    gzip_types text/css application/javascript application/json image/svg+xml;

    location /assets/ {
        root /var/www/app;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    location / {
        root /var/www/app;
        try_files $uri /index.html;   # SPA: unknown paths go to index.html
    }

    location /api/catalog/ {
        proxy_pass http://app:3000;
        proxy_cache api_cache;
        proxy_cache_valid 200 1m;
        proxy_cache_use_stale error timeout updating;
        add_header X-Cache-Status $upstream_cache_status;
    }
}
```

**Почему так:**
1. `/assets/` с хэшами в именах кэшируются на год: новая версия получит новое имя.
2. `try_files` отдаёт файл, если он есть, иначе `index.html`, и роутинг делает React.
3. Каталог кэшируется на минуту. При ошибке или таймауте приложения nginx отдаст устаревший ответ (`use_stale`).
4. `X-Cache-Status` показывает `HIT` или `MISS` — так проверяют, работает ли кэш.
5. Ответы с `Set-Cookie` nginx не кэширует, а `Cache-Control` от приложения важнее `proxy_cache_valid`.

> [!interview] На собесе спросят
> - **«Чем `root` отличается от `alias`?»** `root` добавляет к пути весь URL, `alias` заменяет часть URL из `location`.
> - **«Почему статику отдаёт nginx, а не Express?»** Nginx отдаёт файлы через `sendfile` и не занимает event loop Node.js.
> - **«Можно ли кэшировать в nginx персональные ответы?»** Нет, пока ключ кэша не включает пользователя. Иначе один пользователь получит чужие данные.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем `root` отличается от `alias`?
> - Почему статику лучше отдавать nginx, а не Node.js?
> - Как настроить кэш в браузере для файлов с хэшем в имени и почему так можно?
> - Что делает `proxy_cache` и когда он опасен?
>
> Ответы — в [[Nginx — карточки|карточках]] (колода `devops/nginx`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 TLS termination и HTTPS в Nginx\|TLS и HTTPS]] | [[00 Nginx\|Nginx]] | [[08 WebSocket через Nginx\|WebSocket]] |

**Подробно в документации:**
- [Serving Static Content](https://docs.nginx.com/nginx/admin-guide/web-server/serving-static-content/)
- [NGINX Content Caching](https://docs.nginx.com/nginx/admin-guide/content-cache/content-caching/)

**Связанные темы:**
- [[09 HTTP-кэш в браузере|HTTP-кэш в браузере]]
