---
status: 🔴 не начал
---
# Обработка ошибок в Node.js

> [!core] Одной фразой
> `try/catch` ловит только то, что выброшено синхронно или пришло через `await`. Всё остальное долетает до `uncaughtException` и `unhandledRejection`, и после этого процесс нужно перезапускать.

## Как работает

Два вида ошибок:
- **Операционные** — ожидаемые сбои в правильной программе: база недоступна, неверный ввод, таймаут. Их обрабатывают: повтор, ответ 4xx/5xx.
- **Ошибки программиста** — баги: `undefined.x`, неверный тип аргумента. Их исправляют в коде, а не «обрабатывают» в рантайме.

Куда долетает ошибка:
1. **Синхронный код и `await`** → ближайший `try/catch`.
2. **Callback** (`setTimeout`, `fs.readFile(cb)`) → `try/catch` вокруг вызова её **не поймает**: callback выполнится позже, на другом стеке.
3. **Промис без `.catch()`** → `unhandledRejection`. С Node 15 процесс по умолчанию падает.
4. **Необработанное исключение** → `uncaughtException`, процесс падает.

Глобальные обработчики — последний рубеж: записать ошибку в лог, корректно закрыться и выйти с кодом 1. Продолжать работу нельзя: состояние процесса уже неизвестно. Перезапустит PM2 или оркестратор.

## Пример

```js
async function load() {
  throw new Error('db down');
}

async function noAwait() {
  try {
    return load();
  } catch {
    return 'fallback';
  }
}
async function withAwait() {
  try {
    return await load();
  } catch {
    return 'fallback';
  }
}
withAwait().then((v) => console.log('withAwait:', v));
noAwait().then(
  (v) => console.log('noAwait:', v),
  (e) => console.log('noAwait rejected:', e.message),
);

try {
  setTimeout(() => {
    throw new Error('boom');
  }, 0);
} catch {
  console.log('never printed');
}
// withAwait: fallback
// noAwait rejected: db down
// Error: boom  → process exits with code 1
```

**Почему так:**
1. `return load()` возвращает промис, не дожидаясь его. Функция уже вышла из `try`, когда промис отклонился.
2. `return await load()` ждёт результат **внутри** `try`, поэтому `catch` срабатывает.
3. `throw` в `setTimeout` происходит позже, когда `try/catch` давно завершился. Ошибка уходит в `uncaughtException`, и процесс падает.

> [!interview] На собесе спросят
> - **«Что будет при необработанном reject промиса?»** С Node 15 процесс завершится с ошибкой. Поведение меняет флаг `--unhandled-rejections`, но правильнее ловить ошибки.
> - **«Можно ли продолжить работу после `uncaughtException`?»** Нет. Залогировать, закрыть сервер и выйти. Состояние могло остаться наполовину изменённым.
> - **«Как не писать `try/catch` в каждом Express-роуте?»** Обёртка `asyncHandler`, которая передаёт reject в `next(err)`, и одна общая error middleware. Express 5 и NestJS делают это сами.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем операционная ошибка отличается от ошибки программиста?
> - Почему `try/catch` не ловит ошибку из `setTimeout`?
> - Зачем писать `return await` внутри `try`?
> - Что делать в обработчике `uncaughtException`?
>
> Ответы — в [[Node.js — карточки|карточках]] (колода `nodejs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[10 Buffer в Node.js\|Buffer]] | [[00 Node.js\|Node.js]] | [[12 EventEmitter и событие error\|EventEmitter]] |

**Подробно в справочнике:**
- [[nodejs#Error Handling|Error Handling]]
- [[nodejs#Async Error Handling|Async Error Handling]]
- [[nodejs#Unhandled Rejections|Unhandled Rejections]]

**Связанные темы:**
- [[00 Асинхронный JavaScript|Асинхронный JavaScript]]
