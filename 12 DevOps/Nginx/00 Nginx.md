---
tags: [карта-бэкенда]
---
# Nginx

> **Одной фразой:** Nginx — веб-сервер и reverse proxy, который стоит перед Node.js-приложением: принимает HTTPS, отдаёт статику, распределяет запросы между экземплярами и защищает приложение от лишней нагрузки. На собесе спрашивают, как он устроен, как написать конфиг и откуда берутся 502 и 504.

Для чего используют: reverse proxy перед Node.js на VPS и в Docker, TLS termination и сертификаты Let's Encrypt, балансировка между экземплярами, раздача статики и SPA, кэш ответов, проксирование WebSocket, ограничение частоты запросов.

## Читай по порядку

1. [[01 Веб-сервер reverse proxy и forward proxy|Веб-сервер, reverse proxy и forward proxy]]
2. [[02 Архитектура Nginx master и worker|Архитектура — master, workers и reload без простоя]]
3. [[03 Конфиг Nginx server и location|Конфиг — server, location и порядок выбора]]
4. [[04 Reverse proxy в Nginx для Node.js|Reverse proxy для Node.js — заголовки и trust proxy]]
5. [[05 Upstream и балансировка в Nginx|Upstream и балансировка]]
6. [[06 TLS termination и HTTPS в Nginx|TLS termination, HTTPS и Let's Encrypt]]
7. [[07 Статика сжатие и кэш в Nginx|Статика, сжатие и кэш]]
8. [[08 WebSocket через Nginx|WebSocket через Nginx]]
9. [[09 Rate limiting в Nginx|Rate limiting — limit_req]]
10. [[10 Ошибки 502 и 504 в Nginx|Ошибки 502 и 504]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "12 DevOps/Nginx"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "12 DevOps/Nginx"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **1, 2, 4 и 10** — reverse proxy, почему nginx держит много соединений, заголовки для Node.js и разбор 502/504 спрашивают почти всегда. Потом **3** — порядок выбора location.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[Nginx — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `devops/nginx`.

## Материалы
Проверенные ссылки из [awesome-backend](https://github.com/zhashkevych/awesome-backend):
- [2 Hours NginX Crash Course + Bonus Content](https://youtu.be/hcw-NjOh8r0)
- [Proxy vs Reverse Proxy Server Explained](https://youtu.be/SqqrOspasag)

## Связи на карте
**Опирается на:** [[00 Сети|Сети]]

---
**Подробно в документации:**
- [nginx documentation](https://nginx.org/en/docs/)
- [Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html)

**Связанные темы:**
- [[01 CI Continuous Delivery и Deployment|CI/CD и Docker]]
- [[04 Балансировка нагрузки|Балансировка нагрузки]]
- [[09 Rate limiting|Rate limiting]]
- [[13 Graceful shutdown|Graceful shutdown]]

**Назад:** [[00 DevOps|DevOps]]
