---
status: 🔴 не начал
---
# Хранилища браузера: cookies, localStorage, sessionStorage, IndexedDB

> [!core] Одной фразой
> Cookies маленькие и сами уходят на сервер с каждым запросом. localStorage и sessionStorage — синхронные key-value строки только для JS. IndexedDB — асинхронная база для больших структурированных данных.

## Как работает

| | Cookies | localStorage | sessionStorage | IndexedDB |
|:---|:---|:---|:---|:---|
| Объём | ~4 КБ на cookie | ~5 МБ на origin | ~5 МБ на origin | сотни МБ и больше, зависит от диска |
| Живёт | до `Expires`/`Max-Age` или до закрытия браузера | пока не удалят | пока открыта вкладка | пока не удалят |
| Видимость | domain + path | origin | origin + вкладка | origin |
| Уходит на сервер | да, автоматически | нет | нет | нет |
| API | `document.cookie`, `Set-Cookie` | синхронный | синхронный | асинхронный |

**Флаги cookie:**
- `HttpOnly` — недоступна из JS, XSS не украдёт её через `document.cookie`.
- `Secure` — только по HTTPS.
- `SameSite=Strict | Lax | None` — отправлять ли cookie с запросами с чужих сайтов. Защита от CSRF. `None` требует `Secure`.

## Пример

```js
localStorage.setItem('theme', 'dark');            // survives browser restart
sessionStorage.setItem('step', '2');               // gone when the tab closes
localStorage.setItem('user', JSON.stringify(u));   // only strings: serialize objects

// Session cookie is set by the server, JS cannot read it:
// Set-Cookie: sid=abc; HttpOnly; Secure; SameSite=Lax; Path=/
```

**Почему так:**
1. Тема интерфейса не секретна и нужна только JS — localStorage.
2. Шаг мастера не должен переживать закрытие вкладки — sessionStorage.
3. Web Storage хранит только строки, объекты сериализуем через JSON.
4. Идентификатор сессии кладёт сервер в `HttpOnly`-cookie: браузер сам отправит её, а скрипт не прочитает.

> [!interview] На собесе спросят
> - **«Где хранить токен авторизации?»** В `HttpOnly; Secure; SameSite`-cookie. В localStorage его прочитает любой скрипт на странице, включая внедрённый через XSS.
> - **«Почему localStorage плох для больших данных?»** Он синхронный и блокирует главный поток. Для больших объёмов и офлайна — IndexedDB.
> - **«Видит ли sessionStorage соседняя вкладка?»** Нет. Даже две вкладки одного сайта получают разные sessionStorage.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем cookies отличаются от localStorage?
> - Чем localStorage отличается от sessionStorage?
> - Что делают флаги `HttpOnly`, `Secure` и `SameSite`?
> - Когда нужен IndexedDB вместо localStorage?
>
> Ответы — в [[Браузер — карточки|карточках]] (колода `frontend/browser`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 События DOM всплытие и делегирование\|События DOM]] | [[00 Браузер\|Браузер]] | [[09 HTTP-кэш в браузере\|HTTP-кэш]] |

**Подробно в справочнике:**
- [[interview-browser-web#localStorage / sessionStorage / Cookies differences 🟡|localStorage / sessionStorage / Cookies]]
- [[Caching in the Browser#🔄 Types of Caching in Browsers|Types of Caching in Browsers (IndexedDB / LocalStorage)]]
- [[interview-web-protocols#JWT vs Session cookies|JWT vs Session cookies]]

**Связанные темы:**
- [[00 Безопасность бэкенда|Безопасность]]
