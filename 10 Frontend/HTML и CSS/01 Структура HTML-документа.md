---
status: 🔴 не начал
---
# Структура HTML-документа: doctype, head, viewport, data-атрибуты

> [!core] Одной фразой
> HTML-документ начинается с `<!DOCTYPE html>`, который включает стандартный режим рендеринга, а в `<head>` лежат невидимые метаданные: кодировка, viewport, заголовок, стили. Всё видимое — в `<body>`.

## Как работает

- **`<!DOCTYPE html>`** — не тег, а инструкция браузеру. Без неё браузер включает **quirks mode** и эмулирует старые ошибки рендеринга: например, иначе считает высоту строк, а таблицы не наследуют размер шрифта.
- **`<html lang="ru">`** — язык страницы. Нужен скринридерам (правильное произношение) и поисковикам.
- **`<meta charset="UTF-8">`** — кодировка. Должна стоять в первых 1024 байтах, иначе браузер может угадать её неверно, и вместо текста появятся «кракозябры». Подробнее — [[05 Текст и кодировки|Кодировки]].
- **`<meta name="viewport" content="width=device-width, initial-scale=1">`** — без неё мобильный браузер рисует страницу шириной ~980 px и уменьшает её. Media queries тогда срабатывают не так, как задумано.
- **`<title>`** — вкладка браузера и заголовок в поисковой выдаче.
- **`data-*` атрибуты** — свои данные на элементе. В JS доступны через `dataset` с переводом в camelCase, в CSS — через `[data-*]` и `attr()`.

## Пример

```html
<!DOCTYPE html>
<html lang="ru">
  <head>
    <meta charset="UTF-8" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1"
    />
    <title>Каталог</title>
    <link rel="stylesheet" href="/styles.css" />
    <script defer src="/app.js"></script>
  </head>
  <body>
    <button data-product-id="42" data-action="add-to-cart">
      В корзину
    </button>
  </body>
</html>
```

```js
btn.dataset.productId; // "42" — always a string
btn.dataset.action; // "add-to-cart"
```

**Почему так:**
1. Doctype стоит первой строкой, поэтому вёрстка рендерится по стандарту.
2. `charset` идёт первым в `<head>`: браузер должен узнать кодировку до того, как прочитает текст.
3. `defer` позволяет держать скрипт в `<head>`: он начнёт качаться сразу и не заблокирует парсер.
4. ID товара лежит в `data-*`, а не в классе вроде `product-42`: классы — для стилей, data-атрибуты — для данных.

> [!interview] На собесе спросят
> - **«Что будет без doctype?»** Quirks mode: браузер эмулирует поведение старых браузеров, и вёрстка разъезжается непредсказуемо.
> - **«Можно ли запретить зум через viewport?»** Технически `user-scalable=no`, но это нарушает доступность: людям с плохим зрением нужен зум.
> - **«Какого типа значения в `dataset`?»** Всегда строки. Число или JSON нужно разбирать самому.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Зачем нужен `<!DOCTYPE html>` и что будет без него?
> - Что делает meta viewport и что будет без неё на мобильном?
> - Что обязательно должно быть в `<head>`?
> - Как прочитать `data-*` атрибут из JS и CSS?
>
> Ответы — в [[HTML и CSS — карточки|карточках]] (колода `frontend/htmlcss`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| — | [[00 HTML и CSS\|HTML и CSS]] | [[02 Семантический HTML и доступность\|Семантика и доступность]] |

**Подробно в справочнике:**
- [[interview-html-css#1. DOCTYPE and HTML Tags 🟢|DOCTYPE and HTML Tags]]
- [[interview-html-css#2. HTML Document Structure 🟢|HTML Document Structure]]
- [[interview-html-css#6. Viewport Meta Tag for Responsive Design 🟡|Viewport Meta Tag]]
- [[interview-html-css#7. Data Attributes 🟡|Data Attributes]]
