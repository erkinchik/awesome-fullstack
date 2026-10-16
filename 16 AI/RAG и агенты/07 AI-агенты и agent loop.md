---
status: 🔴 не начал
---
# AI-агенты и agent loop

> [!core] Одной фразой
> Агент — это LLM, которая в цикле сама решает, какой инструмент вызвать, получает результат и решает, что делать дальше, пока задача не решена. Workflow — это цепочка шагов, которую заранее задал программист.

## Как работает

**Agent loop:**
1. Отправляем модели задачу и список инструментов (tools).
2. Модель отвечает либо текстом (`stop_reason: "end_turn"`), либо просит вызвать инструмент (`stop_reason: "tool_use"`).
3. Наш код выполняет инструмент и возвращает `tool_result`.
4. Повторяем, пока модель не закончит или не сработает ограничение.

Как устроен сам вызов инструмента, см. [[05 Function calling и tool use|Tool use]].

**Workflow или агент** (по Anthropic, «Building effective agents»):
- **workflow** — шаги заданы кодом: «классифицировать → найти → ответить». Предсказуемо, дёшево, легко тестировать;
- **агент** — шаги выбирает модель. Нужен, когда число шагов заранее неизвестно. Платишь задержкой, деньгами и риском накопления ошибок.

Правило: начинать с самого простого решения. Один вызов LLM с RAG часто достаточен, агент — последний вариант.

## Пример: цикл с ограничениями

```ts
const MAX_STEPS = 8;
const messages: Anthropic.MessageParam[] = [
  { role: 'user', content: userQuestion },
];

for (let step = 0; step < MAX_STEPS; step++) {
  const res = await anthropic.messages.create({
    model: 'claude-sonnet-5-5',
    max_tokens: 1024,
    tools,
    messages,
  });
  usage.add(res.usage);
  if (usage.costUsd() > BUDGET_USD)
    throw new BudgetExceededError(usage.costUsd());

  messages.push({ role: 'assistant', content: res.content });
  if (res.stop_reason !== 'tool_use') return res;

  const results = await Promise.all(
    res.content
      .filter(
        (b): b is Anthropic.ToolUseBlock => b.type === 'tool_use',
      )
      .map((b) => runTool(b)),
  // runTool returns { type: 'tool_result', tool_use_id, content, is_error? }
  );
  messages.push({ role: 'user', content: results });
}
throw new AgentStepLimitError(MAX_STEPS);
```

**Почему так:**
1. `MAX_STEPS` и бюджет по токенам — обязательные условия остановки. Без них агент может зациклиться на одном и том же вызове и потратить деньги.
2. Модель может попросить несколько инструментов сразу, поэтому все `tool_use` выполняются параллельно и возвращаются одним сообщением.
3. Ошибку инструмента возвращают модели как `tool_result` с `is_error: true`, а не роняют цикл: модель может попробовать по-другому.

> [!interview] На собесе спросят
> - **«Когда агент — это перебор?»** Когда шаги известны заранее: «найти заказ и показать статус» — это workflow из двух шагов, а не агент.
> - **«Как агент понимает, что пора остановиться?»** Модель сама отвечает текстом без вызова инструментов. Плюс жёсткие лимиты в коде: число шагов, бюджет, таймаут.
> - **«Как контролировать стоимость?»** Лимит шагов и токенов на задачу, дешёвая модель для простых шагов, короткие результаты инструментов, prompt caching для повторяющегося system prompt.
> - **«Что важнее всего в качестве агента?»** Описания инструментов: понятное имя, параметры, примеры и границы. Anthropic советует тратить на них столько же сил, сколько на UI.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Из чего состоит agent loop?
> - Чем workflow отличается от агента?
> - Когда агент — это перебор?
> - Какие условия остановки и ограничения стоимости нужны агенту?
>
> Ответы — в [[RAG и агенты — карточки|карточках]] (колода `ai/rag`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Оценка качества RAG\|Оценка RAG]] | [[00 RAG и агенты\|RAG и агенты]] | [[08 MCP Model Context Protocol\|MCP]] |

**Подробно в документации:**
- [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Anthropic: How tool use works](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works)
