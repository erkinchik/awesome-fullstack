---
status: 🔴 не начал
---
# Utility types в TypeScript

> [!core] Одной фразой
> Utility types — встроенные generic-типы, которые строят новый тип из существующего. Так DTO и производные типы выводятся из одной сущности, а не дублируются руками.

## Как работает

**Меняют поля объекта:**
- `Partial<T>` — все поля необязательные (payload для PATCH);
- `Required<T>` — все поля обязательные;
- `Readonly<T>` — все поля только для чтения;
- `Pick<T, 'a' | 'b'>` — оставить указанные ключи;
- `Omit<T, 'a'>` — убрать указанные ключи;
- `Record<K, V>` — объект с ключами `K` и значениями `V`.

**Работают с union:**
- `Exclude<U, X>` — убрать члены union;
- `Extract<U, X>` — оставить только совместимые с `X`;
- `NonNullable<T>` — убрать `null` и `undefined`.

**Достают типы из функций:**
- `ReturnType<typeof fn>`, `Parameters<typeof fn>`;
- `Awaited<T>` — развернуть `Promise`.

Внутри они написаны на [[09 Mapped и template literal types|mapped]] и [[10 Conditional types и infer|conditional types]].

## Пример: DTO из одной сущности

```ts
interface User {
  id: number;
  email: string;
  name: string;
  role: 'admin' | 'user' | 'guest';
}

type CreateUserDto = Omit<User, 'id'>;                // email, name, role
type UpdateUserDto = Partial<CreateUserDto>;          // all optional
type UserPreview = Pick<User, 'id' | 'name'>;         // { id: number; name: string }
type Permissions = Record<User['role'], string[]>;    // admin, user, guest keys
type StaffRole = Exclude<User['role'], 'guest'>;      // 'admin' | 'user'

async function fetchUser(id: number): Promise<User> {
  return { id, email: 'a@b.com', name: 'A', role: 'user' };
}
type FetchArgs = Parameters<typeof fetchUser>;               // [id: number]
type Loaded = Awaited<ReturnType<typeof fetchUser>>;         // User
```

**Почему так:**
1. Добавил поле в `User` — оно само появилось во всех DTO. Одно место правды.
2. `Record` с union-ключами требует указать все роли. Забытая роль — ошибка компиляции.
3. `ReturnType` асинхронной функции — это `Promise<User>`, поэтому нужен ещё `Awaited`.

> [!interview] На собесе спросят
> - **«Чем `Omit` отличается от `Exclude`?»** `Omit` убирает ключи из объектного типа. `Exclude` убирает члены из union.
> - **«`Readonly` защищает в рантайме?»** Нет, только при компиляции. Для рантайма нужен `Object.freeze`, и `Readonly` неглубокий: вложенные объекты остаются изменяемыми.
> - **«Как написать `Partial` самому?»** `type MyPartial<T> = { [K in keyof T]?: T[K] }` — это mapped type.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие utility types ты используешь для DTO создания и обновления?
> - Чем `Omit` отличается от `Exclude`?
> - Как получить тип, который возвращает async-функция?
> - Защищает ли `Readonly<T>` объект в рантайме?
>
> Ответы — в [[TypeScript — карточки|карточках]] (колода `typescript`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 keyof, typeof и indexed access\|keyof и typeof]] | [[00 TypeScript\|TypeScript]] | [[09 Mapped и template literal types\|Mapped types]] |

**Подробно в справочнике:**
- [[typescript#Q6 — Utility Types|Q6 — Utility Types]]
- [[interview-typescript#Utility Types (Partial, Required, Pick, Omit, Record, etc.) 🟡|Utility Types]]
