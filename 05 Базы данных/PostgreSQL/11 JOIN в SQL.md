---
status: 🔴 не начал
---
# JOIN в SQL

> [!core] Одной фразой
> JOIN склеивает строки двух таблиц по условию. Тип JOIN решает, что делать со строками, для которых пары не нашлось.

## Как работает

Таблицы `users` и `orders`, связь `orders.user_id = users.id`.

| JOIN | Что вернёт | Типичная задача |
|---|---|---|
| `INNER JOIN` | только пары, где есть совпадение | пользователи с их заказами |
| `LEFT JOIN` | все строки слева; справа `NULL`, если пары нет | все пользователи, даже без заказов |
| `RIGHT JOIN` | зеркало LEFT, на практике пишут LEFT с другим порядком таблиц | — |
| `FULL OUTER JOIN` | все строки обеих таблиц | сверка двух источников данных |
| `CROSS JOIN` | каждая строка с каждой (3 × 4 = 12) | все сочетания цвет × размер |
| self join | таблица с самой собой | сотрудник и его руководитель |

## Пример: пользователи без заказов (anti-join)

```sql
-- ✅ LEFT JOIN + IS NULL
SELECT u.id, u.name
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.id IS NULL;

-- ✅ NOT EXISTS: same result, often the clearest
SELECT u.id, u.name FROM users u
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);

-- ❌ NOT IN: returns nothing if any orders.user_id is NULL
SELECT id FROM users WHERE id NOT IN (SELECT user_id FROM orders);
```

**Почему так:**
1. `LEFT JOIN` оставляет всех пользователей. У кого заказов нет, колонки `o.*` заполнены `NULL` — по этому их и отбираем.
2. `NOT IN` разворачивается в `id <> a AND id <> b AND id <> NULL`. Сравнение с `NULL` даёт `NULL`, а не `true`, и всё условие перестаёт быть истинным. Одна строка с `NULL` — и результат пустой.
3. `NOT EXISTS` такой ловушки не имеет, поэтому для «нет связанных строк» выбирают его или `LEFT JOIN ... IS NULL`.

> [!interview] На собесе спросят
> - **«Условие в `ON` или в `WHERE` — есть разница?»** Для `LEFT JOIN` есть. `LEFT JOIN orders o ON ... AND o.status = 'paid'` оставит всех пользователей. `WHERE o.status = 'paid'` выбросит строки с `NULL` и превратит LEFT JOIN в INNER.
> - **«Почему после JOIN сумма получилась больше?»** JOIN «размножает» строки: пользователь с тремя заказами даст три строки. Если присоединить ещё одну таблицу «один ко многим», `SUM` посчитает одно и то же несколько раз. Агрегируй в подзапросе до JOIN.
> - **«JOIN или подзапрос?»** Если нужны колонки второй таблицы — JOIN. Если только проверить, что связь есть, — `EXISTS`. Планировщик PostgreSQL часто приводит их к одному плану.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем `INNER JOIN` отличается от `LEFT JOIN` и `FULL OUTER JOIN`?
> - Как найти пользователей без заказов? Назови два правильных способа.
> - Почему `NOT IN` с подзапросом может вернуть пустой результат?
> - Чем отличается условие в `ON` от условия в `WHERE` при `LEFT JOIN`?
>
> Ответы — в [[PostgreSQL — карточки|карточках]] (колода `postgres`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[10 Деньги в базе NUMERIC и ledger\|Деньги и ledger]] | [[00 PostgreSQL\|PostgreSQL]] | [[12 GROUP BY и HAVING\|GROUP BY и HAVING]] |

**Подробно в справочнике:**
- [[sql#1. JOINs — Types and Examples|JOINs — Types and Examples]]
- [[sql#11. NULL Handling|NULL Handling]]
- [[sql#27. EXISTS vs IN vs JOIN|EXISTS vs IN vs JOIN]]
