---
status: 🔴 не начал
---
# Загрузка скриптов: async, defer, module и DOMContentLoaded

> [!core] Одной фразой
> Обычный `<script>` останавливает разбор HTML. `defer` и `async` качают скрипт параллельно, но `defer` выполняет скрипты по порядку после разбора HTML, а `async` — сразу по готовности, в любом порядке.

## Как работает

| | Обычный | `defer` | `async` |
|:---|:---|:---|:---|
| Блокирует парсер | да | нет | нет, только на время выполнения |
| Когда выполняется | сразу после загрузки | после разбора HTML, до `DOMContentLoaded` | сразу после загрузки |
| Порядок | как в документе | как в документе | кто первым скачался |
| `DOMContentLoaded` ждёт | — | да | нет |

- **`type="module"`** ведёт себя как `defer` по умолчанию. С `async` модуль выполнится сразу после загрузки себя и своих импортов.
- `defer` и `async` работают только для внешних скриптов (`src`). На inline-скрипте `defer` игнорируется.
- Если указать оба, побеждает `async`.

**События загрузки:**
- **`DOMContentLoaded`** — HTML разобран, DOM готов, `defer`-скрипты выполнены. Картинки ещё могут грузиться.
- **`load`** (на `window`) — загружено всё: картинки, стили, iframe.

## Пример

```html
<script defer src="vendor.js"></script>
<script defer src="app.js"></script>     <!-- always after vendor.js -->
<script async src="analytics.js"></script> <!-- independent, any moment -->
<script type="module" src="main.js"></script> <!-- deferred by default -->

<script>
  document.addEventListener('DOMContentLoaded', () => initUI());  // DOM is ready
  window.addEventListener('load', () => measureImages());         // images loaded
</script>
```

**Почему так:**
1. `app.js` зависит от `vendor.js`, поэтому оба `defer` — порядок гарантирован.
2. Аналитика ни от чего не зависит, и от неё ничего не зависит, поэтому `async`.
3. Инициализацию интерфейса вешаем на `DOMContentLoaded`: ждать картинок незачем. `load` нужен, только когда важны размеры картинок.

> [!interview] На собесе спросят
> - **«Что выбрать для бандла приложения?»** `defer` или `type="module"`: не блокирует парсер, порядок сохраняется, DOM уже готов.
> - **«Почему скрипт в конце `<body>` хуже `defer`?»** С `defer` загрузка начинается сразу, как парсер увидел тег в `<head>`. В конце `<body>` скрипт начнёт качаться, только когда парсер до него дойдёт.
> - **«Ловушка с `async`»** Два `async`-скрипта, где второй использует первый, сломаются, если второй скачается раньше.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем отличаются обычный скрипт, `defer` и `async`?
> - Когда использовать `defer`, а когда `async`?
> - Как загружается `<script type="module">`?
> - Чем `DOMContentLoaded` отличается от `load`?
>
> Ответы — в [[Браузер — карточки|карточках]] (колода `frontend/browser`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 Reflow repaint и composite\|Reflow и repaint]] | [[00 Браузер\|Браузер]] | [[05 Event loop браузера и requestAnimationFrame\|Event loop браузера]] |

**Подробно в справочнике:**
- [[interview-browser-web#script async vs defer 🟡|script async vs defer]]
- [[interview-browser-web#Render blocking JS 🔴|Render blocking JS]]
- [[interview-browser-web#load vs DOMContentLoaded events 🟡|load vs DOMContentLoaded events]]
- [[08 Page Loaded & Interactivity|Page Loaded & Interactivity]]

**Связанные темы:**
- [[10 Модули ESM и CommonJS|Модули ESM и CommonJS]]
