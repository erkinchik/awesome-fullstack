---
status: 🔴 не начал
---
# this, call, apply и bind

> [!core] Одной фразой
> `this` определяется в момент вызова: важно не где функцию написали, а как её вызвали. Исключение — стрелочные функции: у них своего `this` нет, они берут его из внешней области.

## Как работает

| Как вызвали (по приоритету) | Чему равен `this` |
|---|---|
| `new Foo()` | новый объект |
| `fn.call(ctx)`, `fn.apply(ctx)`, `fn.bind(ctx)()` | `ctx` |
| `obj.method()` | `obj` — то, что слева от точки |
| `fn()` | `undefined` в strict mode, глобальный объект без него |
| стрелочная функция | `this` внешней области, его нельзя изменить |

**call, apply, bind:**
- `call(ctx, a, b)` вызывает сразу, аргументы списком;
- `apply(ctx, [a, b])` вызывает сразу, аргументы массивом;
- `bind(ctx, a)` не вызывает, а возвращает новую функцию с закреплённым `this` и, при желании, первыми аргументами.

**Потеря `this`.** Если достать метод из объекта (`const fn = obj.method`) или передать его колбэком, точки слева больше нет, и `this` пропадает.

## Пример

```js
'use strict';
const user = {
  name: 'Alice',
  greet() {
    return this?.name;
  },
  later() {
    setTimeout(() => console.log('arrow:', this.name));
  },
};
const fn = user.greet;
console.log(user.greet());
console.log(fn()); // this is undefined in strict mode
console.log(fn.call({ name: 'Bob' }));
console.log(fn.bind({ name: 'Carol' })());
user.later();
```

```text
Alice
undefined
Bob
Carol
arrow: Alice
```

**Почему так:**
1. `user.greet()` — слева от точки `user`. `fn()` — простой вызов, в strict mode `this` равен `undefined`.
2. `call` и `bind` явно задали `this`.
3. Стрелка внутри `later` взяла `this` из `later`, а `later` вызвали как `user.later()`.

> [!interview] На собесе спросят
> - **«Чем стрелочная функция отличается от обычной?»** Нет своего `this` и `arguments`, нет `prototype`, её нельзя вызвать через `new`. Поэтому стрелка хороша для колбэков, но не для методов объекта.
> - **«Как не потерять `this` в обработчике?»** `this.handle = this.handle.bind(this)` в конструкторе, поле класса со стрелкой `handle = () => {}` или обёртка `() => this.handle()`.
> - **«Можно ли перебиндить результат `bind`?»** Нет: повторный `bind` не меняет `this`. Переопределить его может только `new`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как определяется `this`?
> - Чем `call`, `apply` и `bind` отличаются друг от друга?
> - Почему метод, переданный как callback, теряет `this` и как это исправить?
> - Чем стрелочная функция отличается от обычной?
>
> Ответы — в [[Ядро JavaScript — карточки|карточках]] (колода `js/core`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Замыкания в JavaScript\|Замыкания]] | [[00 Ядро JavaScript\|Ядро JavaScript]] | [[06 Прототипы и классы в JavaScript\|Прототипы и классы]] |

**Подробно в справочнике:**
- [[javascript#4. `this` Keyword|this Keyword]]
- [[javascript#5. Arrow Functions vs Regular Functions|Arrow Functions vs Regular Functions]]
- [[interview-javascript#15. The "this" Keyword — 5 Contexts|The "this" Keyword — 5 Contexts]]
- [[interview-javascript#16. Changing Context — call, apply, bind|Changing Context — call, apply, bind]]
