---
status: 🔴 не начал
---
# Function calling и tool use

> [!core] Одной фразой
> Модель сама ничего не выполняет: она возвращает «вызови функцию X с такими аргументами», а бэкенд решает, выполнить ли вызов, выполняет его и отправляет результат обратно.

## Как работает

1. В запросе передаём `tools`: имя, описание и `input_schema` (JSON Schema аргументов). Описание — это промпт: по нему модель решает, когда звать инструмент.
2. Модель отвечает `stop_reason: "tool_use"` и блоком `tool_use` с `id`, `name` и `input`.
3. Бэкенд выполняет функцию и отправляет новый запрос: вся история + блок `tool_result` с тем же `tool_use_id`.
4. Модель либо зовёт следующий инструмент, либо отвечает текстом (`end_turn`). Это и есть цикл.

**Детали:**
- Модель может попросить несколько инструментов сразу. Все `tool_result` возвращаются **одним** user-сообщением.
- Ошибку инструмента возвращают как `tool_result` с `is_error: true`, а не обрывают цикл — модель может исправиться.

**Безопасность.** Аргументы от модели — такой же недоверенный ввод, как тело HTTP-запроса. Модель можно обмануть prompt injection.
- Кто пользователь, берём из сессии, а не из аргументов модели.
- Права проверяем в каждом инструменте, как в обычном эндпоинте.
- Действия с последствиями (отмена заказа, возврат денег) — только после подтверждения человеком.

## Пример: статус заказа

```ts
const tools: Anthropic.Tool[] = [
  {
    name: 'get_order_status',
    strict: true,
    description:
      'Get delivery status of one order of the current user by order number.',
    input_schema: {
      type: 'object',
      properties: { orderNumber: { type: 'string' } },
      required: ['orderNumber'],
      additionalProperties: false,
    },
  },
];
async function runTool(
  b: Anthropic.ToolUseBlock,
  userId: string,
): Promise<Anthropic.ToolResultBlockParam> {
  const args = z
    .object({ orderNumber: z.string().max(32) })
    .safeParse(b.input);
  if (!args.success)
    return {
      type: 'tool_result',
      tool_use_id: b.id,
      is_error: true,
      content: 'Invalid orderNumber',
    };
  const order = await orders.findOne({
    number: args.data.orderNumber,
    userId,
  }); // userId from session
  return {
    type: 'tool_result',
    tool_use_id: b.id,
    content: order
      ? JSON.stringify({ status: order.status })
      : 'Order not found',
  };
}

for (let step = 0; step < 5; step++) {
  // hard cap on loop
  const res = await client.messages.create({
    model: 'claude-sonnet-5-5',
    max_tokens: 2048,
    tools,
    messages,
  });
  messages.push({ role: 'assistant', content: res.content });
  if (res.stop_reason !== 'tool_use') break;
  const calls = res.content.filter(
    (b): b is Anthropic.ToolUseBlock => b.type === 'tool_use',
  );
  messages.push({
    role: 'user',
    content: await Promise.all(calls.map((b) => runTool(b, userId))),
  });
}
```

**Почему так:**
1. `userId` в запросе к базе — из сессии. Если модель «попросит» чужой заказ, она получит «Order not found».
2. zod проверяет `input` ещё раз: `strict: true` гарантирует форму, а лимиты — наша работа. Невалидный ввод возвращается модели как `is_error`.
3. Цикл ограничен пятью шагами: зациклившаяся модель не сожжёт бюджет.
4. Инструменты выполняются параллельно через `Promise.all`, а все результаты уходят одним user-сообщением, как требует документация.

> [!interview] На собесе спросят
> - **«Кто выполняет функцию — модель или сервер?»** Сервер. Модель только предлагает вызов, и бэкенд вправе отказать.
> - **«Как не дать модели прочитать чужие данные?»** Идентичность и права — из сессии, проверка доступа в каждом инструменте, минимальный набор инструментов.
> - **«Можно ли заставить модель вызвать конкретный tool?»** Есть `tool_choice`, но на `claude-opus-5-5` и `claude-sonnet-5-5` принудительный выбор возвращает 400. Там используют `auto` и инструкцию в промпте.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Опиши цикл tool use от запроса до финального ответа.
> - Почему аргументам от модели нельзя доверять и что с этим делать?
> - Как вернуть модели ошибку инструмента?
> - Зачем ограничивать число шагов цикла?
>
> Ответы — в [[LLM в бэкенде — карточки|карточках]] (колода `ai/llm`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Structured outputs и JSON\|Structured outputs]] | [[00 LLM в бэкенде\|LLM в бэкенде]] | [[06 Промпт-инжиниринг для бэкенда\|Промпт-инжиниринг]] |

**Подробно в документации:**
- [Tool use with Claude — Claude Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [Function calling — OpenAI Docs](https://platform.openai.com/docs/guides/function-calling)

**Связанные темы:**
- [[02 Контроль доступа RBAC ABAC и IDOR|Контроль доступа и IDOR]]
