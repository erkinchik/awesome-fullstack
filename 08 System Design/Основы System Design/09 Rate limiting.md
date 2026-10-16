---
status: 🔴 не начал
---
# Rate limiting

> [!core] Одной фразой
> Rate limiting ограничивает число запросов от одного клиента за единицу времени. Лишние запросы получают `429 Too Many Requests`, и система не падает от злоупотреблений и всплесков.

## Как работает

**Алгоритмы:**

| Алгоритм | Как работает | Особенность |
|---|---|---|
| **Token bucket** | ведро на C жетонов пополняется со скоростью R в секунду, запрос тратит жетон | допускает всплеск до C; выбор по умолчанию |
| **Leaky bucket** | запросы встают в очередь и уходят с постоянной скоростью | сглаживает всплески, добавляет задержку |
| **Fixed window** | счётчик на календарное окно (на минуту) | просто, но на границе окон пропускает до 2× лимита |
| **Sliding window** | учитывает запросы за последние N секунд | нет всплеска на границе, нужно больше памяти |

**Где ставить:** на API gateway, в nginx или в middleware приложения. Ключ лимита — user ID, API key или IP.

**Несколько серверов:** счётчик в памяти каждого процесса ограничивает только этот процесс. Общий лимит хранят в Redis: атомарный `INCR` + `EXPIRE` или Lua-скрипт для token bucket.

## Пример: token bucket

```ts
class TokenBucket {
  private tokens: number;
  private lastRefill = Date.now();

  constructor(
    private capacity: number,
    private refillPerSec: number,
  ) {
    this.tokens = capacity;
  }

  tryConsume(): boolean {
    const now = Date.now();
    const elapsedSec = (now - this.lastRefill) / 1000;
    this.tokens = Math.min(
      this.capacity,
      this.tokens + elapsedSec * this.refillPerSec,
    );
    this.lastRefill = now;
    if (this.tokens < 1) return false; // respond 429
    this.tokens -= 1;
    return true;
  }
}
```

**Почему так:** `capacity = 10`, `refillPerSec = 1`.
1. Клиент отправил 10 запросов сразу — все прошли, ведро пустое.
2. 11-й запрос получает 429.
3. Через 3 секунды в ведре 3 жетона: проходят ещё 3 запроса.
4. Жетоны пополняются при каждом обращении по прошедшему времени, поэтому таймер не нужен.

> [!interview] На собесе спросят
> - **«В чём проблема fixed window?»** Лимит 100 в минуту: 100 запросов в 0:59 и 100 в 1:00 — 200 запросов за 2 секунды.
> - **«Как ограничить запросы на кластере из 10 серверов?»** Хранить счётчики в Redis и менять их атомарно, иначе каждый сервер пропустит свой лимит.
> - **«Что вернуть клиенту?»** `429 Too Many Requests` и заголовок `Retry-After`, чтобы клиент знал, когда повторить.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как работает token bucket?
> - В чём проблема fixed window на границе окон?
> - Как сделать общий лимит для нескольких серверов?
> - Что сервер возвращает клиенту при превышении лимита?
>
> Ответы — в [[System Design — карточки|карточках]] (колода `system-design`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 Очереди в System Design\|Очереди]] | [[00 Основы System Design\|Основы]] | [[13 Доступность и отказоустойчивость\|Доступность]] |

**Подробно в справочнике:**
- [[System Design Fundamentals#CDN, queues, and rate limiting|CDN, queues, and rate limiting]]
- [[architecture#Rate Limiting Algorithms|Rate Limiting Algorithms]]

**Связанные темы:**
- [[08 MULTI Lua pipelining|MULTI, Lua и pipelining]]
