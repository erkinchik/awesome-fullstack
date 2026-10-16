---
status: 🔴 не начал
---
# Streaming ответов LLM

> [!core] Одной фразой
> Модель пишет ответ по токену, и streaming отдаёт эти куски клиенту сразу, а не через 10–20 секунд целиком. Бэкенд читает поток от провайдера и пересылает его в браузер через [[08 Server-Sent Events|SSE]].

## Как работает

1. Бэкенд вызывает `client.messages.stream(...)`. Провайдер отвечает SSE-потоком событий: `message_start`, `content_block_delta` с кусками текста, `message_delta` со `stop_reason` и `usage`, `message_stop`.
2. Бэкенд пересылает каждый кусок текста клиенту своим SSE-событием.
3. Клиент дописывает текст на экран по мере прихода.

**Зачем:** полный ответ занимает секунды, а первый токен приходит быстро. Пользователь видит, что работа идёт, и начинает читать сразу. Важная метрика — **time to first token**, а не только общее время ответа.

**Что учесть:**
- **Частичный ответ.** Поток может оборваться посередине. Ошибка может прийти уже внутри потока (событие `error`, например `overloaded_error`), когда HTTP 200 давно отправлен. Клиенту нужен явный сигнал «готово» или «ошибка».
- **Отмена.** Пользователь закрыл вкладку или нажал «Стоп» — генерацию нужно остановить, иначе ты платишь за токены, которые никто не прочитает.
- **Буферизация прокси.** nginx по умолчанию копит ответ — для SSE её отключают заголовком `X-Accel-Buffering: no`.

## Пример: NestJS пересылает поток в браузер

```ts
@Post('chat/stream')
async stream(
  @Body() dto: ChatDto,
  @Res() res: Response,
): Promise<void> {
  res.set({
    'Content-Type': 'text/event-stream',
    'Cache-Control': 'no-cache',
    'X-Accel-Buffering': 'no',
  });
  res.flushHeaders();

  const stream = this.client.messages.stream({
    model: 'claude-sonnet-5-5',
    max_tokens: 4096,
    messages: dto.messages,
  });
  let clientGone = false;
  res.on('close', () => {
    clientGone = true;
    stream.abort();
  }); // stop paying for unread tokens

  stream.on('text', (delta) =>
    res.write(`data: ${JSON.stringify({ delta })}\n\n`),
  );
  try {
    const final = await stream.finalMessage();
    res.write(
      `event: done\ndata: ${JSON.stringify({
        stopReason: final.stop_reason,
      })}\n\n`,
    );
  } catch (err) {
    if (!clientGone) {
      this.logger.error({ msg: 'LLM stream failed', err });
      res.write(
        `event: error\ndata: {"message":"generation failed"}\n\n`,
      );
    }
  } finally {
    res.end();
  }
}
```

**Почему так:**
1. Браузерный `EventSource` умеет только GET, а историю чата удобнее отправить в теле POST. Поэтому клиент читает ответ через `fetch` и `ReadableStream`, а формат событий остаётся SSE.
2. `stream.abort()` при закрытии соединения обрывает запрос к провайдеру — генерация и счёт за токены останавливаются.
3. `finalMessage()` дожидается конца потока и даёт полный `stop_reason` и `usage` — их пишем в лог и метрики стоимости.
4. Отдельные события `done` и `error` говорят клиенту, закончен ли ответ или оборвался.

> [!interview] На собесе спросят
> - **«Почему SSE, а не WebSocket?»** Поток идёт в одну сторону, от сервера к клиенту. SSE — обычный HTTP, проще проходит через прокси и балансировщики.
> - **«Что если ошибка случилась на середине ответа?»** Статус 200 уже ушёл, поэтому ошибку отправляют событием в потоке, а клиент показывает «ответ прерван» и даёт повторить.
> - **«Как сохранить ответ в историю чата?»** После `finalMessage()` сохранить полный текст и `usage`. Если поток оборвался, сохранить ответ с пометкой «неполный» или не сохранять.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Зачем стримить ответ LLM, если общее время не меняется?
> - Как бэкенд передаёт поток модели в браузер?
> - Почему важно остановить генерацию, когда клиент ушёл?
> - Как клиент узнает, что ответ оборвался на середине?
>
> Ответы — в [[LLM в бэкенде — карточки|карточках]] (колода `ai/llm`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 LLM API в Node.js\|LLM API в Node.js]] | [[00 LLM в бэкенде\|LLM в бэкенде]] | [[04 Structured outputs и JSON\|Structured outputs]] |

**Подробно в документации:**
- [Streaming messages — Claude Docs](https://platform.claude.com/docs/en/build-with-claude/streaming)
