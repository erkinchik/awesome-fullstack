---
status: 🔴 не начал
---
# Redux и state-менеджеры

> [!core] Одной фразой
> State-менеджер хранит общее состояние вне дерева компонентов. Компонент подписывается на свой кусок через селектор и перерендеривается, только когда этот кусок изменился. В Redux всё состояние лежит в одном store и меняется только через `dispatch(action)` → reducer.

## Как работает

Поток данных в Redux всегда в одну сторону:
1. Пользователь кликнул → `dispatch({ type: 'cart/itemAdded', payload })`.
2. **Reducer** — чистая функция `(state, action) => newState` — возвращает новое состояние.
3. Store уведомляет подписчиков.
4. `useSelector` в каждом компоненте заново вызывает свой селектор и сравнивает результат со старым через `===`. Изменился — ререндер.

Три принципа: одно хранилище; состояние только для чтения; изменения только через чистые reducer'ы. Отсюда предсказуемость и time-travel в Redux DevTools.

**Redux Toolkit (RTK)** — современный способ писать Redux: `createSlice` собирает actions и reducer вместе, Immer позволяет писать «мутирующий» код, `configureStore` сам подключает DevTools и thunk. **Zustand** — более лёгкая альтернатива: store — это хук, подписка тоже через селектор.

## Пример: селектор, который возвращает новый массив

```tsx
const cartSlice = createSlice({
  name: 'cart',
  initialState: { items: [] as CartItem[], coupon: '' },
  reducers: {
    itemAdded(state, action: PayloadAction<CartItem>) {
      // Immer turns this into an immutable update
      state.items.push(action.payload);
    },
    couponSet(state, action: PayloadAction<string>) {
      state.coupon = action.payload;
    },
  },
});

function CartBadge() {
  const count = useSelector((s: RootState) => s.cart.items.length);
  return <span>{count}</span>;
}

function ExpensiveItems() {
  const items = useSelector((s: RootState) =>
    s.cart.items.filter((i) => i.price > 100),
  );
  return <List items={items} />;
}
```

Вызвали `dispatch(couponSet('SALE'))`. `CartBadge` не перерендерился, `ExpensiveItems` — перерендерился.

**Почему так:**
1. Купон не связан с товарами, но `useSelector` перезапускает селекторы при **любом** изменении store.
2. `CartBadge` получил то же число — `===` вернул `true`, ререндера нет.
3. `filter` каждый раз создаёт новый массив — `===` вернул `false`, ререндер.
4. Исправление — мемоизированный селектор `createSelector`: он пересчитывает результат, только когда изменился `s.cart.items`.

> [!interview] На собесе спросят
> - **«Почему reducer должен быть чистым?»** Одинаковые входные данные — одинаковый результат: тогда работает time-travel, тесты простые, а сравнение по ссылке находит изменения. Запросы и случайные значения — в thunk или middleware.
> - **«Redux, Context или локальный state?»** По умолчанию — локальный state. Context — для редких глобальных значений. State-менеджер — когда много компонентов часто читают и меняют общие данные.
> - **«Где хранить данные с сервера?»** В отдельном слое для серверного состояния: RTK Query или React Query. Они кэшируют, повторно запрашивают и убирают дубли запросов.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Опиши поток данных в Redux.
> - Почему reducer должен быть чистой функцией?
> - Почему селектор с `filter` вызывает лишние ререндеры и как это исправить?
> - Когда state-менеджер не нужен?
>
> Ответы — в [[React — карточки|карточках]] (колода `frontend/react`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[09 Context в React\|Context]] | [[00 React\|React]] | [[11 Формы controlled и uncontrolled в React\|Формы]] |

**Подробно в справочнике:**
- [[interview-react#25. Redux Flow 🟡|Redux Flow]]
- [[interview-react#24. State Manager Pros and Cons 🟡|State Manager Pros and Cons]]
- [[interview-react#28. Reducers 🟡|Reducers]]
- [[interview-react#29. Selectors 🟢|Selectors]]
- [[interview-react#26. Flux Pattern 🟡|Flux Pattern]]
