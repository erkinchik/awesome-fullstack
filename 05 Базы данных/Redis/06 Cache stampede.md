---
status: 🔴 не начал
---
# Cache stampede

> [!core] Одной фразой
> У популярного ключа истёк TTL, и тысяча запросов одновременно пошла в базу за одним и тем же значением.

## Как работает

В магазине закончился хлеб, и вся очередь разом побежала на склад. Правильнее, чтобы сходил один продавец, а остальные подождали.

Есть три похожие проблемы:

| Проблема | Что случилось | Решение |
|---|---|---|
| **Stampede** | истёк **один популярный** ключ | lock: в базу идёт только первый запрос |
| **Avalanche** | **много** ключей истекли одновременно | случайная добавка к TTL (jitter) |
| **Penetration** | запрашивают ключи, **которых нет** в базе | кэшировать пустой результат (`null`) на короткое время |

## Пример: lock против stampede

```ts
async function getHot(key: string) {
  const cached = await redis.get(key);
  if (cached) return cached;

  const gotLock = await redis.set(`lock:${key}`, '1', 'EX', 5, 'NX');
  if (gotLock) {
    const value = await db.load(key);
    await redis.set(
      key,
      value,
      'EX',
      60 + Math.floor(Math.random() * 10),
    ); // jitter
    // the lock expires by itself; others already find the value in cache
    return value;
  }

  await sleep(50); // someone else is loading it
  return getHot(key);
}
```

**Почему это работает:** `SET ... NX` выполнится успешно только для одного запроса. Остальные ждут и через 50 мс находят значение в кэше. В базу ушёл один запрос вместо тысячи.

> [!interview] На собесе спросят
> - **«А если тот, кто взял lock, упал?»** У lock'а есть TTL (`EX 5`) — он сам освободится.
> - **«Можно ли без lock?»** Да: обновлять ключ заранее, до истечения TTL (early refresh), или объединять одинаковые запросы внутри сервиса (single-flight, см. [[async-javascript]]).

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое cache stampede и как его предотвратить?
> - Чем avalanche отличается от stampede и как его лечить?
> - Что такое cache penetration?
> - Что будет, если запрос, взявший lock, упал?
>
> Ответы — в [[Redis — карточки|карточках]] (колода `redis`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Кэширование cache-aside\|Кэширование]] | [[00 Redis\|Redis]] | [[07 Репликация Sentinel Cluster\|Репликация]] |

**Подробно в справочнике:**
- [[redis#Cache Stampede & Related Problems|Cache Stampede & Related Problems]]
