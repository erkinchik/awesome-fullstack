---
status: 🔴 не начал
---
# Same-origin policy и безопасность в браузере

> [!core] Одной фразой
> Браузер изолирует сайты друг от друга по origin (схема + хост + порт): скрипт одного сайта не может читать данные другого. Остальные механизмы — CORS, CSP, флаги cookie — либо аккуратно ослабляют это правило, либо закрывают дыры, которые оно не покрывает.

## Как работает

**Origin** — `схема + хост + порт`. `https://app.com` и `https://api.app.com` — разные origin'ы, как и `http://app.com`.

**Same-origin policy** запрещает чужому origin'у:
- читать ответы `fetch`/XHR;
- лезть в DOM чужого iframe;
- читать его localStorage и IndexedDB.

При этом **отправлять** запросы на чужой сайт можно: формы, `<img>`, `<script src>`. Отсюда и защиты:

| Угроза | Суть | Защита в браузере |
|:---|:---|:---|
| Нужен доступ к своему API на другом домене | SOP блокирует чтение ответа | [[07 CORS и preflight-запрос\|CORS]]: сервер разрешает origin заголовком `Access-Control-Allow-Origin` |
| XSS | чужой скрипт выполняется на вашем origin'е, и SOP уже не помогает | экранирование вывода, `textContent`, CSP, `HttpOnly`-cookie |
| CSRF | чужой сайт отправляет запрос, браузер сам прикладывает ваши cookie | `SameSite`-cookie, CSRF-токен |
| Clickjacking | ваш сайт встроили в невидимый iframe | CSP `frame-ancestors` или `X-Frame-Options` |

## Пример: CSP против внедрённого скрипта

```http
Content-Security-Policy: script-src 'nonce-r4nd0m' 'strict-dynamic'; object-src 'none'; base-uri 'none'
```

```html
<script nonce="r4nd0m" src="/app.js"></script>  <!-- runs -->
<script>stealCookies()</script>                 <!-- injected, no nonce: blocked -->
```

**Почему так:** сервер на каждый ответ генерирует новый случайный nonce. Свои скрипты он помечает этим значением, а атакующий его не знает. Даже если XSS прошла в разметку, браузер не выполнит скрипт без правильного nonce.

> [!interview] На собесе спросят
> - **«CORS защищает сервер?»** Нет. Это правило браузера о том, может ли страница **прочитать** ответ. curl и бэкенд-запросы CORS не замечают, а простой запрос из браузера до сервера всё равно доходит.
> - **«Почему `*` нельзя с credentials?»** Браузер отвергнет ответ: для запросов с cookie сервер обязан указать конкретный origin.
> - **«Защищает ли SOP от XSS?»** Нет: внедрённый скрипт выполняется на вашем же origin'е и имеет все его права.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое origin и что запрещает same-origin policy?
> - Почему CORS не защищает сервер от запросов?
> - Чем XSS отличается от CSRF и какие браузерные механизмы от них защищают?
>
> Ответы — в [[Браузер — карточки|карточках]] (колода `frontend/browser`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[12 Core Web Vitals LCP INP CLS\|Core Web Vitals]] | [[00 Браузер\|Браузер]] | — |

**Подробно в справочнике:**
- [[interview-browser-web#CORS 🔴|CORS]]
- [[interview-browser-web#XSS Attacks 🔴|XSS Attacks]]
- [[interview-browser-web#Content Security Policy (CSP) 🔴|Content Security Policy (CSP)]]

**Связанные темы:**
- [[00 Безопасность бэкенда|Безопасность]]
- [[07 CORS и preflight-запрос|CORS]]
- [[08 Хранилища браузера cookies и localStorage|Флаги cookie]]
