---
status: 🔴 не начал
---
# Strict mode в tsconfig

> [!core] Одной фразой
> `"strict": true` включает набор строгих проверок разом. Главные из них: `null` и `undefined` больше нельзя молча передать куда угодно, и неявный `any` запрещён.

## Как работает

Что включает `strict`:

| Флаг | Что проверяет |
|---|---|
| `strictNullChecks` | `null` и `undefined` — отдельные типы, их нужно явно разрешать: `string \| null` |
| `noImplicitAny` | ошибка, если тип не указан и выводится как `any` |
| `strictFunctionTypes` | строгая проверка типов параметров функций |
| `strictPropertyInitialization` | поле класса нужно инициализировать в конструкторе |
| `strictBindCallApply` | правильные типы для `bind`, `call`, `apply` |
| `noImplicitThis` | ошибка, если у `this` неявный тип `any` |
| `useUnknownInCatchVariables` | ошибка в `catch` имеет тип `unknown` (TS 4.4+) |
| `alwaysStrict` | `"use strict"` в каждом файле |

Новые флаги, которые TypeScript добавляет в группу `strict`, включаются автоматически при обновлении.

Не входят в `strict`, но полезны: `noUncheckedIndexedAccess` (`arr[i]` имеет тип `T | undefined`), `exactOptionalPropertyTypes`.

## Пример

```ts
function findUser(id: number): { name: string } | undefined {
  return id === 1 ? { name: 'Alice' } : undefined;
}

const user = findUser(2);
console.log(user.name);   // Error: 'user' is possibly 'undefined'
console.log(user?.name);  // OK

function process(data) {} // Error: Parameter 'data' implicitly has an 'any' type

class Service {
  private repo: string;   // Error: Property 'repo' has no initializer
}
```

**Почему так:**
1. Без `strictNullChecks` первый вызов компилируется и падает в рантайме с `Cannot read properties of undefined`.
2. `noImplicitAny` не даёт тихо потерять типизацию у параметров.
3. `strictPropertyInitialization` ловит поля, которые никто не заполнил. Если их заполняет фреймворк, пишут `repo!: string` с комментарием почему.

> [!interview] На собесе спросят
> - **«Какой флаг самый важный?»** `strictNullChecks`: он ловит больше всего реальных ошибок вида `undefined is not an object`.
> - **«Как включить strict в большом старом проекте?»** По одному флагу, начиная со `strictNullChecks`, по модулям. Новый проект — сразу `strict: true`.
> - **«Зачем `noUncheckedIndexedAccess`?»** Без него `arr[10]` имеет тип `T`, хотя элемента может не быть.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что включает `"strict": true`?
> - Какой strict-флаг ловит больше всего ошибок и почему?
> - Как включить strict в большом проекте без strict?
> - Какой тип у переменной в `catch` в strict-режиме?
>
> Ответы — в [[TypeScript — карточки|карточках]] (колода `typescript`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[12 Декораторы в TypeScript\|Декораторы]] | [[00 TypeScript\|TypeScript]] | [[14 Runtime-валидация и zod\|Runtime-валидация]] |

**Подробно в справочнике:**
- [[typescript#Q8 — Strict Mode|Q8 — Strict Mode]]
