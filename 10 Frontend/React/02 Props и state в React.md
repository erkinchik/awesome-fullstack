---
status: 🔴 не начал
---
# Props и state в React

> [!core] Одной фразой
> Props — входные данные, которые компонент получает от родителя и не может менять. State — собственная память компонента между рендерами; её меняют через setter, и это запускает новый рендер.

## Как работает

- **Props** идут сверху вниз. Ребёнок не меняет props, а просит родителя: родитель передаёт колбэк `onChange`, ребёнок его вызывает.
- **State** принадлежит конкретному экземпляру компонента. Два `<Counter />` на странице — два независимых счётчика.
- **Компонент перерендеривается, когда:**
  1. изменился его state;
  2. перерендерился родитель (даже если props те же);
  3. изменился context, который он читает.
- Новое значение state React сравнивает со старым через `Object.is`. Если это тот же объект, рендера не будет.

**Правило:** не копируй props в state. Если значение можно вычислить из props — вычисляй во время рендера.

## Пример: state не следует за prop

```tsx
function Counter({ initial }: { initial: number }) {
  // read only on the first render
  const [count, setCount] = useState(initial);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}

function Parent() {
  const [start, setStart] = useState(10);
  return (
    <>
      <Counter initial={start} />
      <button onClick={() => setStart(100)}>Reset to 100</button>
    </>
  );
}
```

Нажали на счётчик дважды — видим `12`. Нажали «Reset to 100» — **по-прежнему `12`**.

**Почему так:**
1. `useState(initial)` берёт начальное значение только при монтировании. Дальше state живёт сам по себе.
2. Клик по Reset перерендерил `Parent` и `Counter` с `initial={100}`, но React вернул уже сохранённый state `12`.
3. Как исправить: поднять state в `Parent` (один источник данных) или сбросить счётчик через `key`: `<Counter key={start} initial={start} />`. Новый `key` — новый экземпляр с новым state.

> [!interview] На собесе спросят
> - **«`user.name = 'x'; setUser(user)` — будет ререндер?»** Нет. Ссылка на объект та же, `Object.is` вернёт `true`, и React пропустит обновление. Нужно создать новый объект: `setUser({ ...user, name: 'x' })`.
> - **«Где хранить state, который нужен двум соседям?»** В ближайшем общем родителе (lifting state up) и передавать вниз через props.
> - **«Перерендерится ли ребёнок, если props не поменялись?»** Да, если перерендерился родитель. Пропустить рендер можно через `memo`, см. [[07 useMemo useCallback и memo|memo]].

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем props отличаются от state?
> - Когда компонент перерендеривается?
> - Почему изменение prop `initial` не сбросило state у `Counter`?
> - Почему `user.name = 'x'; setUser(user)` не вызывает ререндер?
>
> Ответы — в [[React — карточки|карточках]] (колода `frontend/react`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 JSX и компоненты в React\|JSX и компоненты]] | [[00 React\|React]] | [[03 Reconciliation и key в React\|Reconciliation и key]] |

**Подробно в справочнике:**
- [[interview-react#6. useRef vs useState 🟡|useRef vs useState]]
- [[interview-react#Lifecycle Diagram — Hooks vs Class Components|Lifecycle Diagram — Hooks vs Class Components]]
