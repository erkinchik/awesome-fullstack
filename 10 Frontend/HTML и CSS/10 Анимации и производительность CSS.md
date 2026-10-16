---
status: 🔴 не начал
---
# Анимации и производительность CSS: transform вместо top

> [!core] Одной фразой
> Плавная анимация — это 60 кадров в секунду, то есть ~16 мс на кадр. Анимировать стоит только `transform` и `opacity`: они меняются на этапе composite на GPU и не запускают layout и paint.

## Как работает

- `top`, `left`, `width`, `height`, `margin` — каждый кадр пересчитывает layout, потом paint. На слабом телефоне это не влезает в 16 мс, и анимация дёргается.
- `color`, `background`, `box-shadow` — layout не нужен, но paint на каждом кадре.
- `transform` (`translate`, `scale`, `rotate`) и `opacity` — если элемент на отдельном слое, браузер только сдвигает или проявляет готовую текстуру.
- `will-change: transform` заранее выносит элемент в отдельный слой. Каждый слой занимает память GPU, поэтому ставят его только на то, что реально анимируется.
- CSS-анимации `transform`/`opacity` выполняются в потоке композитора и остаются плавными, даже когда главный поток занят JS.
- `prefers-reduced-motion` — настройка пользователя «меньше движения». Её нужно уважать.

## Пример: выезжающая панель

```css
/* ❌ layout + paint on every frame */
.panel       { position: fixed; left: -300px; transition: left .3s; }
.panel.open  { left: 0; }

/* ✅ composite only */
.panel       { position: fixed; left: 0; transform: translateX(-100%);
               transition: transform .3s ease-out; }
.panel.open  { transform: translateX(0); }

@media (prefers-reduced-motion: reduce) {
  .panel { transition: none; }
}
```

**Почему так:**
1. Первый вариант на каждом кадре меняет геометрию: браузер считает layout всего, что зависит от панели, и перерисовывает её.
2. Второй вариант меняет только положение готового слоя — работа GPU, без layout и paint.
3. `transform` не сдвигает соседей и не учитывается в CLS, поэтому заодно не портит [[12 Core Web Vitals LCP INP CLS|Core Web Vitals]].
4. Для пользователей с вестибулярными нарушениями анимацию отключаем.

> [!interview] На собесе спросят
> - **«Почему `transform` быстрее `left`?»** `left` меняет геометрию и запускает layout и paint. `transform` меняется на этапе composite без пересчёта соседей.
> - **«Почему не поставить `will-change` на всё?»** Каждый слой ест память GPU. Сотни слоёв на мобильном замедляют страницу.
> - **«Как проверить?»** DevTools → Performance (кадры и long tasks) и Rendering → Paint flashing: зелёным подсвечиваются перерисованные области.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Почему анимировать `transform` лучше, чем `top`/`left`?
> - Какие свойства безопасно анимировать и почему?
> - Что делает `will-change` и чем опасно им злоупотреблять?
> - Что такое `prefers-reduced-motion`?
>
> Ответы — в [[HTML и CSS — карточки|карточках]] (колода `frontend/htmlcss`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[09 Адаптивная вёрстка и единицы CSS\|Адаптивная вёрстка]] | [[00 HTML и CSS\|HTML и CSS]] | [[11 SCSS и архитектура CSS\|SCSS и архитектура]] |

**Подробно в справочнике:**
- [[Browser Rendering#GPU-Accelerated Animations|GPU-Accelerated Animations]]
- [[interview-html-css#12. CSSOM 🟡|CSSOM and Performance]]

**Связанные темы:**
- [[03 Reflow repaint и composite|Reflow, repaint и composite]]
- [[05 Event loop браузера и requestAnimationFrame|requestAnimationFrame]]
