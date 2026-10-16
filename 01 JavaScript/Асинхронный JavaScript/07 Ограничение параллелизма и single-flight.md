---
status: 🔴 не начал
---
# Ограничение параллелизма и single-flight

> [!core] Одной фразой
> Concurrency limiter запускает асинхронные задачи так, чтобы одновременно работало не больше N. Single-flight склеивает одинаковые запросы, которые пришли одновременно, в один. Оба приёма построены на одной идее: хранить и переиспользовать сам Promise.

## Как работает

**Concurrency limiter (пул воркеров):**
1. Запускаем `limit` асинхронных «воркеров».
2. Каждый в цикле берёт следующий индекс из общего счётчика и ждёт свою задачу.
3. Результат пишем **по исходному индексу**: задачи завершаются в произвольном порядке, и `push` перемешал бы ответы.
4. `Promise.all` по воркерам ждёт, пока очередь кончится.

Захват индекса `next++` безопасен: JavaScript однопоточный, и между чтением и инкрементом никто не вклинится. Так устроены `p-limit` и `p-map`.

**Single-flight.** Три запроса за одним `userId` пришли одновременно — без защиты будет три обращения к базе. Решение — кэшировать **Promise**, а не результат:

```js
const inflight = new Map();
function fetchUser(id) {
  if (inflight.has(id)) return inflight.get(id);              // share the in-flight promise
  const p = fetchFromDB(id).finally(() => inflight.delete(id));
  inflight.set(id, p);                                         // stored synchronously, before any await
  return p;
}
```

Promise сохраняется синхронно, ещё до первого `await`, поэтому второй и третий вызов уже его видят. Это тот же приём, что lock против [[06 Cache stampede|cache stampede]], только внутри одного процесса.

## Пример: не больше двух задач одновременно

```js
async function runWithConcurrency(tasks, limit) {
  const results = new Array(tasks.length);
  let next = 0;
  async function worker() {
    while (next < tasks.length) {
      const cur = next++; // claim an index synchronously
      results[cur] = await tasks[cur]();
    }
  }
  await Promise.all(Array.from({ length: Math.min(limit, tasks.length) }, worker));
  return results;
}
// task(id, ms) sleeps for ms, tracks how many run at once and returns id
const tasks = [task(1, 30), task(2, 10), task(3, 20), task(4, 5), task(5, 10)];
runWithConcurrency(tasks, 2).then((r) => console.log(r, 'max in flight:', maxRunning));
```

```text
[ 1, 2, 3, 4, 5 ] max in flight: 2
```

**Почему так:** одновременно работало не больше двух задач, а результаты стоят в исходном порядке, хотя задача 1 закончилась позже задач 2, 3 и 4.

> [!interview] На собесе спросят
> - **«Как сделать retry?»** Обёртка `withRetry(fn, attempts)`: цикл, на первом успехе сразу `return`, после последней попытки — `throw`. Между попытками пауза с экспоненциальным ростом и случайной добавкой (jitter), чтобы не добивать упавший сервис.
> - **«Удалять промис из `inflight` в `finally` или только при ошибке?»** В `finally` — чистая дедупликация, каждый новый вызов идёт в базу. Только при ошибке — это уже кэш: успешный результат остаётся, а ошибку можно повторить.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как запустить 1000 запросов, но не больше 5 одновременно?
> - Почему в concurrency limiter результат пишут по индексу, а не через `push`?
> - Что такое single-flight и почему кэшируют промис, а не результат?
> - Как правильно сделать retry для нестабильного вызова?
>
> Ответы — в [[Асинхронный JavaScript — карточки|карточках]] (колода `js/async`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Задачи на порядок вывода\|Порядок вывода]] | [[00 Асинхронный JavaScript\|Асинхронный JavaScript]] | [[08 Таймеры nextTick и setImmediate\|Таймеры]] |

**Подробно в справочнике:**
- [[async-javascript#Interview Live-Coding Patterns (Concurrency)|Interview Live-Coding Patterns (Concurrency)]]
- [[async-javascript#Pattern 2 — In-Flight Request De-duplication (Single-Flight)|In-Flight Request De-duplication (Single-Flight)]]
