---
status: 🔴 не начал
---
# TCP handshake и keep-alive

> [!core] Одной фразой
> Прежде чем передать первый байт, TCP тратит целый круг «туда и обратно» на трёхстороннее рукопожатие. Поэтому соединения выгодно не закрывать, а переиспользовать (keep-alive).

## Как работает

**Трёхстороннее рукопожатие (3-way handshake):**
1. **SYN** — клиент: «хочу соединиться, мои номера начинаются с X».
2. **SYN-ACK** — сервер: «принял X, мои номера начинаются с Y».
3. **ACK** — клиент: «принял Y». Соединение установлено.

Это один полный круг (RTT) до первого байта данных. Для HTTPS сверху добавляется TLS handshake: ещё один RTT в TLS 1.3, два в TLS 1.2. При RTT 100 мс только установка соединения занимает 200 мс с TLS 1.3 и 300 мс с TLS 1.2, и лишь потом уходит сам запрос.

**Два разных keep-alive — не путай:**
- **HTTP keep-alive** — после ответа соединение не закрывают, и следующий запрос идёт по нему же. Экономит handshake.
- **TCP keepalive** — ОС шлёт пустые пробы по простаивающему соединению, чтобы заметить, что другая сторона пропала. Включается `socket.setKeepAlive()`.

## Пример: исходящие запросы из Node.js

```ts
import { Agent } from 'node:https';
import axios from 'axios';

// reuse up to 50 sockets to the payment provider instead of a new handshake per call
const payments = axios.create({
  baseURL: 'https://api.payments.example',
  httpsAgent: new Agent({ keepAlive: true, maxSockets: 50 }),
});
await payments.post('/charge', { amount: 100 });
```

**Почему так:**
1. Без keep-alive каждый запрос к внешнему API — новый TCP + TLS handshake: лишние 2 RTT и нагрузка на CPU.
2. С `keepAlive: true` сокеты возвращаются в пул агента и используются следующими запросами.
3. С Node 19 глобальный `http.globalAgent` включает keep-alive по умолчанию, а у `new Agent()` по умолчанию `keepAlive: false`, поэтому для своих агентов его задают явно.
4. Со стороны сервера: если Node закрывает простаивающее соединение раньше, чем балансировщик перед ним (у AWS ALB idle timeout по умолчанию 60 секунд), балансировщик может отправить запрос в уже закрытый сокет и вернуть клиенту `502`. Поэтому `server.keepAliveTimeout` ставят больше таймаута балансировщика.

> [!interview] На собесе спросят
> - **«Опиши TCP handshake.»** SYN, SYN-ACK, ACK. Стороны обмениваются начальными номерами, на это уходит один RTT.
> - **«Зачем keep-alive?»** Чтобы не тратить handshake (TCP и TLS) на каждый запрос и не плодить соединения.
> - **«Откуда случайные 502 за балансировщиком?»** Частая причина — сервер закрывает keep-alive соединение раньше балансировщика.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Опиши трёхстороннее рукопожатие TCP.
> - Сколько RTT уходит до первого байта HTTPS-ответа и почему?
> - Чем HTTP keep-alive отличается от TCP keepalive?
> - Почему `server.keepAliveTimeout` в Node должен быть больше idle timeout балансировщика?
>
> Ответы — в [[Сети — карточки|карточках]] (колода `cs/networking`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 Надёжность TCP\|Надёжность TCP]] | [[00 Сети\|Сети]] | [[05 TCP vs UDP\|TCP vs UDP]] |

**Подробно в справочнике:**
- [[networking#The 3-way handshake|The 3-way handshake]]
- [[rest-api#HTTPS and TLS Handshake|HTTPS and TLS Handshake]]

**Связанные темы:**
- [[03 TCP Handshake & TLS|TCP Handshake & TLS в браузере]]
