---
status: 🔴 не начал
---
# MCP: Model Context Protocol

> [!core] Одной фразой
> MCP — открытый протокол, по которому AI-приложение подключается к внешним инструментам и данным. Инструмент пишут один раз как MCP-сервер, и им пользуется любой совместимый клиент: Claude, IDE, свой ассистент.

## Как работает

Аналогия — USB: одно стандартное подключение вместо отдельного кабеля под каждое устройство.

**Участники:**
- **Host** — AI-приложение (Claude Desktop, IDE, твой NestJS-ассистент);
- **Client** — коннектор внутри host, держит связь с одним сервером;
- **Server** — сервис, который отдаёт возможности: доступ к БД, CRM, заказам.

Сообщения — JSON-RPC 2.0. Протокол вдохновлён LSP (Language Server Protocol) из мира IDE.

**Что отдаёт сервер:**
- **Tools** — функции, которые вызывает модель (`get_order_status`);
- **Resources** — данные для контекста (документ, схема БД, файл);
- **Prompts** — готовые шаблоны сообщений, которые выбирает пользователь.

**Транспорты:**
- **stdio** — клиент запускает сервер как дочерний процесс и общается через stdin/stdout. Для локальных инструментов;
- **Streamable HTTP** — сервер работает отдельно, клиент шлёт POST на один endpoint, ответ приходит JSON или потоком SSE. Для удалённых серверов.

## Пример: MCP-сервер со статусом заказа

```ts
import { McpServer } from '@modelcontextprotocol/server';
import { StdioServerTransport } from '@modelcontextprotocol/server/stdio';
import * as z from 'zod/v4';

const server = new McpServer({ name: 'orders', version: '1.0.0' });

server.registerTool(
  'get_order_status',
  {
    description:
      "Get status of the current user's order by its number",
    inputSchema: z.object({ orderId: z.string() }),
  },
  async ({ orderId }) => {
    // auth comes from the server, not the model
    const order = await ordersApi.getForCurrentUser(orderId);
    return {
      content: [
        { type: 'text', text: `Order ${orderId}: ${order.status}` },
      ],
    };
  },
);

await server.connect(new StdioServerTransport());
```

**Почему так:**
1. Инструмент описан один раз, и его увидит любой MCP-клиент без отдельной интеграции под каждого. Пример на TypeScript SDK v2; в v1 пакет назывался `@modelcontextprotocol/sdk`.
2. `inputSchema` на zod — клиент получает JSON Schema, а сервер проверяет входные данные.
3. Права проверяет сервер по своей авторизации. Модель передаёт только `orderId` и не решает, чей это заказ.

> [!interview] На собесе спросят
> - **«Чем MCP отличается от обычного tool use?»** Tool use — механизм внутри одного API. MCP — стандарт, как инструменты описываются и подключаются, чтобы один сервер работал с разными клиентами.
> - **«Какие риски безопасности?»** Tools — это выполнение произвольного кода. Нужны согласие пользователя на вызов, минимальные права, OAuth для удалённых серверов. Описания tools от чужого сервера считают недоверенными: через них возможна prompt injection.
> - **«Что проверить у HTTP-сервера?»** Спецификация требует проверять заголовок `Origin` (защита от DNS rebinding), локально слушать только `127.0.0.1` и аутентифицировать все подключения.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое MCP и какую проблему он решает?
> - Чем tools, resources и prompts отличаются друг от друга?
> - Какие транспорты есть в MCP и когда какой?
> - Какие риски безопасности у MCP-серверов?
>
> Ответы — в [[RAG и агенты — карточки|карточках]] (колода `ai/rag`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 AI-агенты и agent loop\|AI-агенты]] | [[00 RAG и агенты\|RAG и агенты]] | [[09 Мультиагентные системы\|Мультиагентные системы]] |

**Подробно в документации:**
- [MCP Specification](https://modelcontextprotocol.io/specification/latest)
- [MCP: Transports](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)
