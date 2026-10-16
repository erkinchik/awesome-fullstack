---
status: 🔴 не начал
---
# Копирование объектов: shallow и deep

> [!core] Одной фразой
> Поверхностная копия (shallow) создаёт новый объект только на верхнем уровне, а вложенные объекты остаются общими. Глубокая копия (deep) копирует все уровни.

## Как работает

**Shallow copy:** `{ ...obj }`, `Object.assign({}, obj)`, `[...arr]`, `arr.slice()`. Примитивные поля копируются, а во вложенных полях копируется только ссылка.

**Deep copy:**
- `structuredClone(obj)` — встроенный способ. Понимает `Date`, `Map`, `Set`, `RegExp`, циклические ссылки. Не копирует функции и бросает ошибку, если они есть.
- `JSON.parse(JSON.stringify(obj))` — старый способ. Теряет `undefined` и функции, превращает `Date` в строку, падает на циклических ссылках.
- `lodash.cloneDeep` — если нужна библиотека с обработкой крайних случаев.

**Неизменяемость.** Вместо мутации создают новый объект: `{ ...state, user: { ...state.user, age: 31 } }`. Копировать приходится каждый уровень, который меняешь. React и Redux сравнивают состояние по ссылке, и мутацию они просто не заметят.

**`Object.freeze`** запрещает менять свойства объекта, но только на верхнем уровне. `Object.seal` запрещает добавлять и удалять свойства, но менять существующие можно.

## Пример

```js
const original = {
  name: 'Alice',
  address: { city: 'NYC' },
  created: new Date(0),
};

const shallow = { ...original };
shallow.address.city = 'LA';
console.log(original.address.city);

const deep = structuredClone(original);
deep.address.city = 'London';
console.log(original.address.city, deep.created instanceof Date);

const json = JSON.parse(JSON.stringify(original));
console.log(typeof json.created);

const frozen = Object.freeze({ nested: { y: 1 } });
frozen.nested.y = 2;
console.log(frozen.nested.y);
```

```text
LA
LA true
string
2
```

**Почему так:**
1. Spread скопировал ссылку на `address`, поэтому изменение через копию видно в оригинале.
2. `structuredClone` создал отдельный `address`, оригинал остался `'LA'`, а `Date` сохранился как `Date`.
3. JSON превратил дату в ISO-строку.
4. `freeze` заморозил только внешний объект, `nested` по-прежнему можно менять.

> [!interview] На собесе спросят
> - **«Как сделать deep freeze?»** Рекурсивно пройти по свойствам и вызвать `Object.freeze` для каждого вложенного объекта.
> - **«Почему не всегда делать deep copy?»** Это дорого по времени и памяти. Обычно копируют только изменённую ветку, остальное переиспользуют (structural sharing — так работает Immer).
> - **«Что вернёт `{ ...obj }` для геттеров и прототипа?»** Spread копирует только собственные перечисляемые свойства, геттеры вычисляются в значения, прототип теряется.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем shallow copy отличается от deep copy?
> - Чем `structuredClone` лучше `JSON.parse(JSON.stringify())`?
> - Защищает ли `Object.freeze` вложенные объекты?
> - Зачем в React и Redux создавать новый объект вместо мутации?
>
> Ответы — в [[Ядро JavaScript — карточки|карточках]] (колода `js/core`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Прототипы и классы в JavaScript\|Прототипы и классы]] | [[00 Ядро JavaScript\|Ядро JavaScript]] | [[08 Map Set и WeakMap\|Map, Set, WeakMap]] |

**Подробно в справочнике:**
- [[interview-javascript#23. Shallow vs Deep Copy|Shallow vs Deep Copy]]
- [[javascript#15. Object Methods|Object Methods]]
- [[javascript#17. Immutability Patterns|Immutability Patterns]]
