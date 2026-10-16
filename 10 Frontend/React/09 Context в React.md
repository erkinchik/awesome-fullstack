---
status: 🔴 не начал
---
# Context и цена ререндеров

> [!core] Одной фразой
> Context передаёт значение вниз по дереву без prop drilling. Цена: когда меняется `value`, перерендериваются все компоненты, которые читают этот контекст, и `memo` их не спасает.

## Как работает

1. `createContext(defaultValue)` создаёт контекст.
2. Провайдер кладёт значение: `<ThemeContext value={theme}>` (в React 19 можно так; раньше — `<ThemeContext.Provider>`).
3. Любой потомок читает его через `useContext(ThemeContext)`.
4. React сравнивает новое `value` со старым через `Object.is`. Если отличается — рендерит **всех** потребителей этого контекста.

**Prop drilling** — передача prop через несколько компонентов, которым он не нужен, только чтобы донести его до глубокого потомка. Context эту проблему решает. Но это **способ передачи**, а не state-менеджер: подписаться на часть значения нельзя.

## Пример: один большой контекст

```tsx
const AppContext = createContext<{ user: User; theme: Theme } | null>(
  null,
);

function AppProvider({ children }: { children: React.ReactNode }) {
  const [user] = useState(initialUser);
  const [theme, setTheme] = useState<Theme>('light');
  // a new object on every render of AppProvider
  return <AppContext value={{ user, theme }}>{children}</AppContext>;
}

const Avatar = memo(function Avatar() {
  const ctx = useContext(AppContext);
  console.log('Avatar render');
  return <img src={ctx?.user.avatarUrl} alt="" />;
});
```

Пользователь переключил тему. `Avatar` перерендерился, хотя тему он не использует.

**Почему так:**
1. `setTheme` перерендерил провайдер, и `value` стал новым объектом.
2. React рендерит всех, кто читает `AppContext`, — у потребителя нельзя выбрать «только `user`».
3. `memo` проверяет props, а контекст обходит эту проверку.
4. Исправления: разделить на `UserContext` и `ThemeContext`; обернуть `value` в `useMemo`, чтобы новый объект появлялся только при реальном изменении; для частых обновлений взять state-менеджер с селекторами.

> [!interview] На собесе спросят
> - **«Перерендерятся ли все дети провайдера?»** Нет, только потребители контекста. Дети, переданные через `children`, — это элементы, созданные выше, и сами по себе не рендерятся заново.
> - **«Context или Redux/Zustand?»** Context — для редко меняющихся глобальных значений: тема, язык, текущий пользователь. Для частых обновлений — state-менеджер, где компонент подписан на свой кусок.
> - **«Зачем хук `useTheme()` с проверкой на `null`?»** Чтобы получить понятную ошибку, если компонент случайно используют вне провайдера, и не проверять `null` в каждом месте.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какую проблему решает Context?
> - Какие компоненты перерендерятся при изменении value контекста?
> - Как уменьшить лишние ререндеры от контекста?
> - Когда Context не подходит и лучше взять state-менеджер?
>
> Ответы — в [[React — карточки|карточках]] (колода `frontend/react`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 Правила хуков и кастомные хуки\|Правила хуков]] | [[00 React\|React]] | [[10 Redux и state-менеджеры\|Redux и state-менеджеры]] |

**Подробно в справочнике:**
- [[interview-react#19. useContext and Prop Drilling 🟡|useContext and Prop Drilling]]
