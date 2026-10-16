---
status: 🔴 не начал
---
# Server-Sent Events (SSE)

> [!core] Одной фразой
> SSE — обычный HTTP-ответ с типом `text/event-stream`, который сервер не закрывает и дописывает в него события. Браузер читает их через `EventSource` и сам переподключается при обрыве.

## Как работает

- Сервер отвечает `Content-Type: text/event-stream` и держит ответ открытым.
- Каждое событие — несколько строк `поле: значение`, в конце пустая строка. Поля: `data`, `event` (имя события), `id`, `retry` (пауза перед переподключением в мс).
- Строка, начинающаяся с `:`, — комментарий. Его шлют раз в 15–30 секунд как heartbeat, чтобы прокси не закрыл соединение.
- При обрыве браузер переподключается сам и отправляет заголовок `Last-Event-ID` с последним полученным `id`. Сервер досылает пропущенное.
- Только сервер → клиент. Клиент отправляет данные обычными HTTP-запросами.
- По HTTP/1.1 браузер держит максимум 6 соединений на домен, и каждая вкладка с SSE занимает одно. По HTTP/2 все потоки идут по одному соединению (обычно до 100 одновременно), и проблемы нет.

## Пример: NestJS + браузер

```ts
@Sse('orders/:id/status')
status(@Param('id') id: string, @Headers('last-event-id') lastId?: string): Observable<MessageEvent> {
  return this.orders.statusStream(id, lastId).pipe(
    map((e) => ({ id: String(e.seq), type: 'status', data: e })),
  );
}

// browser
const es = new EventSource('/orders/42/status', { withCredentials: true });
es.addEventListener('status', (e) => render(JSON.parse(e.data)));
```

```text
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache

id: 17
event: status
data: {"seq":17,"status":"paid"}

: keep-alive
```

**Почему так:**
1. `type` в `MessageEvent` NestJS становится полем `event:`, поэтому на клиенте слушаем `addEventListener('status')`, а не `onmessage`.
2. `id` — номер события. После переподключения браузер пришлёт `Last-Event-ID: 17`, и сервер начнёт с 18-го.
3. Аутентификация — через cookie (`withCredentials`): `EventSource` тоже не умеет ставить свои заголовки.
4. Это обычный HTTP: работают балансировщики, HTTP/2, сжатие, логи. Не нужен отдельный протокол.

> [!interview] На собесе спросят
> - **«Чем SSE лучше WebSocket?»** Проще: обычный HTTP, встроенное переподключение с `Last-Event-ID`, работает через любую HTTP-инфраструктуру. Минус — только сервер → клиент и только текст.
> - **«В чём проблема SSE на HTTP/1.1?»** Лимит 6 соединений на домен в браузере. Седьмая вкладка зависнет. На HTTP/2 этой проблемы нет.
> - **«Где SSE используют сейчас?»** Уведомления, прогресс долгих задач, стриминг ответа LLM по токенам.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как выглядит SSE-ответ и из каких полей состоит событие?
> - Как SSE восстанавливается после обрыва и при чём тут `Last-Event-ID`?
> - В чём проблема SSE на HTTP/1.1 и как её решает HTTP/2?
> - Когда SSE лучше WebSocket?
>
> Ответы — в [[Real-time и WebSockets — карточки|карточках]] (колода `arch/realtime`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 Надёжность WebSocket-соединения\|Надёжность соединения]] | [[00 Real-time и WebSockets\|Real-time]] | [[09 WebSocket за nginx и балансировщиком\|WebSocket за nginx]] |

**Подробно в справочнике:**
- [[rest-api#HTTP/1.1 vs HTTP/2 vs HTTP/3|HTTP/1.1 vs HTTP/2 vs HTTP/3]]

**Подробно в документации:**
- [MDN — Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [NestJS — Server-Sent Events](https://docs.nestjs.com/techniques/server-sent-events)
