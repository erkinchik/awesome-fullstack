---
status: 🔴 не начал
---
# SOLID: LSP и ISP

> [!core] Одной фразой
> LSP: наследника можно подставить вместо родителя, и программа не сломается. ISP: клиент не должен зависеть от методов, которыми не пользуется.

## Как работает

**L — Liskov Substitution Principle.** Наследник обязан выполнять контракт родителя:
- не требовать от входных данных больше, чем родитель;
- не обещать в результате меньше, чем родитель;
- не бросать исключения там, где родитель их не бросал.

Признак нарушения — проверка `instanceof` в вызывающем коде или метод наследника, который бросает `NotImplementedError`.

**I — Interface Segregation Principle.** Лучше несколько маленьких интерфейсов, чем один большой. Иначе класс реализует методы-заглушки, а клиент тянет зависимость, которая ему не нужна.

## Пример: LSP

```ts
// ❌ Square breaks the Rectangle contract
class Rectangle {
  constructor(protected w: number, protected h: number) {}
  setWidth(w: number) {
    this.w = w;
  }
  setHeight(h: number) {
    this.h = h;
  }
  area() {
    return this.w * this.h;
  }
}
class Square extends Rectangle {
  setWidth(w: number) {
    this.w = w;
    this.h = w;
  }
  setHeight(h: number) {
    this.w = h;
    this.h = h;
  }
}
function stretch(r: Rectangle) {
  r.setWidth(5);
  r.setHeight(4);
  return r.area(); // expects 20, Square returns 16
}
// ✅ no inheritance: both implement a shared read-only contract
interface Shape {
  area(): number;
}
```

## Пример: ISP

```ts
// ❌ a robot is forced to implement eat()
interface Worker {
  work(): void;
  eat(): void;
}

// ✅ small focused interfaces
interface Workable {
  work(): void;
}
interface Feedable {
  eat(): void;
}
class Human implements Workable, Feedable {
  /* ... */
}
class Robot implements Workable {
  /* ... */
}
```

**Почему так:** квадрат математически — прямоугольник, но по поведению нет. Код, написанный для `Rectangle`, ждёт, что ширина и высота меняются независимо. Наследование — это про совместимость поведения, а не про «является» в жизни.

> [!interview] На собесе спросят
> - **«Квадрат — это прямоугольник?»** В геометрии да, в коде с изменяемыми сторонами нет: подстановка `Square` ломает код, который ждёт независимые стороны.
> - **«Как заметить нарушение LSP?»** По `instanceof`-проверкам у клиента и по методам наследника, которые бросают «не поддерживается».
> - **«ISP и SRP — не одно и то же?»** Близко, но с разных сторон: SRP — про то, за что отвечает класс, ISP — про то, что видит клиент интерфейса.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Почему `Square extends Rectangle` нарушает LSP?
> - По каким признакам в коде видно нарушение LSP?
> - Что плохого в одном большом интерфейсе?
> - Чем ISP отличается от SRP?
>
> Ответы — в [[Принципы и паттерны кода — карточки|карточках]] (колода `arch/principles`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 SOLID — SRP и OCP\|SRP и OCP]] | [[00 Принципы и паттерны кода\|Принципы и паттерны]] | [[03 DIP и Dependency Injection\|DIP и DI]] |

**Подробно в справочнике:**
- [[architecture#L — Liskov Substitution Principle|L — Liskov Substitution Principle]]
- [[architecture#I — Interface Segregation Principle|I — Interface Segregation Principle]]
