---
status: 🔴 не начал
---
# События DOM: погружение, всплытие и делегирование

> [!core] Одной фразой
> Событие проходит три фазы: погружение от `window` вниз к элементу, срабатывание на самом элементе и всплытие обратно вверх. На всплытии построено делегирование: один обработчик на родителе вместо сотни на детях.

## Как работает

```
capture:  window → document → html → body → ul → li
target:   li
bubble:   li → ul → body → html → document → window
```

- По умолчанию `addEventListener` слушает фазу **всплытия**. Третий аргумент `true` или `{ capture: true }` — фазу погружения.
- **`event.target`** — где событие возникло (самый глубокий элемент под курсором).
- **`event.currentTarget`** — на ком висит обработчик, который сейчас выполняется.
- **`stopPropagation()`** останавливает дальнейшее движение события. `stopImmediatePropagation()` вдобавок не даёт сработать другим обработчикам на том же элементе.
- **`preventDefault()`** отменяет действие браузера (переход по ссылке, отправку формы), но не всплытие.
- Не всплывают `focus`, `blur`, `load`, `scroll` на элементах. Вместо `focus`/`blur` для делегирования есть `focusin`/`focusout`.

## Пример: делегирование

```js
document.querySelector('#list').addEventListener('click', (e) => {
  // click could land on <span> inside <li>
  const item = e.target.closest('li');
  if (!item || !e.currentTarget.contains(item)) return;
  item.classList.toggle('selected');
});
```

**Почему так:**
1. Один обработчик на `#list` вместо обработчика на каждом `<li>`: меньше памяти, и новые элементы списка работают без перепривязки.
2. `e.target` может быть вложенным `<span>`, поэтому ищем ближайший `li` через `closest`.
3. Проверка `contains` отсекает случай, когда `closest` нашёл `li` выше самого списка.

> [!interview] На собесе спросят
> - **«Когда `target` совпадает с `currentTarget`?»** Только если кликнули прямо по элементу с обработчиком, а не по его потомку.
> - **«Чем опасен `stopPropagation`?»** Ломает делегирование и аналитику выше по дереву: обработчики на `document` перестают видеть событие.
> - **«Что такое `{ passive: true }`?»** Обещание не вызывать `preventDefault()`. Браузер может прокручивать страницу, не дожидаясь обработчика `touchstart`/`wheel`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Назови три фазы распространения события.
> - Чем `event.target` отличается от `event.currentTarget`?
> - Что такое делегирование событий и зачем оно нужно?
> - Чем `stopPropagation()` отличается от `preventDefault()`?
>
> Ответы — в [[Браузер — карточки|карточках]] (колода `frontend/browser`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 DOM и BOM\|DOM и BOM]] | [[00 Браузер\|Браузер]] | [[08 Хранилища браузера cookies и localStorage\|Хранилища]] |

**Подробно в справочнике:**
- [[interview-browser-web#Event propagation vs event bubbling 🟡|Event propagation vs event bubbling]]
- [[interview-browser-web#event.target vs event.currentTarget 🟢|event.target vs event.currentTarget]]
