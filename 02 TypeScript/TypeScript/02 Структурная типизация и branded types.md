---
status: 🔴 не начал
---
# Структурная типизация и branded types

> [!core] Одной фразой
> TypeScript сравнивает типы по форме, а не по имени: если у значения есть все нужные поля, оно подходит. Branded types искусственно делают одинаковые по форме типы несовместимыми.

## Как работает

**Структурная типизация** (утиная): тип A можно передать туда, где ждут B, если в A есть все поля B. Лишние поля не мешают. Имя типа и `extends` значения не имеют.

**Номинальная типизация** (Java, C#): `Customer` не станет `User`, пока явно не объявит `extends User`.

**Исключение — проверка лишних полей.** Если передать объектный литерал прямо в функцию, TypeScript ругается на неизвестные ключи: скорее всего, это опечатка. Если сначала положить литерал в переменную, проверки нет.

**Проблема:** `UserId` и `OrderId` — оба просто `string`. Компилятор не заметит, что ты передал id заказа вместо id пользователя.

**Решение — brand:** добавляем к типу фиктивное поле `__brand`. В рантайме его нет, значение остаётся обычной строкой. Но для компилятора `UserId` и `OrderId` теперь разные типы.

## Пример

```ts
interface User { name: string; email: string }
function sendWelcome(u: User) {}

const c = { name: 'Bob', email: 'b@b.com', orders: [] };
sendWelcome(c); // OK: c has every field User needs
sendWelcome({ name: 'Bob', email: 'b@b.com', orders: [] });
// Error: Object literal may only specify known properties, and 'orders' does not exist in type 'User'

type UserId = string & { readonly __brand: 'UserId' };
type OrderId = string & { readonly __brand: 'OrderId' };
const toUserId = (s: string) => s as UserId; // the only place with a cast

function getUser(id: UserId) {}
getUser(toUserId('u_1'));      // OK
getUser('u_1');                // Error: 'string' is not assignable to 'UserId'
getUser('o_9' as OrderId);     // Error: '"OrderId"' is not assignable to '"UserId"'
```

**Почему так:**
1. `c` — переменная, поэтому лишнее поле `orders` разрешено структурной типизацией.
2. Свежий литерал проверяется строже: лишний ключ, скорее всего, ошибка.
3. Обычная строка не содержит `__brand`, поэтому не подходит под `UserId`.
4. У `OrderId` поле `__brand` другого литерального типа — типы несовместимы.
5. Каст `as UserId` живёт в одной функции. В реальном коде там же проверяют формат значения.

> [!interview] На собесе спросят
> - **«TypeScript номинальный или структурный?»** Структурный: совместимость решает набор полей, а не имя типа.
> - **«Сколько стоит brand в рантайме?»** Ничего. Типы стираются при компиляции, остаётся обычная строка.
> - **«Где brand полезен?»** Id разных сущностей, проверенные строки (`Email`, `SafeHtml`), единицы измерения (`Meters` и `Feet`).

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем структурная типизация отличается от номинальной?
> - Почему литерал с лишним полем — ошибка, а та же переменная — нет?
> - Что такое branded type и как его сделать?
> - Какую проблему решают branded types?
>
> Ответы — в [[TypeScript — карточки|карточках]] (колода `typescript`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 Type и interface в TypeScript\|Type и interface]] | [[00 TypeScript\|TypeScript]] | [[03 any, unknown и never\|any, unknown, never]] |

**Подробно в справочнике:**
- [[typescript#Q16 — Structural vs Nominal Typing and Branded Types|Q16 — Structural vs Nominal Typing and Branded Types]]
