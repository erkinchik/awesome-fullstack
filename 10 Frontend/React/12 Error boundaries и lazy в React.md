---
status: 🔴 не начал
---
# Error boundaries, lazy и Suspense

> [!core] Одной фразой
> Error boundary — классовый компонент, который ловит ошибки рендера в дочернем дереве и показывает запасной интерфейс вместо белого экрана. `Suspense` показывает fallback, пока потомок чего-то ждёт, например загрузки кода через `lazy`.

## Как работает

**Error boundary:**
- `static getDerivedStateFromError(error)` — переключает state, чтобы отрисовать fallback;
- `componentDidCatch(error, info)` — место для логирования (Sentry и т. п.);
- ловит ошибки при рендере, в методах жизненного цикла и в эффектах **потомков**.

**Не ловит:** ошибки в обработчиках событий, в асинхронном коде (`setTimeout`, промисы вне рендера), при SSR и в самом boundary. Исключение: ошибку из функции в `startTransition` boundary поймает.

**`lazy` + `Suspense`:**
1. `lazy(() => import('./Settings'))` — код компонента уходит в отдельный chunk.
2. При первом рендере chunk ещё не загружен, компонент «приостанавливается».
3. Ближайший `<Suspense>` выше по дереву показывает `fallback`, пока chunk не загрузится.

## Пример: что увидит пользователь

```tsx
const Settings = lazy(() => import('./Settings'));

type Props = { fallback: ReactNode; children: ReactNode };

class ErrorBoundary extends Component<Props, { hasError: boolean }> {
  state = { hasError: false };
  static getDerivedStateFromError() {
    return { hasError: true };
  }
  componentDidCatch(error: Error, info: ErrorInfo) {
    logError(error, info.componentStack);
  }
  render() {
    return this.state.hasError
      ? this.props.fallback
      : this.props.children;
  }
}

function App() {
  return (
    <ErrorBoundary fallback={<p>Something went wrong</p>}>
      <Suspense fallback={<Spinner />}>
        <Settings />
      </Suspense>
    </ErrorBoundary>
  );
}
```

**Почему так:**
1. Сначала `Spinner`: chunk `Settings` грузится по сети.
2. Chunk загрузился — рендерится `Settings`.
3. Chunk не загрузился (после деплоя изменились хэши файлов) — `import()` отклоняется, ошибка всплывает до boundary, и пользователь видит «Something went wrong», а не пустую страницу.
4. Если упадёт `onClick` внутри `Settings`, boundary ничего не поймает — такие ошибки обрабатывают `try/catch` в самом обработчике.

> [!interview] На собесе спросят
> - **«Можно написать error boundary на хуках?»** Нет, даже в React 19 хука для этого нет: нужны методы класса. Обычно берут готовую библиотеку `react-error-boundary`.
> - **«Где ставить boundary?»** Вокруг независимых частей страницы (виджет, раздел), чтобы падение одной не роняло всё приложение. Плюс один на корне.
> - **«`lazy` для именованного экспорта?»** `lazy` ждёт модуль с `default`: `lazy(() => import('./charts').then(m => ({ default: m.BarChart })))`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие ошибки ловит error boundary, а какие нет?
> - Почему error boundary нельзя написать на хуках?
> - Как работают `lazy` и `Suspense`?
> - Зачем оборачивать lazy-компонент в error boundary?
>
> Ответы — в [[React — карточки|карточках]] (колода `frontend/react`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[11 Формы controlled и uncontrolled в React\|Формы]] | [[00 React\|React]] | [[13 Лишние ререндеры и производительность React\|Производительность]] |

**Подробно в справочнике:**
- [[interview-react#5. Class Component Lifecycle 🟡|Class Component Lifecycle]]
- [[interview-react#11. Lazy Loading 🟡|Lazy Loading]]
