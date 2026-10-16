---
status: 🔴 не начал
---
# LLM API в Node.js

> [!core] Одной фразой
> Вызов LLM — это обычный HTTP-запрос `POST /v1/messages`: модель, лимит токенов, system prompt и массив сообщений. В ответ приходят блоки контента, причина остановки и расход токенов.

## Как работает

**Запрос:**
- `model` — какую модель вызвать, например `claude-sonnet-5-5`;
- `max_tokens` — обязательный потолок длины ответа. Модель не знает о нём и просто обрывается, когда упирается;
- `system` — инструкции от разработчика: роль, правила, формат. Пользователь их не видит;
- `messages` — диалог из ролей `user` и `assistant`, первое сообщение всегда от `user`.

**Ответ:**
- `content` — массив блоков: `text`, `tool_use` и другие. Читать надо по `type`, а не `content[0].text`;
- `stop_reason` — почему модель остановилась: `end_turn` (закончила), `max_tokens` (обрезано), `tool_use` (хочет вызвать инструмент), `refusal` (отказалась);
- `usage` — `input_tokens` и `output_tokens`, по ним считается цена.

**Ключ API** — только в переменных окружения или secret manager. Вызов идёт **с бэкенда**: если положить ключ во фронтенд, его украдут за минуту.

## Пример: сервис в NestJS

```ts
@Injectable()
export class LlmService {
  private readonly logger = new Logger(LlmService.name);
  private readonly client: Anthropic;

  constructor(config: ConfigService) {
    const apiKey = config.getOrThrow<string>('ANTHROPIC_API_KEY');
    this.client = new Anthropic({
      apiKey,
      timeout: 30_000,
      maxRetries: 2,
    }); // timeout in ms
  }

  async answer(question: string): Promise<string> {
    const res = await this.client.messages.create({
      model: 'claude-sonnet-5-5',
      max_tokens: 1024,
      system:
        'You are a support assistant of an online marketplace. Answer in Russian, briefly.',
      messages: [{ role: 'user', content: question }],
    });
    if (res.stop_reason === 'max_tokens')
      this.logger.warn({
        msg: 'LLM answer truncated',
        usage: res.usage,
      });
    return res.content
      .filter((b): b is Anthropic.TextBlock => b.type === 'text')
      .map((b) => b.text)
      .join('');
  }
}
```

**Почему так:**
1. Клиент создаётся один раз в провайдере, ключ берётся из `ConfigService` — приложение не стартует без него, а не падает на первом запросе.
2. `timeout` задан явно: дефолт SDK — 10 минут, а HTTP-запрос пользователя столько не ждёт.
3. Проверяем `stop_reason`: обрезанный ответ выглядит как нормальный текст, и без проверки баг незаметен. Текст собираем по `type` блока: в `content` могут прийти и другие блоки.

> [!interview] На собесе спросят
> - **«Почему не вызывать LLM прямо с фронтенда?»** Утечёт ключ, нельзя контролировать промпт, лимиты и стоимость. Бэкенд — единственное место, где есть ключ, авторизация и логирование.
> - **«Чем system prompt отличается от user-сообщения?»** System — инструкции разработчика с высоким приоритетом. User — ввод пользователя, которому нельзя доверять.
> - **«Что будет при `stop_reason: max_tokens`?»** Ответ обрезан. Нужно поднять `max_tokens` или сократить задачу, а для JSON — считать ответ невалидным.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Из чего состоит запрос к Messages API?
> - Какие бывают `stop_reason` и что делать с каждым?
> - Почему ключ API нельзя отдавать на фронтенд?
> - Зачем задавать `timeout` у SDK явно?
>
> Ответы — в [[LLM в бэкенде — карточки|карточках]] (колода `ai/llm`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 Как работает LLM\|Как работает LLM]] | [[00 LLM в бэкенде\|LLM в бэкенде]] | [[03 Streaming ответов LLM\|Streaming]] |

**Подробно в документации:**
- [Messages API — Claude Docs](https://platform.claude.com/docs/en/api/messages)
- [Handling stop reasons — Claude Docs](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)

**Связанные темы:**
- [[10 Конфигурация и env в NestJS|Конфигурация и env в NestJS]]
- [[14 Хранение секретов в приложении|Хранение секретов]]
