---
status: 🔴 не начал
---
# Type и interface в TypeScript

> [!core] Одной фразой
> Оба описывают форму объекта. `interface` можно дописать повторным объявлением (declaration merging), а `type` умеет описывать всё остальное: union, кортежи, conditional и mapped types.

## Как работает

**Что умеют оба:** описывать объект, быть generic, расширяться (`extends` у interface, `&` у type), служить контрактом для `implements` в классе.

**Только `type`:**
- алиас для примитива или union: `type ID = string | number`;
- кортежи: `type Pair = [string, number]`;
- conditional, mapped и template literal types.

**Только `interface`:** declaration merging. Два объявления `interface` с одним именем TypeScript склеивает в одно. Повторный `type` с тем же именем — ошибка `Duplicate identifier`.

Merging нужен, чтобы дописать поля в чужие типы, не трогая библиотеку. Так добавляют `req.user` в `Request` из Express или свои поля в `Window`.

**Правило по умолчанию:** `interface` — для формы объектов (сущности, props, публичные контракты), `type` — для union, кортежей и вычисляемых типов. Главное — единообразие в проекте.

## Пример: дописываем поле в чужой тип

```ts
// src/types/express.d.ts — merges into the global Express.Request
declare global {
  namespace Express {
    interface Request {
      user?: { id: number; roles: string[] };
    }
  }
}
export {};

// any handler: req.user is typed, no cast needed
app.get('/profile', (req, res) => {
  if (!req.user) return res.status(401).send();
  res.json({ id: req.user.id });
});

type Config = { host: string };
type Config = { port: number }; // Error: Duplicate identifier 'Config'
```

**Почему так:**
1. `Request` в Express объявлен как `interface`, поэтому наше объявление с тем же именем сливается с ним.
2. `export {}` делает файл модулем — без этого `declare global` не работает.
3. Аннотация только обещает, что поле есть. Положить `req.user` должен middleware (например, guard авторизации).
4. С `type` так не выйдет: повторное объявление — ошибка компиляции.

> [!interview] На собесе спросят
> - **«Что выбрать для props React-компонента?»** Чаще `interface` по соглашению. Если props — union вариантов, то `type`.
> - **«Может ли interface описать union?»** Нет. Interface — всегда один объектный тип. Union описывают через `type`.
> - **«Что такое `.d.ts`?»** Файл только с типами, без кода. Описывает JS-библиотеку или глобальные переменные. Для библиотек без типов ставят `@types/*`.
> - **«Есть разница в производительности?»** Для компилятора `interface ... extends` проверяется чуть быстрее, чем пересечение через `&`, и ошибки читаются проще. На собесе достаточно упомянуть.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что умеет `type`, но не умеет `interface`?
> - Что такое declaration merging и зачем он нужен?
> - Как добавить поле `user` в `Request` из Express?
> - Что выбрать по умолчанию: `type` или `interface`?
>
> Ответы — в [[TypeScript — карточки|карточках]] (колода `typescript`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| — | [[00 TypeScript\|TypeScript]] | [[02 Структурная типизация и branded types\|Структурная типизация]] |

**Подробно в справочнике:**
- [[typescript#Q2 — Type vs Interface|Q2 — Type vs Interface]]
- [[typescript#Q9 — Declaration Files (.d.ts)|Q9 — Declaration Files (.d.ts)]]
- [[typescript#Q15 — Module Augmentation|Q15 — Module Augmentation]]
- [[interview-typescript#Interface vs Type 🔴|Interface vs Type]]
