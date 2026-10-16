---
status: 🔴 не начал
---
# Structured outputs и JSON

> [!core] Одной фразой
> Если ответ модели читает код, а не человек, просим JSON по схеме: structured outputs заставляют модель соблюдать схему, а zod на нашей стороне проверяет бизнес-правила.

## Как работает

**Три уровня надёжности:**
1. **«Ответь в JSON» в промпте.** Работает часто, но не всегда: лишний текст вокруг, пропущенное поле, обрезанная скобка.
2. **Structured outputs.** Схема передаётся в `output_config.format` (`type: "json_schema"`), и модель генерирует только валидный по схеме JSON. Для аргументов инструментов то же даёт `strict: true` в описании tool.
3. **Проверка в коде.** Даже валидный JSON может нарушать правила бизнеса: несуществующий бренд, цена меньше нуля.

**Где схема всё равно не спасёт:**
- `stop_reason: "max_tokens"` — JSON обрезан;
- `stop_reason: "refusal"` — модель отказалась, и ответ может не соответствовать схеме;
- часть ограничений JSON Schema (`minimum`, `maxLength` и т. п.) не поддерживается — их проверяешь сам.

**Retry:** если ответ невалиден, повторяем запрос один-два раза, а потом переходим на запасной путь. Бесконечно ретраить нельзя — это деньги и время пользователя.

## Пример: разбор поискового запроса в фильтры

```ts
const SearchFilters = z.object({
  category: z.string().nullable(),
  brand: z.string().nullable(),
  color: z.string().nullable(),
  maxPrice: z.number().nullable(),
});

async function parseQuery(
  query: string,
): Promise<z.infer<typeof SearchFilters> | null> {
  for (let attempt = 0; attempt < 2; attempt++) {
    const res = await client.messages.parse({
      model: 'claude-haiku-5-5',
      max_tokens: 512,
      system:
        'Extract product search filters from the user query. Use null when a filter is not mentioned.',
      messages: [{ role: 'user', content: query }],
      output_config: { format: zodOutputFormat(SearchFilters) },
    });
    const filters = res.parsed_output;
    if (res.stop_reason !== 'end_turn' || !filters) continue;
    // business rule, not in schema
    if (filters.maxPrice !== null && filters.maxPrice <= 0) continue;
    return filters;
  }
  return null; // caller falls back to plain full-text search
}
```

**Почему так:**
1. `messages.parse` и `zodOutputFormat` из `@anthropic-ai/sdk/helpers/zod` превращают zod-схему в JSON Schema и разбирают ответ в типизированный объект.
2. `parsed_output` может быть `null`, а `stop_reason` — не `end_turn`. Оба случая считаем неудачной попыткой.
3. Правило «цена больше нуля» проверяем в коде: числовые ограничения в схеме модель не гарантирует.
4. После двух неудач возвращаем `null`, и поиск работает по-старому. Пользователь получает результат, хоть и менее точный.

> [!interview] На собесе спросят
> - **«Как получить от LLM гарантированно валидный JSON?»** Structured outputs или strict tool use, плюс проверка zod и обработка `max_tokens` и `refusal`.
> - **«Если схема гарантирована, зачем zod?»** Схема гарантирует форму, а не смысл. Бренд, которого нет в каталоге, проходит схему, но ломает поиск.
> - **«Что делать, если модель вернула мусор?»** Ограниченный retry, потом fallback без LLM. Невалидный ответ логируем для разбора.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем structured outputs надёжнее просьбы «ответь в JSON»?
> - В каких случаях ответ с structured outputs всё равно может быть невалидным?
> - Зачем валидировать ответ zod, если схема уже гарантирована?
> - Что делать, если после ретраев ответ всё ещё невалиден?
>
> Ответы — в [[LLM в бэкенде — карточки|карточках]] (колода `ai/llm`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 Streaming ответов LLM\|Streaming]] | [[00 LLM в бэкенде\|LLM в бэкенде]] | [[05 Function calling и tool use\|Tool use]] |

**Подробно в документации:**
- [Structured outputs — Claude Docs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- [Structured Outputs — OpenAI Docs](https://platform.openai.com/docs/guides/structured-outputs)

**Связанные темы:**
- [[14 Runtime-валидация и zod|Runtime-валидация и zod]]
