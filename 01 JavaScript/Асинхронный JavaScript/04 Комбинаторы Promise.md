---
status: 🔴 не начал
---
# Комбинаторы Promise: all, allSettled, race, any

> [!core] Одной фразой
> Четыре статических метода ждут сразу несколько промисов. Они отличаются тем, когда завершаются и как реагируют на ошибку.

## Как работает

| Метод | Выполняется, когда | Отклоняется, когда | Результат |
|---|---|---|---|
| `Promise.all` | выполнились **все** | отклонился **любой** (сразу) | массив значений в исходном порядке |
| `Promise.allSettled` | завершились все, с любым исходом | никогда | массив `{ status, value }` / `{ status, reason }` |
| `Promise.race` | **первый** завершился успешно | первый завершился ошибкой | значение или ошибка первого |
| `Promise.any` | **первый** выполнился успешно | отклонились **все** | значение первого успешного или `AggregateError` |

Когда что брать:
- `all` — нужны все результаты, без любого из них дальше нет смысла;
- `allSettled` — частичный успех допустим: дашборд, массовая рассылка;
- `race` — таймаут: `Promise.race([request, timeout])`;
- `any` — несколько зеркал, берём самое быстрое успешное.

**Важно:** комбинаторы ничего не отменяют. Если `Promise.all` отклонился, остальные запросы продолжают работать, просто их результат никто не ждёт. Для настоящей отмены нужен `AbortController`.

## Пример

```js
const ok = (v, ms) => new Promise((r) => setTimeout(() => r(v), ms));
const fail = (msg, ms) =>
  new Promise((_, rej) => setTimeout(() => rej(new Error(msg)), ms));
(async () => {
  console.log(await Promise.all([ok('a', 20), ok('b', 10)]));
  await Promise.all([ok('a', 20), fail('b failed', 10)]).catch((e) =>
    console.log('all:', e.message),
  );
  const settled = await Promise.allSettled([
    ok('a', 10),
    fail('b failed', 5),
  ]);
  console.log(settled.map((r) => r.status));
  console.log(
    'race:',
    await Promise.race([ok('slow', 20), ok('fast', 5)]),
  );
  console.log('any:', await Promise.any([fail('x', 5), ok('y', 10)]));
  await Promise.any([fail('x', 5)]).catch((e) =>
    console.log(e.constructor.name),
  );
})();
```

```text
[ 'a', 'b' ]
all: b failed
[ 'fulfilled', 'rejected' ]
race: fast
any: y
AggregateError
```

**Почему так:**
1. `all` вернул значения в порядке массива, а не в порядке завершения: `b` закончился раньше, но стоит вторым.
2. Второй `all` отклонился через 10 мс, не дожидаясь `a`.
3. `allSettled` дождался обоих и описал каждый исход.
4. `race` взял самый быстрый, `any` пропустил ошибку `x` и взял `y`. Когда отклонились все, `any` бросил `AggregateError`.

> [!interview] На собесе спросят
> - **«Как ускорить три независимых `await` подряд?»** Запустить их вместе: `const [a, b, c] = await Promise.all([fa(), fb(), fc()])`. Время станет равно самому долгому запросу, а не сумме.
> - **«Что вернёт `Promise.all([])`?»** Сразу выполненный Promise с `[]`. А `Promise.race([])` навсегда останется `pending`.
> - **«Как запустить 10 000 запросов через `Promise.all`?»** Не надо: они стартуют все разом. Нужен лимит параллелизма — см. [[07 Ограничение параллелизма и single-flight|Ограничение параллелизма]].

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем `Promise.all` отличается от `Promise.allSettled`?
> - Чем `Promise.race` отличается от `Promise.any`?
> - Отменяет ли `Promise.all` остальные запросы, если один упал?
> - Как сделать таймаут для запроса через Promise?
>
> Ответы — в [[Асинхронный JavaScript — карточки|карточках]] (колода `js/async`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 Promise и цепочки then\|Promise]] | [[00 Асинхронный JavaScript\|Асинхронный JavaScript]] | [[05 async await и обработка ошибок\|async/await]] |

**Подробно в справочнике:**
- [[interview-javascript#34. Promise.all, Promise.race, Promise.any|Promise.all, Promise.race, Promise.any]]
- [[nodejs#Promise.allSettled()|Promise.allSettled()]]
