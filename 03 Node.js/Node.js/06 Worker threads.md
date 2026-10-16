---
status: 🔴 не начал
---
# Worker threads

> [!core] Одной фразой
> `worker_threads` запускает JavaScript в отдельном потоке со своим экземпляром V8 и своим event loop. Так тяжёлые вычисления не блокируют главный поток.

## Как работает

- Каждый worker — отдельный поток внутри **того же процесса**, со своей кучей V8 и своим event loop.
- Общих переменных нет. Общаются сообщениями: `postMessage` / `on('message')`. Данные при этом **копируются** (structured clone).
- Без копирования можно:
  - **передать** `ArrayBuffer` через `transferList` — владельцем станет worker;
  - **разделить** `SharedArrayBuffer` — оба потока видят одну память, синхронизация через `Atomics`.
- Запуск worker'а стоит десятки миллисекунд и памяти, поэтому в проде их держат в **пуле** (`piscina`), а не создают на каждый запрос.

Workers нужны для CPU-задач на JS: обработка изображений, парсинг огромных файлов, хэширование, сжатие. Для I/O они не нужны: асинхронный I/O и так не блокирует event loop.

## Пример

```js
const {
  Worker,
  isMainThread,
  parentPort,
  workerData,
} = require('node:worker_threads');
const fib = (n) => (n < 2 ? n : fib(n - 1) + fib(n - 2));

if (isMainThread) {
  const tick = setInterval(
    () => console.log('main thread is alive'),
    300,
  );
  const worker = new Worker(__filename, { workerData: 40 });
  worker.on('message', (result) => {
    console.log('fib(40) =', result);
    clearInterval(tick);
  });
  worker.on('error', (err) => console.error('worker failed', err));
} else {
  parentPort.postMessage(fib(workerData));
}
// main thread is alive  (x5)
// fib(40) = 102334155
```

**Почему так:**
1. Тот же файл запускается второй раз внутри worker'а, там `isMainThread === false`.
2. `fib(40)` считается ~1,5 секунды, но в другом потоке.
3. Главный поток свободен: таймер продолжает печатать каждые 300 мс.
4. Если вызвать `fib(40)` прямо в главном потоке, таймер замолчит до конца вычисления.

> [!interview] На собесе спросят
> - **«Worker threads или cluster?»** Workers — разгрузить CPU-задачу внутри одного сервиса. Cluster — запустить несколько копий HTTP-сервера на все ядра.
> - **«Как передать большой буфер без копирования?»** Через `transferList` (передать владение) или `SharedArrayBuffer` (общая память + `Atomics`).
> - **«Падение worker'а уронит процесс?»** Необработанное исключение в worker'е завершает только worker и приходит событием `error` в главный поток. Без обработчика `error` упадёт и главный поток. Кроме того, память процесса общая, поэтому изоляция слабее, чем у отдельного процесса.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем worker thread отличается от отдельного процесса?
> - Как worker и главный поток обмениваются данными?
> - Зачем нужен пул worker'ов?
> - Помогут ли worker threads ускорить запросы в базу?
>
> Ответы — в [[Node.js — карточки|карточках]] (колода `nodejs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Блокировка event loop\|Блокировка event loop]] | [[00 Node.js\|Node.js]] | [[07 Cluster child_process и PM2\|Cluster и PM2]] |

**Подробно в справочнике:**
- [[nodejs#Worker Threads|Worker Threads]]
- [[nodejs#Sharing Memory with SharedArrayBuffer|Sharing Memory with SharedArrayBuffer]]
- [[nodejs#Threads vs Processes|Threads vs Processes]]

**Связанные темы:**
- [[02 Процесс и поток|Процесс и поток]]
