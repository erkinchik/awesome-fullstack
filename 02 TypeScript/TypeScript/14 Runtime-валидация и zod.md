---
status: 🔴 не начал
---
# Runtime-валидация и zod

> [!core] Одной фразой
> Типы TypeScript стираются при компиляции, поэтому данные извне (тело запроса, ответ API, `JSON.parse`) нужно проверять в рантайме. Проверяют один раз на границе системы, дальше код доверяет типу.

## Как работает

**Проблема:** `JSON.parse(raw) as CreateUserDto` — это обещание, а не проверка. Если в payload нет `email`, TypeScript всё равно считает, что `body.email` — строка.

**Решение — валидация на границе:** контроллер, обработчик сообщения из очереди, загрузка конфига. Там `unknown` превращается в проверенный типизированный объект.

**Библиотеки:**
- **Zod** — схема в коде, тип выводится из схемы: `z.infer<typeof Schema>`. Схема и тип не расходятся.
- **class-validator + class-transformer** — декораторы на DTO-классе, стандарт в NestJS через `ValidationPipe`.
- **Joi** — схема без вывода типов: интерфейс приходится поддерживать вручную.

**`unknown` в `catch`.** В JS можно бросить что угодно: строку, число, `null`. Поэтому в strict-режиме ошибка в `catch` имеет тип `unknown`, и перед использованием её нужно сузить.

## Пример

```ts
import { z } from 'zod';

const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1),
  age: z.number().int().positive(),
});
type CreateUserDto = z.infer<typeof CreateUserSchema>;
// { email: string; name: string; age: number }

const result = CreateUserSchema.safeParse(JSON.parse(raw));
if (!result.success) return res.status(400).json(result.error.issues);
const dto: CreateUserDto = result.data; // typed and checked at runtime

try {
  await createUser(dto);
} catch (err) {               // err: unknown
  const message = err instanceof Error ? err.message : String(err);
  logger.error({ message }, 'createUser failed');
  throw new Error('User creation failed', { cause: err });
}
```

**Почему так:**
1. Тип `CreateUserDto` выведен из схемы. Поменял схему — тип обновился, рассинхрона нет.
2. `safeParse` не бросает исключение, а возвращает discriminated union: `success: true` с `data` или `success: false` с `error`.
3. В `catch` нельзя сразу писать `err.message`: если бросили строку, будет `undefined`. `instanceof Error` сужает тип.
4. Исходную ошибку сохраняем в `cause`, чтобы не потерять стек.

> [!interview] На собесе спросят
> - **«Зачем валидация, если есть типы?»** Типы существуют только при компиляции. В рантайме приходят любые байты, и проверить их может только код.
> - **«Zod или class-validator?»** В NestJS по умолчанию class-validator через `ValidationPipe`. Вне NestJS обычно Zod: тип выводится из схемы.
> - **«Почему `catch (err)` — это `unknown`, а не `Error`?»** `throw` принимает любое значение, гарантии, что это `Error`, нет.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Почему `JSON.parse(raw) as User` небезопасен?
> - Где валидировать внешние данные?
> - Как Zod связывает схему и тип?
> - Почему ошибка в `catch` имеет тип `unknown` и как с ней работать?
>
> Ответы — в [[TypeScript — карточки|карточках]] (колода `typescript`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[13 Strict mode в tsconfig\|Strict mode]] | [[00 TypeScript\|TypeScript]] | — |

**Подробно в справочнике:**
- [[typescript#Q17 — Runtime Validation and `unknown` in catch|Q17 — Runtime Validation and unknown in catch]]
- [[interview-typescript#TypeScript pros and cons 🟡|TypeScript pros and cons]]

**Связанные темы:**
- [[nestjs|NestJS]]
