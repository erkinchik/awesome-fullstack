---
status: 🔴 не начал
---
# React 19: Actions, use и Server Components

> [!core] Одной фразой
> React 19 (декабрь 2024) добавил Actions — async-функции внутри transition с автоматическим pending-состоянием — и хуки для форм вокруг них. Ещё он сделал стабильными Server Components и упростил API: `ref` как prop, `<Context>` как провайдер, `use()`.

## Как работает

**Action** — async-функция, запущенная внутри transition. React сам ведёт `isPending`, обрабатывает ошибки через error boundary и сбрасывает uncontrolled-поля формы после успешного action.

**Новые хуки:**
- `useActionState(fn, initial)` → `[state, formAction, isPending]`: результат последнего action, обёрнутый action и флаг выполнения;
- `useFormStatus()` (из `react-dom`) — `pending` родительской `<form>`, удобно для кнопки «Отправить»;
- `useOptimistic` — показать результат сразу, а при ошибке вернуться к настоящим данным.

**`use(promise | context)`** — читает промис (компонент приостанавливается до результата, нужен `Suspense`) или контекст. В отличие от хуков, его можно вызывать внутри `if`.

**Server Components** — компоненты, которые выполняются только на сервере: могут быть `async`, ходить в базу, а их код не попадает в бандл. Хуков и обработчиков в них нет. Интерактивные части помечают `'use client'`. Подробно — в [[03 Server и Client Components в Next.js|Server и Client Components]].

## Пример: форма на useActionState

```tsx
type State = { error: string | null };

async function updateName(
  prev: State,
  formData: FormData,
): Promise<State> {
  const error = await saveName(String(formData.get('name')));
  return { error };
}

function NameForm() {
  const [state, formAction, isPending] = useActionState(updateName, {
    error: null,
  });
  return (
    <form action={formAction}>
      <input name="name" />
      <button disabled={isPending}>
        {isPending ? 'Saving...' : 'Save'}
      </button>
      {state.error && <p>{state.error}</p>}
    </form>
  );
}
```

Нажали «Save». Рендер 1: кнопка «Saving...» и заблокирована. Рендер 2 (ответ пришёл): кнопка снова «Save», ошибка показана, если была.

**Почему так:**
1. `<form action>` вызывает `formAction` внутри transition, поэтому `isPending` стал `true` без ручного `useState`.
2. `updateName` получил прошлый state и `FormData`. Его результат стал новым `state`.
3. После успешного action React сбросил uncontrolled-поле `name`.

> [!interview] На собесе спросят
> - **«Server Components — это то же самое, что SSR?»** Нет. SSR превращает **все** компоненты в HTML для первой загрузки, а потом их код всё равно гидрируется в браузере. Server Components выполняются только на сервере, их JS не отправляется вообще, и работают они и при переходах.
> - **«Что ещё изменилось в 19?»** `ref` — обычный prop, `forwardRef` не нужен; `<Context value>` вместо `.Provider`; `<title>` и `<meta>` из компонента React поднимает в `<head>`; ref-колбэк может вернуть cleanup.
> - **«А после 19.0?»** React Compiler 1.0 (октябрь 2025) мемоизирует автоматически. В 19.2 появились `<Activity>` и `useEffectEvent`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое Action в React 19?
> - Что возвращает useActionState?
> - Чем `use()` отличается от обычных хуков?
> - Что такое Server Components и чем они отличаются от SSR?
>
> Ответы — в [[React — карточки|карточках]] (колода `frontend/react`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[14 Concurrent rendering и useTransition\|Concurrent rendering]] | [[00 React\|React]] | — |

**Подробно в справочнике:**
- [[interview-react#21. React v19 Changes 🔴|React v19 Changes]]
- [[interview-react#22. renderToStaticMarkup and renderToNodeStream — SSR 🔴|renderToStaticMarkup and renderToNodeStream — SSR]]
