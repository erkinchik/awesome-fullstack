---
status: 🔴 не начал
---
# keyof, typeof и indexed access

> [!core] Одной фразой
> `keyof T` даёт union ключей типа, `typeof x` в позиции типа даёт тип значения, а `T['key']` достаёт тип поля. Вместе они позволяют выводить типы из кода, а не писать их второй раз.

## Как работает

- **`keyof User`** → `'id' | 'name' | 'email'`. Для индексной сигнатуры `{ [key: string]: number }` получится `string | number`: JS превращает числовые ключи в строки.
- **`typeof config`** — в позиции типа это оператор TypeScript, а не JS. Он возвращает тип переменной. Работает и для функций: `ReturnType<typeof createUser>`.
- **Indexed access `T['status']`** — тип поля. `Order['items'][number]` — тип элемента массива.
- **`as const`** — делает объект `readonly` и сохраняет литеральные значения: `port: 3000`, а не `port: number`.

Самая частая связка — `keyof typeof OBJ`: union ключей константного объекта.

## Пример

```ts
const ROUTES = {
  home: '/',
  users: '/users',
  settings: '/settings',
} as const;

type RouteName = keyof typeof ROUTES;            // 'home' | 'users' | 'settings'
type RoutePath = (typeof ROUTES)[RouteName];     // '/' | '/users' | '/settings'

function go(name: RouteName): RoutePath {
  return ROUTES[name];
}
go('users');   // OK
go('admin');   // Error: '"admin"' is not assignable to '"home" | "users" | "settings"'

interface Order {
  status: 'pending' | 'shipped';
  items: { productId: string; qty: number }[];
}
type OrderStatus = Order['status'];       // 'pending' | 'shipped'
type OrderItem = Order['items'][number];  // { productId: string; qty: number }
```

**Почему так:**
1. `typeof ROUTES` берёт тип объекта, `keyof` — его ключи. Добавил маршрут в объект — тип обновился сам.
2. Без `as const` значения были бы `string`, и `RoutePath` превратился бы в обычный `string`.
3. `[number]` — индекс «любой элемент массива». Так достают тип элемента, не объявляя его отдельно.

> [!interview] На собесе спросят
> - **«Чем `typeof` в типе отличается от `typeof` в JS?»** JS-оператор в рантайме возвращает строку `'object'`. В позиции типа он возвращает полный статический тип значения.
> - **«Почему `keyof { [k: string]: number }` — это `string | number`?»** В JS `obj[1]` и `obj['1']` — одно и то же, поэтому числовые ключи тоже допустимы.
> - **«Что делает `as const`?»** Делает поля `readonly` и сужает значения до литералов. Массив превращается в `readonly` кортеж.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что вернёт `keyof` для интерфейса и для индексной сигнатуры?
> - Как получить union значений константного объекта?
> - Зачем `as const`, когда выводишь тип из объекта?
> - Как достать тип элемента массива из поля интерфейса?
>
> Ответы — в [[TypeScript — карточки|карточках]] (колода `typescript`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Generics в TypeScript\|Generics]] | [[00 TypeScript\|TypeScript]] | [[08 Utility types в TypeScript\|Utility types]] |

**Подробно в справочнике:**
- [[typescript#Q11 — keyof and typeof Operators|Q11 — keyof and typeof Operators]]
- [[interview-typescript#keyof and typeof 🟡|keyof and typeof]]
