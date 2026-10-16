---
status: 🔴 не начал
---
# Concurrent rendering и useTransition

> [!core] Одной фразой
> С React 18 рендер можно прерывать. Срочные обновления (ввод текста, клик) применяются сразу, а несрочные, помеченные через `startTransition`, рендерятся в фоне и отбрасываются, если пришло более новое обновление.

## Как работает

- До React 18 рендер был **синхронным**: начался — идёт до конца, и ввод в это время «замерзает».
- Fiber разбивает рендер на маленькие куски. Между кусками React проверяет, не пришло ли что-то срочное.
- **Срочное** обновление — обычный `setState` в обработчике. **Несрочное** (transition) — `setState` внутри `startTransition`.
- Если во время фонового рендера пришло новое обновление, React бросает незаконченную работу и начинает с актуальными данными.
- Это **не многопоточность**: JavaScript по-прежнему в одном потоке, просто React умеет уступать его.
- Включается через `createRoot` (появился в React 18); старый `ReactDOM.render` работал в синхронном режиме.

**Два инструмента:**
- `useTransition` — когда ты сам вызываешь `setState`: оборачиваешь его в `startTransition`, получаешь `isPending`.
- `useDeferredValue` — когда значение пришло извне (prop): React даёт его «отстающую» копию для тяжёлой части.

## Пример: поиск по большому списку

```tsx
const SlowList = memo(function SlowList({
  filter,
}: {
  filter: string;
}) {
  return (
    <ul>
      {filterItems(filter).map((i) => (
        <li key={i.id}>{i.name}</li>
      ))}
    </ul>
  );
});

function SearchPage() {
  const [query, setQuery] = useState('');
  const [filter, setFilter] = useState('');
  const [isPending, startTransition] = useTransition();

  function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
    setQuery(e.target.value); // urgent: the input updates right away
    startTransition(() => setFilter(e.target.value)); // can be interrupted
  }

  return (
    <>
      <input value={query} onChange={handleChange} />
      {isPending && <Spinner />}
      <SlowList filter={filter} />
    </>
  );
}
```

Быстро ввели `abc`. Поле показывает каждый символ без задержки. `SlowList` в итоге отрендерится с `abc`, а рендеры для `a` и `ab` могут быть прерваны и выброшены.

**Почему так:**
1. `setQuery` срочный — поле обновляется сразу. `SlowList` под `memo` и при срочном рендере не трогается: `filter` пока прежний.
2. `setFilter` в transition — React начинает фоновый рендер списка и уступает поток вводу.
3. Новый символ прерывает незаконченный фоновый рендер. Пока он идёт, `isPending === true`.

> [!interview] На собесе спросят
> - **«Чем transition отличается от debounce?»** Debounce ждёт фиксированное время даже на быстром устройстве. Transition начинает работу сразу и прерывает её, только если пришло что-то новее.
> - **«Зачем `startTransition` при навигации с `Suspense`?»** Без него React заменит уже показанную страницу на fallback. С ним старый экран остаётся, пока новый не готов.
> - **«Можно ли управлять полем ввода через transition?»** Нет: значение input должно обновляться срочно, иначе ввод станет рваным.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что значит «concurrent rendering» в React 18?
> - Что делает `startTransition` и что возвращает `isPending`?
> - Чем useTransition отличается от useDeferredValue?
> - Чем transition отличается от debounce?
>
> Ответы — в [[React — карточки|карточках]] (колода `frontend/react`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[13 Лишние ререндеры и производительность React\|Производительность]] | [[00 React\|React]] | [[15 React 19 Actions и Server Components\|React 19]] |

**Подробно в справочнике:**
- [[interview-react#useTransition|useTransition]]
- [[interview-react#Fiber Reconciler|Fiber Reconciler]]
