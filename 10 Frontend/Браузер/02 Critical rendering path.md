---
status: 🔴 не начал
---
# Critical rendering path: от HTML до пикселей

> [!core] Одной фразой
> Critical rendering path — цепочка шагов, которые браузер проходит до первого кадра: DOM, CSSOM, render tree, layout, paint, composite. Чем меньше блокирующих ресурсов на этом пути, тем раньше пользователь видит страницу.

## Как работает

1. **DOM.** Байты HTML → символы → токены → дерево узлов. Строится постепенно, по мере прихода данных.
2. **CSSOM.** Весь CSS разбирается в отдельное дерево стилей. Рисовать раньше нельзя: правило в конце файла может переопределить правило в начале.
3. **Render tree.** DOM + CSSOM, только видимые узлы с вычисленными стилями. `display: none` и `<head>` не попадают, `visibility: hidden` попадает (место занимает), `::before` попадает.
4. **Layout (reflow).** Точные размеры и координаты каждого блока.
5. **Paint.** Заливка пикселей: текст, цвета, рамки, тени. Рисуется по слоям.
6. **Composite.** GPU складывает слои в итоговый кадр.

**Что блокирует путь:**
- **CSS** — render-blocking: пока CSSOM не готов, кадра не будет.
- **`<script>` без `async`/`defer`** — parser-blocking: парсер HTML стоит, пока скрипт скачивается и выполняется. А выполниться скрипт может только после CSS, стоящего выше: он вправе читать стили.

## Пример: ускоряем первый кадр

```html
<head>
  <!-- 1. Critical above-the-fold styles inline: no extra round trip -->
  <style>
    body { margin: 0 } .hero { min-height: 60vh }
  </style>

  <!-- 2. Non-critical CSS does not block rendering -->
  <link rel="stylesheet" href="print.css" media="print" />

  <!-- 3. App script does not block the parser -->
  <script defer src="app.js"></script>

  <!-- 4. Start the font download early -->
  <link
    rel="preload"
    as="font"
    href="/inter.woff2"
    type="font/woff2"
    crossorigin
  />
</head>
```

**Почему так:** inline-стили не требуют отдельного запроса. CSS с неподходящим `media` браузер качает с низким приоритетом и рендер им не блокирует. `defer` убирает скрипт с пути парсера. `preload` начинает загрузку шрифта до того, как браузер найдёт его в CSSOM.

> [!interview] На собесе спросят
> - **«Чем render-blocking отличается от parser-blocking?»** CSS не даёт нарисовать кадр, но DOM строится дальше. Синхронный скрипт останавливает сам разбор HTML.
> - **«Почему CSS кладут в `<head>`, а не в конец?»** Иначе браузер нарисует страницу без стилей и потом перерисует (FOUC), а скрипты всё равно будут ждать CSSOM.
> - **«Какие метрики зависят от CRP?»** FCP и LCP: оба ждут, пока пройдут блокирующие ресурсы.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Назови шаги critical rendering path по порядку.
> - Почему CSS блокирует рендеринг?
> - Какие элементы не попадают в render tree?
> - Как сократить critical rendering path? Назови три приёма.
>
> Ответы — в [[Браузер — карточки|карточках]] (колода `frontend/browser`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 Что происходит после ввода URL\|Ввод URL]] | [[00 Браузер\|Браузер]] | [[03 Reflow repaint и composite\|Reflow и repaint]] |

**Подробно в справочнике:**
- [[interview-browser-web#Critical rendering path 🔴|Critical rendering path]]
- [[Browser Rendering#Rendering Stages|Rendering Stages]] · [[Browser Rendering#Blocking Resources|Blocking Resources]]
- [[interview-browser-web#Render blocking JS 🔴|Render blocking JS]]
- [[Stages of Page Rendering|Схема этапов рендеринга]]
