---
status: 🔴 не начал
---
# Result-паттерн и типизированные ошибки

> [!core] Одной фразой
> Функция не бросает исключение, а возвращает значение «успех или ошибка». Ошибка попадает в тип, и компилятор не даёт забыть её обработать.

## Как работает

С `throw` сигнатура `parseAmount(s: string): number` врёт: функция может и не вернуть число. Узнать об этом можно только из кода или документации.

Result делает ошибку частью типа:
1. Тип — discriminated union: `{ ok: true; value }` или `{ ok: false; error }`.
2. Чтобы достать `value`, нужно проверить `ok`. TypeScript сужает тип после проверки.
3. Ошибки домена описываются union-типом, и `switch` по ним проверяется на полноту.

**Где граница.** Result — для ожидаемых ошибок бизнес-логики: «недостаточно средств», «неверный формат». Исключения — для действительно исключительных ситуаций: база недоступна, закончилась память.

## Пример

```ts
type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };

type ChargeError = 'INSUFFICIENT_FUNDS' | 'CARD_EXPIRED';

function charge(
  card: Card,
  amount: number,
): Result<Receipt, ChargeError> {
  if (card.expiresAt < new Date())
    return { ok: false, error: 'CARD_EXPIRED' };
  if (card.balance < amount)
    return { ok: false, error: 'INSUFFICIENT_FUNDS' };
  return { ok: true, value: { amount, at: new Date() } };
}

const result = charge(card, 100);
if (!result.ok) {
  switch (result.error) {
    case 'INSUFFICIENT_FUNDS':
      throw new UnprocessableEntityException('Not enough money');
    case 'CARD_EXPIRED':
      throw new BadRequestException('Card expired');
    default: {
      // compile error if a new code is added
      const unreachable: never = result.error;
      throw new Error(`Unhandled: ${unreachable}`);
    }
  }
}
return result.value; // narrowed to Receipt
```

**Почему так:**
1. Без проверки `result.ok` обратиться к `result.value` нельзя: компилятор не пропустит.
2. Добавили новый код ошибки в `ChargeError` — строка с `never` перестанет компилироваться, пока его не обработают.
3. В HTTP-исключение ошибка превращается только на границе, в контроллере. Домен не знает про HTTP.

> [!interview] На собесе спросят
> - **«Result или исключения?»** Result — для ожидаемых ошибок домена, их видно в типе. Исключения — для инфраструктурных сбоев, которые всё равно обработает глобальный фильтр.
> - **«Минусы Result?»** Больше кода: каждую ошибку нужно явно пробросить наверх. Помогают библиотеки вроде `neverthrow` с `map` и `andThen`.
> - **«Что даёт проверка через `never`?»** Компилятор находит места, где новый вариант union не обработан.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем Result лучше `throw` для ошибок бизнес-логики?
> - Какие ошибки оставить исключениями?
> - Как `never` помогает не забыть новый тип ошибки?
> - Какие минусы у Result-паттерна?
>
> Ответы — в [[Принципы и паттерны кода — карточки|карточках]] (колода `arch/principles`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Decorator Observer Singleton\|Decorator, Observer, Singleton]] | [[00 Принципы и паттерны кода\|Принципы и паттерны]] | [[08 Чистые функции и иммутабельность\|Чистые функции]] |

**Подробно в справочнике:**
- [[architecture#Result Pattern (Typed Errors)|Result Pattern (Typed Errors)]]
