---
status: 🔴 не начал
---
# Reflow, repaint и composite

> [!core] Одной фразой
> Изменение стиля запускает не весь конвейер, а только его хвост: геометрия — layout, paint и composite; цвет — paint и composite; `transform` и `opacity` — только composite. Чем раньше в конвейере начинается работа, тем она дороже.

## Как работает

| Что меняем | Пример свойств | Какие этапы |
|:---|:---|:---|
| Геометрию | `width`, `height`, `margin`, `top`, `font-size` | layout → paint → composite |
| Только внешний вид | `color`, `background`, `box-shadow` | paint → composite |
| Слой целиком | `transform`, `opacity` | composite |

- **Reflow (layout)** — пересчёт размеров и позиций. Изменение одного блока может сдвинуть соседей и родителей, поэтому это самое дорогое.
- **Repaint** — перерисовка пикселей без изменения геометрии.
- **Composite** — сборка готовых слоёв на GPU. `transform` и `opacity` меняются здесь, если элемент вынесен в отдельный слой.

Браузер копит изменения и делает layout один раз перед кадром. Но если JS читает геометрию (`offsetWidth`, `getBoundingClientRect()`, `scrollTop`) после записи, браузер обязан сделать layout немедленно — это **forced synchronous layout**. Чтения и записи вперемешку в цикле дают **layout thrashing**: layout на каждой итерации.

## Пример: layout thrashing

```js
// ❌ read → write → read → write: forced layout on every iteration
items.forEach((el) => {
  el.style.width = el.offsetWidth + 10 + 'px';
});

// ✅ all reads first, then all writes: one layout before the next frame
const widths = items.map((el) => el.offsetWidth);
items.forEach((el, i) => {
  el.style.width = widths[i] + 10 + 'px';
});
```

**Почему так:**
1. В первом варианте запись делает layout «грязным», а следующее чтение `offsetWidth` заставляет пересчитать его прямо сейчас.
2. На 1000 элементов это 1000 layout'ов за один кадр.
3. Во втором варианте все чтения идут по актуальному layout'у, а записи копятся до кадра.

Несколько записей подряд (`el.style.width = …; el.style.height = …`) сами по себе thrashing не вызывают — браузер сделает один layout.

> [!interview] На собесе спросят
> - **«Чем reflow отличается от repaint?»** Reflow пересчитывает геометрию и всегда тянет за собой repaint. Repaint только перерисовывает пиксели.
> - **«Что вызывает forced layout?»** Чтение геометрии после изменения стилей: `offsetHeight`, `getBoundingClientRect()`, `getComputedStyle()`, `scrollTop`.
> - **«Как найти проблему?»** DevTools → Performance: фиолетовые блоки Layout с пометкой «Forced reflow».

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем reflow отличается от repaint?
> - Какие этапы запускает изменение `width`, `color` и `transform`?
> - Что такое layout thrashing и как его избежать?
> - Почему несколько записей стилей подряд не вызывают лишних reflow?
>
> Ответы — в [[Браузер — карточки|карточках]] (колода `frontend/browser`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 Critical rendering path\|Critical rendering path]] | [[00 Браузер\|Браузер]] | [[04 Загрузка скриптов async defer module\|Загрузка скриптов]] |

**Подробно в справочнике:**
- [[Browser Rendering#Layout|Layout]] · [[Browser Rendering#Paint|Paint]] · [[Browser Rendering#Composite|Composite]]
- [[interview-browser-web#How to optimize a web page? 🔴|How to optimize a web page? (раздел Rendering)]]
- [[interview-html-css#12. CSSOM 🟡|CSSOM and Performance]]

**Связанные темы:**
- [[10 Анимации и производительность CSS|Анимации в CSS: transform вместо top]]
