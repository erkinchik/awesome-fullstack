---
status: 🔴 не начал
---
# useMemo, useCallback и React.memo

> [!core] Одной фразой
> `memo` пропускает рендер компонента, если его props не изменились. `useMemo` и `useCallback` сохраняют одну и ту же ссылку на объект или функцию между рендерами — без них `memo` бесполезен для таких props.

## Как работает

- **`memo(Component)`** перед рендером сравнивает каждый prop со старым через `Object.is`. Все равны — рендер пропускается.
- Числа и строки сравниваются по значению. Объекты, массивы и функции — **по ссылке**, а при каждом рендере родителя создаются новые: `Object.is({}, {})` даёт `false`.
- **`useMemo(() => compute(a), [a])`** — сохраняет **результат** и пересчитывает его, только когда изменилась зависимость.
- **`useCallback(fn, [a])`** — сохраняет **саму функцию**. Это то же, что `useMemo(() => fn, [a])`.

**Когда помогает:** дорогой компонент или большой список под `memo`; объект или функция в зависимостях `useEffect`; действительно тяжёлое вычисление. **Когда не нужно:** дешёвые компоненты, props без `memo`-получателя. Мемоизация тоже стоит памяти и сравнений.

## Пример: memo без стабильной функции

```tsx
const Child = memo(function Child({
  onClick,
}: {
  onClick: () => void;
}) {
  console.log('Child render');
  return <button onClick={onClick}>Child</button>;
});

function Parent() {
  const [count, setCount] = useState(0);
  // new function on every render
  const handleClick = () => console.log('clicked');
  // const handleClick = useCallback(() => console.log('clicked'), []);
  return (
    <>
      <button onClick={() => setCount(count + 1)}>{count}</button>
      <Child onClick={handleClick} />
    </>
  );
}
```

Нажали на счётчик три раза. Без `useCallback` — три лишних «Child render». С `useCallback` — ни одного.

**Почему так:**
1. Каждый рендер `Parent` создаёт новую функцию `handleClick`.
2. `memo` сравнивает `onClick` по ссылке, видит новую функцию и рендерит `Child`.
3. `useCallback` с `[]` возвращает одну и ту же функцию, сравнение проходит, рендер пропускается.

> [!interview] На собесе спросят
> - **«`memo`-компонент всё равно перерендерился. Почему?»** `memo` проверяет только props. Изменение его собственного state или context, который он читает, вызовет рендер.
> - **«Как уменьшить зависимости `useCallback`?»** Использовать updater: `setTodos(prev => [...prev, item])` вместо `[...todos, item]`, тогда `todos` не нужен в зависимостях.
> - **«Своя функция сравнения в `memo` — в чём риск?»** Если забыть сравнить какой-то prop (часто колбэк), компонент не обновится и будет вызывать устаревший обработчик.
> - **«Нужны ли эти хуки с React Compiler?»** React Compiler (стабильный с октября 2025) расставляет мемоизацию автоматически при сборке, и ручные `useMemo`/`useCallback` нужны намного реже.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Почему `memo` не помогает, если передать в компонент стрелочную функцию?
> - Чем useMemo отличается от useCallback?
> - Когда memo-компонент всё равно перерендерится?
> - Когда useMemo и useCallback не нужны?
>
> Ответы — в [[React — карточки|карточках]] (колода `frontend/react`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 useRef в React\|useRef]] | [[00 React\|React]] | [[08 Правила хуков и кастомные хуки\|Правила хуков]] |

**Подробно в справочнике:**
- [[interview-react#14. useMemo 🟡|useMemo]]
- [[interview-react#15. useCallback 🟡|useCallback]]
- [[interview-react#16. memo() 🔴|memo()]]
- [[interview-react#React Compiler (Experimental → Stable Prep)|React Compiler]]
