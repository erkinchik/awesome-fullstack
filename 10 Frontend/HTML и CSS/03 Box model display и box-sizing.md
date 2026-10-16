---
status: 🔴 не начал
---
# Box model, display и box-sizing

> [!core] Одной фразой
> Каждый элемент — прямоугольник из content, padding, border и margin. `box-sizing` решает, что входит в `width`: только контент (`content-box`, по умолчанию) или контент вместе с padding и border (`border-box`).

## Как работает

```
margin → border → padding → content (width × height)
```

**`box-sizing`:**
- `content-box` — `width` относится только к контенту. Padding и border прибавляются сверху.
- `border-box` — `width` уже включает padding и border, контент сжимается под них. Сброс на `border-box` есть почти в каждом CSS reset и в Tailwind.

**`display` задаёт поведение блока в потоке:**
- `block` — с новой строки, на всю ширину родителя, `width`/`height`/`margin` работают со всех сторон. `div`, `p`, `section`, `ul`.
- `inline` — в строке с текстом, ширина по содержимому. `width`/`height` не работают, вертикальные `margin` не сдвигают соседей. `span`, `a`, `strong`.
- `inline-block` — в строке, но размеры и отступы работают как у блока.
- Исключение — **replaced-элементы** (`img`, `input`, `video`): они строчные, но `width`/`height` у них работают.

## Пример

```css
.a {
  box-sizing: content-box;
  width: 200px;
  padding: 20px;
  border: 5px solid;
}
.b {
  box-sizing: border-box;
  width: 200px;
  padding: 20px;
  border: 5px solid;
}

/* the usual global reset */
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

**Почему так:**
1. `.a` на экране шириной 250 px: 200 + 20 × 2 + 5 × 2.
2. `.b` ровно 200 px, контенту остаётся 150 px.
3. С `border-box` колонка `width: 50%` с padding остаётся 50% и не ломает сетку. Поэтому сброс ставят глобально.

> [!interview] На собесе спросят
> - **«Почему у `span` не работает `width`?»** Он `inline`: размер задаёт содержимое строки. Нужен `inline-block`, `block` или flex/grid-родитель.
> - **«Что такое схлопывание margin?»** Вертикальные margin соседних блоков в обычном потоке не складываются, берётся больший: 20 px и 30 px дают 30 px. У flex- и grid-элементов margin не схлопываются.
> - **«Входит ли margin в `border-box`?»** Нет, margin всегда снаружи и не входит ни в один вариант.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Из каких частей состоит box model?
> - Чем `content-box` отличается от `border-box`? Посчитай ширину блока `width: 200px; padding: 20px; border: 5px`.
> - Чем отличаются `block`, `inline` и `inline-block`?
> - Почему у `img` работает `width`, хотя он строчный?
>
> Ответы — в [[HTML и CSS — карточки|карточках]] (колода `frontend/htmlcss`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 Семантический HTML и доступность\|Семантика и доступность]] | [[00 HTML и CSS\|HTML и CSS]] | [[04 Специфичность и каскад CSS\|Специфичность и каскад]] |

**Подробно в справочнике:**
- [[interview-html-css#9. CSS box-sizing 🟢|CSS box-sizing]]
- [[interview-html-css#3. Block and Inline Elements 🟡|Block and Inline Elements]]
