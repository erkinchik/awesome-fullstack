---
status: 🔴 не начал
---
# Code splitting и tree shaking

> [!core] Одной фразой
> Code splitting делит бандл на части, которые загружаются по мере необходимости. Tree shaking удаляет из бандла код, который никто не импортирует. Оба уменьшают объём JS при первой загрузке.

## Как работает

**Code splitting:**
- Динамический `import('./Page')` — это точка разделения. Сборщик выносит модуль и его зависимости в отдельный chunk.
- Chunk загружается, когда код до него дошёл: при переходе на страницу, открытии модалки.
- Обычно делят по маршрутам: каждая страница — свой chunk.
- Библиотеки из `node_modules` выносят в отдельный vendor-chunk: они меняются реже кода приложения и дольше живут в кэше браузера.

**Tree shaking:**
- Работает только с ES modules (`import` / `export`): их можно разобрать статически, без запуска кода. С CommonJS (`require`) сборщик не знает, что используется.
- В Webpack включается в режиме `production`.
- Файл с побочными эффектами при импорте (полифилл, глобальный CSS) удалять нельзя. Поле `"sideEffects": false` в `package.json` говорит сборщику, что таких файлов в пакете нет.

## Пример

```tsx
// route-based splitting: each page is a separate chunk
const AboutPage = React.lazy(() => import('./pages/AboutPage'));

<Suspense fallback={<Loader />}>
  <AboutPage />
</Suspense>
```

```js
// tree shaking: import only what you use
import { debounce } from 'lodash-es';  // ✅ ESM: only debounce gets into the bundle
import _ from 'lodash';                // ❌ CommonJS: the whole library is bundled
```

**Почему так:**
1. Пользователь, открывший главную, не скачивает код страницы «О нас». Он загрузится при первом переходе, а `Suspense` покажет `Loader` на это время.
2. `lodash-es` написан на ES modules: сборщик видит, что используется только `debounce`, и не включает остальное.
3. Обычный `lodash` — CommonJS. Сборщик не может доказать, что остальной код не нужен, и включает его целиком.

> [!interview] На собесе спросят
> - **«Почему tree shaking не сработал?»** Пакет в CommonJS, режим не production, пакет не помечен `sideEffects` или импорт через namespace, который используют динамически.
> - **«Можно ли разбить на слишком много chunk'ов?»** Да. Каждый chunk — отдельный запрос, и мелкие файлы дают лишние задержки. Делят по маршрутам и тяжёлым компонентам, а не всё подряд.
> - **«Как понять, что раздувает бандл?»** Посмотреть отчёт `webpack-bundle-analyzer` или аналог для Vite.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое code splitting и как его сделать?
> - Почему tree shaking работает только с ES modules?
> - Зачем поле `sideEffects` в `package.json`?
> - Почему не стоит дробить бандл на сотни chunk'ов?
>
> Ответы — в [[Архитектура фронтенда — карточки|карточках]] (колода `frontend/arch`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 Webpack loaders и plugins\|Webpack]] | [[00 Архитектура фронтенда\|Архитектура фронтенда]] | [[09 Vite и почему он быстрый\|Vite]] |

**Подробно в справочнике:**
- [[Webpack#🔀 Code Splitting & Lazy Loading|Code Splitting & Lazy Loading]]
- [[Webpack#🌲 Tree Shaking|Tree Shaking]]
