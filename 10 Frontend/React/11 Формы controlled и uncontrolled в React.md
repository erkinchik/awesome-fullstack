---
status: 🔴 не начал
---
# Формы: controlled и uncontrolled

> [!core] Одной фразой
> В controlled-поле значение хранится в React state и меняется через `onChange`. В uncontrolled-поле значение хранит сам DOM, а React читает его при отправке — через `ref` или `FormData`.

## Как работает

**Controlled:**
1. `<input value={name} onChange={e => setName(e.target.value)} />`.
2. Каждое нажатие клавиши → `setName` → ререндер → React записывает в поле значение из state.
3. Можно валидировать и форматировать на лету, но каждый символ — это рендер.

**Uncontrolled:**
1. `<input name="email" defaultValue="" />` — React задаёт только начальное значение.
2. Дальше браузер сам хранит текст поля, ререндеров при вводе нет.
3. Значение читают при отправке: `new FormData(form)` или `ref.current.value`.

| | Controlled | Uncontrolled |
|---|---|---|
| Где значение | React state | DOM |
| Ререндер на ввод | да | нет |
| Валидация | на лету | при отправке |
| Когда | зависимые поля, маски, мгновенная валидация | простые формы, большие формы, `type="file"` |

## Пример: сколько рендеров при вводе

```tsx
function Controlled() {
  const [name, setName] = useState('');
  console.log('render');
  return (
    <input
      value={name}
      onChange={(e) => setName(e.target.value.toUpperCase())}
    />
  );
}

function Uncontrolled() {
  function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault();
    const data = new FormData(e.currentTarget);
    console.log(data.get('name'));
  }
  return (
    <form onSubmit={handleSubmit}>
      <input name="name" defaultValue="" />
      <button>Save</button>
    </form>
  );
}
```

Ввели `abc` в оба поля. `Controlled` отрендерился 3 раза и показывает `ABC`. `Uncontrolled` — ни одного ререндера, показывает `abc`.

**Почему так:**
1. В controlled-поле экран всегда равен state. Мы изменили state (`toUpperCase`), и поле показало изменённое значение.
2. В uncontrolled-поле React не участвует во вводе, поэтому и преобразовать текст на лету не может.
3. На этом принципе построен React Hook Form: поля по умолчанию uncontrolled, поэтому большие формы не тормозят.

> [!interview] На собесе спросят
> - **«Что будет, если задать `value` без `onChange`?»** Поле станет только для чтения: React каждый раз возвращает значение из state. React выведет предупреждение. Для начального значения нужен `defaultValue`.
> - **«Почему `<input type="file">` всегда uncontrolled?»** Браузер не даёт программно установить выбранный файл. Значение можно только прочитать.
> - **«Что нового в формах React 19?»** `<form action={fn}>`: функция получает `FormData`, pending-состояние даёт `useFormStatus` или `useActionState`, после успешного action uncontrolled-поля сбрасываются. См. [[15 React 19 Actions и Server Components|React 19]].

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем controlled-компонент отличается от uncontrolled?
> - Что будет, если задать `value` без `onChange`?
> - Почему `<input type="file">` всегда uncontrolled?
> - Когда выбрать uncontrolled-форму?
>
> Ответы — в [[React — карточки|карточках]] (колода `frontend/react`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[10 Redux и state-менеджеры\|Redux и state-менеджеры]] | [[00 React\|React]] | [[12 Error boundaries и lazy в React\|Error boundaries и lazy]] |

**Подробно в справочнике:**
- [[interview-react#8. Controlled vs Uncontrolled Components 🟢|Controlled vs Uncontrolled Components]]
