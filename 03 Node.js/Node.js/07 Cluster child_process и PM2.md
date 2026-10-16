---
status: 🔴 не начал
---
# Cluster, child_process и PM2

> [!core] Одной фразой
> Один процесс Node использует одно ядро для JavaScript. Cluster и PM2 запускают несколько копий сервера на все ядра, а `child_process` — любую внешнюю программу.

## Как работает

**`child_process`** — запуск отдельного процесса ОС:
- `spawn` — запускает команду и отдаёт вывод потоком. Подходит для долгих процессов и большого вывода (`ffmpeg`).
- `exec` — запускает через shell и копит весь вывод в память. Опасен shell-инъекцией, если в команду попадает ввод пользователя.
- `execFile` — как `exec`, но без shell, поэтому безопаснее.
- `fork` — запускает Node-скрипт с готовым IPC-каналом (`send` / `on('message')`).

**`cluster`** — надстройка над `fork`:
- primary-процесс запускает N worker-процессов, обычно по числу ядер;
- все workers слушают **один и тот же порт**, primary распределяет соединения (на Linux по умолчанию round-robin);
- память у процессов своя: in-memory кэш, сессии и счётчики не общие, их выносят в Redis.

**PM2** делает то же без ручного кода: `pm2 start app.js -i max`. Плюс перезапуск при падении, `pm2 reload` без простоя, логи, `max_memory_restart`, автозапуск после перезагрузки (`pm2 startup` + `pm2 save`). В Kubernetes cluster и PM2 обычно не нужны: один процесс на контейнер, масштабирует оркестратор.

## Пример

```js
const cluster = require('node:cluster');
const http = require('node:http');
const os = require('node:os');

if (cluster.isPrimary) {
  for (let i = 0; i < os.availableParallelism(); i++) cluster.fork();
  cluster.on('exit', (worker) => {
    console.log(
      `worker ${worker.process.pid} died, starting a new one`,
    );
    cluster.fork();
  });
} else {
  http
    .createServer((_req, res) => res.end(`pid ${process.pid}`))
    .listen(3000);
}
```

**Почему так:**
1. Файл запускается один раз как primary и N раз как worker (`cluster.fork()` перезапускает тот же скрипт).
2. Каждый worker вызывает `listen(3000)`, но порт фактически держит primary и раздаёт соединения.
3. Повторные запросы отвечают разные `pid` — нагрузка размазана по ядрам.
4. Упавший worker заменяется новым, а остальные продолжают обслуживать запросы.

| | worker_threads | cluster / PM2 | child_process |
|---|---|---|---|
| Что это | потоки в одном процессе | копии Node-процесса | любой процесс ОС |
| Память | своя куча, можно `SharedArrayBuffer` | полностью раздельная | полностью раздельная |
| Для чего | CPU-задачи на JS | HTTP-нагрузка на все ядра | внешние программы, изоляция |

> [!interview] На собесе спросят
> - **«Как Node использует все ядра?»** Несколько процессов: cluster, PM2 `-i max` или несколько контейнеров за балансировщиком.
> - **«Почему после перехода на cluster сломались сессии?»** У каждого процесса своя память. Состояние нужно вынести в Redis или базу.
> - **«`exec` или `spawn`?»** `spawn` для большого или долгого вывода и для аргументов от пользователя. `exec` только для коротких команд без пользовательского ввода.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем cluster отличается от worker threads?
> - Как несколько процессов cluster слушают один порт?
> - Что даёт PM2 сверх модуля `cluster`?
> - Чем `spawn` отличается от `exec`?
>
> Ответы — в [[Node.js — карточки|карточках]] (колода `nodejs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Worker threads\|Worker threads]] | [[00 Node.js\|Node.js]] | [[08 Streams в Node.js\|Streams]] |

**Подробно в справочнике:**
- [[nodejs#Cluster Mode|Cluster Mode]]
- [[nodejs#Child Processes|Child Processes]]
- [[nodejs#PM2 — Keeping Applications Alive|PM2 — Keeping Applications Alive]]

**Связанные темы:**
- [[06 fork exec и zombie-процессы|fork, exec и zombie-процессы]]
