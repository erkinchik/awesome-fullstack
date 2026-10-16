---
status: 🔴 не начал
---
# JSX и компоненты в React

> [!core] Одной фразой
> Компонент — это функция, которая получает props и возвращает описание интерфейса. JSX — удобная запись этого описания: компилятор превращает её в вызовы функций, которые создают обычные JavaScript-объекты.

## Как работает

1. Ты пишешь `<h1 className="title">Hello</h1>`.
2. Компилятор (Babel, TypeScript, SWC) превращает это в `_jsx('h1', { className: 'title', children: 'Hello' })`. С React 17 `import React` для этого не нужен.
3. Вызов возвращает **React-элемент** — объект `{ type: 'h1', props: {...} }`. Это не DOM-узел, а только описание.
4. React сравнивает описание с прошлым и меняет реальный DOM.

**Элемент и компонент — разные вещи.** Компонент — функция (`Greeting`). Элемент — объект, который получается из `<Greeting />`.

**Правила JSX:** один корневой элемент или Fragment `<>...</>`; все теги закрыты; атрибуты в camelCase (`className`, `onClick`); любое выражение — в `{}`; имя компонента с большой буквы, иначе React примет его за HTML-тег.

## Пример: что окажется на экране

```tsx
function Greeting({ name }: { name: string }) {
  return <h1 className="title">Hello, {name}!</h1>;
}

function App() {
  const items: string[] = [];
  return (
    <>
      <Greeting name="Erkin" />
      {items.length && <p>{items.length} items</p>}
      {items.length > 0 && <p>List</p>}
    </>
  );
}
// DOM: <h1 class="title">Hello, Erkin!</h1>0
```

**Почему так:**
1. `<Greeting name="Erkin" />` — вызов функции с props `{ name: 'Erkin' }`, она вернула `<h1>`.
2. `items.length && ...` при пустом массиве возвращает `0`, а не `false`. React не рисует `false`, `null` и `undefined`, но **число `0` рисует** — на экране появится «0».
3. `items.length > 0 && ...` даёт `false`, и React ничего не выводит. Так и нужно писать условия.
4. Fragment `<>` не создаёт лишний DOM-узел, поэтому в DOM нет обёртки.

> [!interview] На собесе спросят
> - **«Можно ли писать React без JSX?»** Да, через `createElement('h1', props, children)`. JSX — только синтаксис поверх этих вызовов.
> - **«Почему компонент должен быть чистым?»** React может вызвать его несколько раз (в Strict Mode — специально дважды) и рассчитывает на одинаковый результат. Побочные эффекты — в обработчиках и `useEffect`.
> - **«Зачем `React.Fragment` с `key`?»** Короткая запись `<>` не принимает `key`. В списке, где каждый элемент — несколько тегов, пишут `<Fragment key={id}>`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Во что компилируется JSX?
> - Чем React-элемент отличается от компонента?
> - Почему имя компонента пишут с большой буквы?
> - Почему `{items.length && <List />}` может вывести на экран `0`?
>
> Ответы — в [[React — карточки|карточках]] (колода `frontend/react`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| — | [[00 React\|React]] | [[02 Props и state в React\|Props и state]] |

**Подробно в справочнике:**
- [[interview-react#13. JSX 🟡|JSX]]
- [[interview-react#18. React.Fragment 🟢|React.Fragment]]
- [[interview-react#9. Virtual DOM 🔴|Virtual DOM]]
