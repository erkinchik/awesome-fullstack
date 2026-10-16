---
status: 🔴 не начал
---
# Позиционирование и stacking context

> [!core] Одной фразой
> `position` решает, остаётся ли элемент в потоке и от чего отсчитываются `top`/`left`. `z-index` сравнивает элементы только внутри одного stacking context — поэтому `z-index: 9999` иногда «не работает».

## Как работает

| `position` | В потоке? | Отсчёт `top`/`left` |
|:---|:---|:---|
| `static` (по умолчанию) | да | не работают, `z-index` тоже |
| `relative` | да, место сохраняется | от своего обычного положения |
| `absolute` | нет | от ближайшего предка с `position` не `static`, иначе от начального containing block (размером с viewport) |
| `fixed` | нет | от viewport, не прокручивается |
| `sticky` | да | как `relative`, пока не достигнет порога при прокрутке, затем прилипает в пределах родителя |

Ловушка: если у предка есть `transform`, `filter` или `perspective`, `fixed`-потомок отсчитывается от этого предка, а не от viewport.

**Stacking context** — независимый «слой», внутри которого дети упорядочиваются по `z-index`. Снаружи весь контекст сравнивается как одно целое по `z-index` своего корня. Новый контекст создают:
- `position` не `static` + `z-index` не `auto`;
- `position: fixed` или `sticky`;
- `opacity` меньше 1, `transform`, `filter`, `isolation: isolate`;
- flex- или grid-элемент с `z-index` не `auto`.

## Пример: почему модалка под шапкой

```html
<header style="position: relative; z-index: 2">Шапка</header>
<main style="position: relative; z-index: 1">
  <div class="modal" style="position: fixed; z-index: 9999">
    Модалка
  </div>
</main>
```

**Почему так:**
1. `main` с `z-index: 1` создал свой stacking context.
2. `z-index: 9999` у модалки действует только внутри `main`.
3. Снаружи сравниваются `main` (1) и `header` (2) — шапка выше, вместе с ней выше и модалка.
4. Решение — вынести модалку в конец `body` (React: `createPortal`) или убрать `z-index` у `main`.

> [!interview] На собесе спросят
> - **«`absolute` от чего позиционируется?»** От ближайшего предка с `position` не `static`. Поэтому родителю ставят `position: relative`.
> - **«Почему не работает `sticky`?»** У предка `overflow: hidden`/`auto`, не задан `top`, или родитель не выше самого элемента — прилипать некуда.
> - **«Почему `z-index` не работает?»** Либо `position: static`, либо элементы в разных stacking context'ах.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем отличаются `relative`, `absolute`, `fixed` и `sticky`?
> - Относительно чего позиционируется `absolute`-элемент?
> - Что такое stacking context и что его создаёт?
> - Почему элемент с `z-index: 9999` может оказаться под элементом с `z-index: 2`?
>
> Ответы — в [[HTML и CSS — карточки|карточках]] (колода `frontend/htmlcss`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Псевдоклассы и псевдоэлементы\|Псевдоклассы]] | [[00 HTML и CSS\|HTML и CSS]] | [[07 Flexbox в CSS\|Flexbox]] |

**Подробно в справочнике:**
- [[interview-html-css#11. CSS Positioning 🟡|CSS Positioning]]
