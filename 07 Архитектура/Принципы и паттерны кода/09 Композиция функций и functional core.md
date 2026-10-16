---
status: 🔴 не начал
---
# Композиция функций и functional core

> [!core] Одной фразой
> Композиция собирает конвейер из маленьких функций: выход одной — вход следующей. Functional core, imperative shell — чистая логика в центре, а база, сеть и логи на краях.

## Как работает

**Композиция:**
- `pipe(f, g, h)(x)` = `h(g(f(x)))` — применяет функции слева направо, так читать удобнее;
- `compose(f, g, h)(x)` = `f(g(h(x)))` — справа налево, как в математике;
- чтобы функции стыковались, тип выхода одной должен совпадать с типом входа следующей.

Знакомые примеры: middleware в Express, операторы RxJS в `pipe(...)`, цепочка `map`/`filter`.

**Functional core, imperative shell:**
1. **Ядро** — чистые функции: расчёты, валидация, правила. Тестируются без моков.
2. **Оболочка** — тонкий слой: прочитать из базы, вызвать ядро, сохранить, отправить письмо.
3. Побочные эффекты собраны в оболочке, а сложная логика живёт в ядре.

## Пример

```ts
const pipe =
  <T>(...fns: Array<(x: T) => T>) =>
  (value: T): T =>
    fns.reduce((acc, fn) => fn(acc), value);

// functional core: pure steps
const trimName = (u: User): User => ({ ...u, name: u.name.trim() });
const lowerEmail = (u: User): User => ({
  ...u,
  email: u.email.toLowerCase(),
});
const normalizeUser = pipe(trimName, lowerEmail);

// imperative shell: all I/O lives here
@Injectable()
export class UsersService {
  constructor(
    private readonly users: UserRepository,
    private readonly logger: Logger,
  ) {}

  async register(raw: User) {
    const user = normalizeUser(raw);
    await this.users.save(user);
    this.logger.log(`User registered: ${user.email}`);
    return user;
  }
}
```

**Почему так:**
1. `normalizeUser` собран из двух маленьких функций. Новый шаг — ещё одна функция в `pipe`.
2. Логику нормализации тестируют напрямую, без базы и логгера.
3. Сервис стал тонким: он только связывает ввод-вывод с чистым ядром, поэтому ему хватает пары интеграционных тестов.

> [!interview] На собесе спросят
> - **«`pipe` или `compose`?»** Делают одно и то же, отличается порядок. `pipe` читается сверху вниз, поэтому в коде его используют чаще.
> - **«Что такое functional core, imperative shell?»** Чистая логика в центре, побочные эффекты на краях. Большую часть кода можно тестировать без моков.
> - **«Почему для композиции важны функции с одним аргументом?»** Конвейер передаёт дальше одно значение. Функции с несколькими аргументами приводят к одному через каррирование или замыкание.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем `pipe` отличается от `compose`?
> - Какое условие нужно, чтобы функции можно было скомпоновать?
> - Что такое functional core, imperative shell и что это даёт тестам?
> - Где композиция встречается в Node.js-бэкенде?
>
> Ответы — в [[Принципы и паттерны кода — карточки|карточках]] (колода `arch/principles`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 Чистые функции и иммутабельность\|Чистые функции]] | [[00 Принципы и паттерны кода\|Принципы и паттерны]] | — |

**Подробно в справочнике:**
- [[functional-programming#Function Composition|Function Composition]]
- [[functional-programming#Side Effects Management|Side Effects Management]]
