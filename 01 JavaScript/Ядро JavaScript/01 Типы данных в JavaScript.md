---
status: 🔴 не начал
---
# Типы данных в JavaScript

> [!core] Одной фразой
> В JavaScript семь примитивных типов и один тип `object`. Примитивы копируются по значению, а объекты — по ссылке.

## Как работает

Восемь типов:
- **Примитивы:** `number`, `bigint`, `string`, `boolean`, `null`, `undefined`, `symbol`. Они неизменяемые: любая операция создаёт новое значение.
- **Object:** всё остальное, включая массивы, функции, `Date`, `Map`.

Как проверять тип:
- `typeof` подходит для примитивов и функций, но у него две ловушки: `typeof null === 'object'` и `typeof [] === 'object'`.
- `null` проверяют через `value === null`, массив — через `Array.isArray(value)`.
- `instanceof` проверяет цепочку прототипов, поэтому для примитивов он всегда `false`.

**По значению и по ссылке.** В переменной с примитивом лежит само значение. В переменной с объектом лежит ссылка на объект в куче. При присваивании копируется то, что лежит в переменной: значение или ссылка.

**`null` и `undefined`.** `undefined` ставит сам движок: переменная объявлена, но не присвоена, аргумент не передан, свойства нет. `null` пишет разработчик, чтобы явно сказать «значения нет». Параметр по умолчанию срабатывает только на `undefined`, а `JSON.stringify` пропускает поля со значением `undefined`.

## Пример

```js
console.log(typeof null);
console.log(typeof []);
console.log(typeof function () {});
console.log(typeof NaN);
console.log(Array.isArray([]));

let a = 5;
let b = a;
b = 10;
const o1 = { name: 'Alice' };
const o2 = o1;
o2.name = 'Bob';
console.log(a, o1.name);
```

```text
object
object
function
number
true
5 Bob
```

**Почему так:**
1. `typeof null` — ошибка из первой версии языка. Исправить её нельзя: сломается старый код.
2. Массив и функция — объекты, но для функций `typeof` делает исключение.
3. `NaN` («не число») по типу всё равно `number`.
4. `b = a` скопировал число, поэтому `a` не изменилось. `o2 = o1` скопировал ссылку, поэтому оба имени указывают на один объект.

> [!interview] На собесе спросят
> - **«Передаются ли объекты в функцию по ссылке?»** Строго говоря, всё передаётся по значению, но значение объекта — это ссылка. Мутация внутри функции видна снаружи, а присваивание параметру нового объекта — нет.
> - **«Как надёжно проверить тип чего угодно?»** `Object.prototype.toString.call(value)` возвращает `'[object Array]'`, `'[object Null]'` и т. д. `instanceof Array` ломается между iframe и `vm`-контекстами.
> - **«Как проверить `NaN`?»** Через `Number.isNaN(x)`. Глобальный `isNaN('hello')` сначала приводит строку к числу и возвращает `true`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие типы данных есть в JavaScript?
> - Почему `typeof null` возвращает `'object'` и как правильно проверить `null` и массив?
> - Чем отличается копирование примитива от копирования объекта?
> - Чем `null` отличается от `undefined`?
>
> Ответы — в [[Ядро JavaScript — карточки|карточках]] (колода `js/core`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| — | [[00 Ядро JavaScript\|Ядро JavaScript]] | [[02 Приведение типов и сравнение в JavaScript\|Приведение типов]] |

**Подробно в справочнике:**
- [[interview-javascript#4. Data Types in JavaScript|Data Types in JavaScript]]
- [[interview-javascript#5. Primitive vs Reference Types|Primitive vs Reference Types]]
- [[javascript#12. typeof vs instanceof|typeof vs instanceof]]
- [[javascript#14. null vs undefined vs NaN|null vs undefined vs NaN]]
