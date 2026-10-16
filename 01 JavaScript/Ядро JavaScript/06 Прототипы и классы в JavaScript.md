---
status: 🔴 не начал
---
# Прототипы и классы в JavaScript

> [!core] Одной фразой
> У каждого объекта есть скрытая ссылка на другой объект — прототип. Если свойства нет у самого объекта, JavaScript ищет его по цепочке прототипов. `class` — это удобный синтаксис поверх того же механизма.

## Как работает

1. У объекта есть внутренний слот `[[Prototype]]`. Читают его через `Object.getPrototypeOf(obj)`, устаревший доступ — `obj.__proto__`.
2. При чтении `obj.x` движок смотрит на сам объект, потом на его прототип, потом на прототип прототипа — до `null`. Это **цепочка прототипов**.
3. У функций есть обычное свойство `prototype`. `new Foo()` создаёт объект, у которого `[[Prototype]]` равен `Foo.prototype`.
4. Методы лежат один раз в `prototype`, а не копируются в каждый экземпляр.

| Термин | Что это |
|---|---|
| `[[Prototype]]` | сама ссылка на прототип у любого объекта |
| `__proto__` | старый getter/setter для `[[Prototype]]` |
| `Foo.prototype` | объект, который станет прототипом экземпляров `new Foo()` |

`class Dog extends Animal` делает то же, что ручная настройка: `Dog.prototype` наследует от `Animal.prototype`. Отличия класса от функции-конструктора: его нельзя вызвать без `new`, тело работает в strict mode, объявление попадает в TDZ.

## Пример

```js
class Animal {
  constructor(name) {
    this.name = name;
  }
  speak() {
    return `${this.name} makes a sound`;
  }
}
class Dog extends Animal {
  speak() {
    return `${super.speak()} and barks`;
  }
}
const d = new Dog('Rex');
console.log(d.speak());
console.log(Object.getPrototypeOf(d) === Dog.prototype);
console.log(
  Object.getPrototypeOf(Dog.prototype) === Animal.prototype,
);
console.log(Object.hasOwn(d, 'name'), Object.hasOwn(d, 'speak'));
console.log(typeof Animal);
```

```text
Rex makes a sound and barks
true
true
true false
function
```

**Почему так:**
1. Цепочка: `d → Dog.prototype → Animal.prototype → Object.prototype → null`. `super.speak()` берёт метод из `Animal.prototype`.
2. `name` записан в сам объект в конструкторе, а `speak` найден в прототипе, поэтому `hasOwn` для него `false`.
3. Класс — это функция: `typeof Animal` равен `'function'`.

> [!interview] На собесе спросят
> - **«Что такое prototype pollution?»** Атакующий присылает JSON с ключом `__proto__` или `constructor.prototype`, а рекурсивный merge записывает свойства в `Object.prototype`. Они появляются у всех объектов. Защита: фильтровать такие ключи, использовать `Object.create(null)` или `Map`.
> - **«Как `instanceof` проверяет тип?»** Ищет `Foo.prototype` в цепочке прототипов объекта.
> - **«Зачем `Object.create(null)`?»** Получить объект без прототипа: в нём нет `toString`, `hasOwnProperty` и чужих ключей. Удобно для словарей.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как работает цепочка прототипов?
> - Чем `__proto__` отличается от `prototype`?
> - Что такое `class` в JavaScript на самом деле?
> - Что такое prototype pollution и как от него защититься?
>
> Ответы — в [[Ядро JavaScript — карточки|карточках]] (колода `js/core`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 this call apply bind\|this]] | [[00 Ядро JavaScript\|Ядро JavaScript]] | [[07 Копирование объектов shallow и deep\|Копирование объектов]] |

**Подробно в справочнике:**
- [[javascript#3. Prototype Chain and Prototypal Inheritance|Prototype Chain and Prototypal Inheritance]]
- [[interview-javascript#22. Prototypes in JavaScript|Prototypes in JavaScript]]
