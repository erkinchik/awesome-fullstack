---
status: 🔴 не начал
---
# useState и batching

> [!core] Одной фразой
> `setState` не меняет переменную сразу: он ставит обновление в очередь и планирует новый рендер. Все обновления из одного обработчика React объединяет в один рендер — это batching.

## Как работает

- **State — снимок.** Внутри одного рендера `count` — обычная константа. После `setCount(5)` переменная `count` в этом обработчике не изменится, новое значение придёт в следующем рендере.
- **Очередь обновлений.** `setCount(5)` кладёт в очередь «заменить на 5». `setCount(c => c + 1)` кладёт «взять последнее значение из очереди и прибавить 1».
- **Batching.** React дожидается конца обработчика, применяет всю очередь и рендерит **один раз**.
- **React 18:** batching работает везде — в промисах, `setTimeout`, нативных событиях. В React 17 — только внутри React-обработчиков. Отключить можно через `flushSync`, но это нужно редко.
- **Ленивая инициализация:** `useState(() => readFromStorage())` вызовет функцию только при первом рендере. `useState(readFromStorage())` вызывал бы её на каждом.

## Пример: сколько будет после клика

```tsx
function Counter() {
  const [count, setCount] = useState(0);
  console.log('render', count);

  function handleClick() {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
    console.log('after set', count);
  }

  return <button onClick={handleClick}>{count}</button>;
}
// click → "after set 0", then "render 1"
```

**Почему так:**
1. Во всех трёх вызовах `count` равен `0` — это значение из текущего рендера. Три раза в очередь ушло «заменить на 1».
2. `console.log` после set печатает `0`: переменная не изменилась.
3. После обработчика React применил очередь и сделал **один** рендер со значением `1`.
4. С `setCount(c => c + 1)` три раза результат будет `3`: каждый updater получает значение после предыдущего. Рендер всё равно один.

> [!interview] На собесе спросят
> - **«Почему в консоли каждый рендер виден дважды?»** В dev-режиме `StrictMode` специально вызывает компонент два раза, чтобы найти нечистый код. В production такого нет.
> - **«Когда state лучше вынести в `useReducer`?»** Когда полей много и они меняются вместе по правилам: логика переходов собирается в одной чистой функции-reducer.
> - **«Будет ли ререндер, если `setCount(0)` при `count === 0`?»** Нет, React сравнит через `Object.is` и пропустит обновление.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Почему после трёх `setCount(count + 1)` подряд счётчик равен 1?
> - Что такое batching и что изменилось в React 18?
> - Когда нужна функция-updater `setCount(c => c + 1)`?
> - Зачем передавать в `useState` функцию, а не значение?
>
> Ответы — в [[React — карточки|карточках]] (колода `frontend/react`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 Reconciliation и key в React\|Reconciliation и key]] | [[00 React\|React]] | [[05 useEffect в React\|useEffect]] |

**Подробно в справочнике:**
- [[interview-react#React Hooks Reference Table|React Hooks Reference Table]]
- [[interview-react#useReducer|useReducer]]
- [[interview-react#15. useCallback 🟡|useCallback]] — про updater-функции

**Связанные темы:**
- [[04 Замыкания в JavaScript|Замыкания в JavaScript]]
