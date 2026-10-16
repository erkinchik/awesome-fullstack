---
status: 🔴 не начал
---
# DOM и BOM

> [!core] Одной фразой
> DOM — живое дерево объектов, в которое браузер превращает HTML; через него JS читает и меняет страницу. BOM — всё остальное окружение браузера вокруг документа: `window`, `location`, `history`, `navigator`.

## Как работает

**DOM** (корень — `document`):
- Каждый тег, атрибут и кусок текста — узел дерева.
- Изменение DOM сразу отражается на странице: браузер пересчитает стили и при необходимости перерисует.
- Стандарт — DOM Standard от WHATWG.

**BOM** (корень — `window`, он же глобальный объект):
- `location` — текущий URL и переходы, `history` — навигация и `pushState`, `navigator` — язык, онлайн-статус, сервис-воркеры, `screen` — экран.
- Таймеры, `localStorage`, `fetch` тоже живут на `window`.
- Раньше BOM не был стандартизирован. Сейчас почти всё из него описано в HTML Standard.

```
window              ← BOM, global object
├── document        ← DOM
├── location, history, navigator, screen
└── localStorage, setTimeout, fetch
```

**Shadow DOM** — изолированное поддерево внутри элемента (`attachShadow`). Стили внутри не вытекают наружу, внешние не проникают внутрь. На нём построены Web Components и встроенные элементы вроде `<video>`.

## Пример: живые и статические коллекции

```js
const live = document.getElementsByClassName('item'); // live HTMLCollection
const snap = document.querySelectorAll('.item');      // static NodeList

document.body.append(Object.assign(document.createElement('div'), { className: 'item' }));

live.length; // grew by 1
snap.length; // unchanged
```

**Почему так:** `getElementsBy*` возвращает живую коллекцию — она пересчитывается при каждом изменении DOM. `querySelectorAll` делает снимок на момент вызова. Отсюда ловушка: удаляя элементы в цикле по живой коллекции, легко пропустить каждый второй.

> [!interview] На собесе спросят
> - **«`textContent` или `innerHTML`?»** `textContent` вставляет текст как есть. `innerHTML` разбирает строку как HTML — с пользовательскими данными это XSS.
> - **«Чем DOM отличается от HTML?»** HTML — текст, который пришёл с сервера. DOM — объектная модель после разбора и всех изменений из JS. Браузер ещё и исправляет ошибки разметки.
> - **«Что такое `window`?»** Корень BOM и глобальный объект: `var` на верхнем уровне классического скрипта становится его свойством.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое DOM и чем он отличается от исходного HTML?
> - Чем DOM отличается от BOM? Приведи примеры объектов BOM.
> - Чем живая коллекция отличается от статической?
> - Зачем нужен Shadow DOM?
>
> Ответы — в [[Браузер — карточки|карточках]] (колода `frontend/browser`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Event loop браузера и requestAnimationFrame\|Event loop браузера]] | [[00 Браузер\|Браузер]] | [[07 События DOM всплытие и делегирование\|События DOM]] |

**Подробно в справочнике:**
- [[interview-browser-web#What is DOM? 🟢|What is DOM?]]
- [[interview-browser-web#DOM vs BOM 🟡|DOM vs BOM]]
- [[interview-browser-web#Shadow DOM 🟡|Shadow DOM]]
