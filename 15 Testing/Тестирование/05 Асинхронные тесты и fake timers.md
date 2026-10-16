---
status: 🔴 не начал
---
# Асинхронные тесты и fake timers

> [!core] Одной фразой
> Асинхронный тест должен дождаться результата через `await`, иначе он закончится раньше проверки. Таймеры и время подменяют fake timers, чтобы не ждать по-настоящему.

## Как работает

**Async-тесты:**
- тест объявляют `async` и ждут промис через `await`;
- ошибку проверяют так: `await expect(promise).rejects.toThrow(...)`;
- `resolves` / `rejects` нужно либо `await`, либо `return` из теста;
- callback `done` — старый способ для кода на колбэках. В новом коде не нужен.

**Главная ловушка — забытый `await`.** Тест завершается сразу, а промис с проверкой выполняется уже после него. Тест зелёный, хотя проверка бы упала.

**Fake timers:**
- `jest.useFakeTimers()` подменяет `setTimeout`, `setInterval` и `Date`;
- `jest.advanceTimersByTime(ms)` прокручивает время мгновенно;
- `jest.setSystemTime(date)` фиксирует «сейчас», чтобы тест не зависел от реальной даты;
- после теста обязательно `jest.useRealTimers()`.
В Vitest то же самое через `vi.`: `vi.useFakeTimers()`, `vi.advanceTimersByTime()`.

## Пример

```ts
// ❌ passes even when findOne resolves: the assertion is never awaited
it('throws for missing user', () => {
  expect(service.findOne(999)).rejects.toThrow(NotFoundException);
});

// ✅ the test waits for the rejection
it('throws for missing user', async () => {
  await expect(service.findOne(999)).rejects.toThrow(
    NotFoundException,
  );
});

describe('rate limiter', () => {
  beforeEach(() => jest.useFakeTimers());
  afterEach(() => jest.useRealTimers());

  it('resets limit after the window', () => {
    const limiter = new RateLimiter({
      maxRequests: 2,
      windowMs: 60_000,
    });
    limiter.check('u1');
    limiter.check('u1');
    expect(() => limiter.check('u1')).toThrow('Rate limit exceeded');

    jest.advanceTimersByTime(60_000); // one minute passes instantly
    expect(() => limiter.check('u1')).not.toThrow();
  });
});
```

**Почему так:**
1. Без `await` Jest не знает про промис и считает тест пройденным.
2. Fake timers прокручивают минуту за миллисекунды: тест быстрый и не зависит от нагрузки на машину.
3. `useRealTimers` в `afterEach` не даёт поддельному времени попасть в соседние тесты.

> [!interview] На собесе спросят
> - **«Что будет, если забыть `await` перед `expect(...).rejects`?»** Тест закончится до проверки и пройдёт, даже если код сломан.
> - **«Как тестировать код с `setTimeout` или ретраями?»** Fake timers и `advanceTimersByTime`. Если внутри таймера есть промисы — `await jest.advanceTimersByTimeAsync(ms)`.
> - **«Как проверить, что выбросилась ошибка?»** `await expect(fn()).rejects.toThrow()`. Вариант с `try/catch` опасен: если ошибки нет, тест молча пройдёт.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что произойдёт, если забыть `await` перед `expect(...).rejects`?
> - Как проверить, что асинхронная функция выбросила ошибку?
> - Как протестировать код с `setTimeout`, не ожидая по-настоящему?
> - Зачем возвращать настоящие таймеры после теста?
>
> Ответы — в [[Тестирование — карточки|карточках]] (колода `testing`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Mock stub spy и fake\|Mock, stub, spy, fake]] | [[00 Тестирование\|Тестирование]] | [[06 Тесты с реальной базой и Testcontainers\|Тесты с базой]] |

**Подробно в справочнике:**
- [[testing#Q8 — Testing Async Code|Testing Async Code]]
