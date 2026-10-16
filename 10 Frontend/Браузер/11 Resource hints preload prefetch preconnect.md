---
status: 🔴 не начал
---
# Resource hints: dns-prefetch, preconnect, preload, prefetch

> [!core] Одной фразой
> Resource hints — теги `<link>`, которые заранее подсказывают браузеру сетевую работу: разрешить домен, открыть соединение или скачать файл. Так браузер начинает загрузку раньше, чем сам нашёл бы ресурс.

## Как работает

От лёгкого к тяжёлому:

| Подсказка | Что делает | Когда |
|:---|:---|:---|
| `dns-prefetch` | только DNS | сторонние домены, которые понадобятся позже |
| `preconnect` | DNS + TCP + TLS | 2–4 критичных сторонних origin'а (шрифты, CDN) |
| `preload` | качает ресурс с высоким приоритетом | то, что точно нужно **этой** странице |
| `prefetch` | качает в простое с низким приоритетом | то, что нужно **следующей** странице |

- `preload` обязателен атрибут `as` (`font`, `image`, `script`, `style`). Без него браузер не выставит правильный приоритет и может скачать файл дважды.
- Шрифты грузятся в режиме CORS, поэтому их `preload` и `preconnect` требуют `crossorigin`.
- Неиспользованный `preload` — потеря трафика. Chrome пишет в консоль предупреждение.

## Пример: ускоряем LCP-картинку и шрифт

```html
<head>
  <link
    rel="preconnect"
    href="https://fonts.gstatic.com"
    crossorigin
  />
  <link rel="dns-prefetch" href="https://analytics.example.com" />

  <link
    rel="preload"
    as="image"
    href="/hero.avif"
    fetchpriority="high"
  />
  <link
    rel="preload"
    as="font"
    href="/inter.woff2"
    type="font/woff2"
    crossorigin
  />

  <link rel="prefetch" href="/checkout.js" />
</head>
```

**Почему так:**
1. `preconnect` к серверу шрифтов экономит DNS, TCP и TLS — несколько сотен миллисекунд на медленной сети.
2. Hero-картинка указана в CSS или ниже по документу. Без `preload` браузер узнает о ней поздно, а это прямо бьёт по LCP.
3. Шрифт иначе начнёт качаться только после построения CSSOM и render tree.
4. Скрипт оформления заказа нужен на следующем шаге, поэтому он качается в простое и не мешает текущей странице.

> [!interview] На собесе спросят
> - **«Чем `preload` отличается от `prefetch`?»** `preload` — для текущей страницы, высокий приоритет, сейчас. `prefetch` — для будущей навигации, низкий приоритет, в простое.
> - **«Почему не поставить `preconnect` ко всем доменам?»** Каждое соединение стоит CPU и памяти, а неиспользованное закроется впустую. Лучше 2–4 самых важных.
> - **«Что такое `fetchpriority`?»** Атрибут, который повышает или понижает приоритет конкретной загрузки. Часто ставят `high` на LCP-картинку.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем отличаются `dns-prefetch`, `preconnect`, `preload` и `prefetch`?
> - Когда `preload` вредит?
> - Зачем `crossorigin` при `preload` шрифта?
>
> Ответы — в [[Браузер — карточки|карточках]] (колода `frontend/browser`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[10 Service Worker и стратегии кэша\|Service Worker]] | [[00 Браузер\|Браузер]] | [[12 Core Web Vitals LCP INP CLS\|Core Web Vitals]] |

**Подробно в справочнике:**
- [[interview-browser-web#Browser hints (prefetch, preload, preconnect, dns-prefetch) 🟡|Browser hints]]
- [[interview-browser-web#How to optimize a web page? 🔴|How to optimize a web page?]]
