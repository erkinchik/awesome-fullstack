---
status: 🔴 не начал
---
# Что происходит после ввода URL и нажатия Enter

> [!core] Одной фразой
> Браузер узнаёт IP сервера через DNS, открывает TCP-соединение (и TLS для HTTPS), отправляет HTTP-запрос, получает HTML и превращает его в пиксели через critical rendering path.

## Как работает

1. **Разбор ввода.** Браузер решает, URL это или поисковый запрос, и делит URL на схему, хост, путь и query.
2. **HSTS.** Если домен в списке HSTS, запрос сразу переводится на `https://`, ещё до отправки.
3. **DNS.** Ищет IP в кэше браузера, ОС и резолвера. Если нигде нет, резолвер спрашивает по цепочке: root → TLD (`.com`) → authoritative-сервер домена.
4. **TCP.** Трёхстороннее рукопожатие `SYN → SYN-ACK → ACK`, подробно — [[04 TCP handshake и keep-alive|TCP handshake]].
5. **TLS.** Для HTTPS: сертификат сервера проверяется по доверенным CA, стороны договариваются о симметричном ключе.
6. **HTTP-запрос и ответ.** `GET /` с заголовками `Host`, `Accept`, `Cookie`. Сервер отвечает статусом, заголовками (`Content-Type`, `Cache-Control`, `Set-Cookie`) и HTML.
7. **Рендеринг.** HTML → DOM, CSS → CSSOM, render tree, layout, paint, composite.
8. **Подресурсы.** Встречая `<link>`, `<script>`, `<img>`, парсер запускает новые запросы. Многие из них обслуживает кэш.
9. **События.** `DOMContentLoaded`, затем `load`. Страница интерактивна.

На повторном визите многие шаги пропускаются: DNS и TLS-сессия уже в кэше, ресурсы — в [[09 HTTP-кэш в браузере|HTTP-кэше]].

## Пример: что видно в DevTools → Network → Timing

```
Queueing / Stalled      waiting for a free connection
DNS Lookup              domain → IP
Initial connection      TCP handshake
SSL                     TLS handshake
Request sent
Waiting for server response (TTFB)
Content Download
```

**Почему так:** каждая строка — один слой из списка выше. При первом заходе на новый домен DNS, TCP и TLS вместе дают несколько round trip'ов ещё до первого байта HTML. Поэтому помогают `preconnect`, keep-alive и [[07 HTTP-3 и QUIC|HTTP/3]], где транспортное и TLS-рукопожатие совмещены.

> [!interview] На собесе спросят
> - **«Как отвечать на этот вопрос?»** По слоям: URL → DNS → TCP + TLS → HTTP → рендеринг. Потом предложить углубиться в любой слой.
> - **«Где кэшируется DNS?»** В браузере, в ОС, у резолвера провайдера или публичного (`8.8.8.8`, `1.1.1.1`). Время жизни записи задаёт её TTL.
> - **«Что самое медленное на первом заходе?»** Обычно сетевые round trip'ы: DNS, TCP и TLS-рукопожатия. TLS 1.3 сокращает рукопожатие до одного round trip'а, а resumption ускоряет повторные визиты.
> - **«Зачем HSTS?»** Чтобы первый запрос не ушёл по HTTP, где его можно перехватить.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Перечисли по порядку, что происходит после ввода URL и нажатия Enter.
> - Как DNS находит IP, если его нет ни в одном кэше?
> - Что происходит в TLS-рукопожатии и зачем оно нужно?
> - Почему повторный заход на сайт быстрее первого?
>
> Ответы — в [[Браузер — карточки|карточках]] (колода `frontend/browser`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| — | [[00 Браузер\|Браузер]] | [[02 Critical rendering path\|Critical rendering path]] |

**Подробно в справочнике:**
- [[What Happens When You Type a URL and Press Enter?|Пошаговая серия: от URL до пикселей]]
- [[01 User Input & URL Parsing|User Input & URL Parsing]] · [[02 DNS Resolution|DNS Resolution]] · [[03 TCP Handshake & TLS|TCP Handshake & TLS]]
- [[interview-browser-web#What happens after you type google.com? 🔴|What happens after you type google.com?]]
- [[interview-web-protocols#HTTP vs HTTPS 🟡|HTTP vs HTTPS]]

**Связанные темы:**
- [[04 TCP handshake и keep-alive|TCP handshake]]
- [[07 HTTP-3 и QUIC|HTTP/3]]
- [[07 CDN|CDN]]
