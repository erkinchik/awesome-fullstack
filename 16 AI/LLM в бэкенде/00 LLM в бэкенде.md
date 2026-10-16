---
tags: [карта-бэкенда]
---
# LLM в бэкенде

> **Одной фразой:** LLM для бэкенда — это внешний API, который по тексту генерирует текст, JSON или вызовы твоих функций. На собесе проверяют, умеешь ли ты встроить его в продукт надёжно, безопасно и с понятной стоимостью.

Для чего используют: AI-ассистент поддержки, умный поиск (разбор запроса в фильтры), извлечение данных из текста, классификация и модерация, генерация описаний товаров.

## Читай по порядку

1. [[01 Как работает LLM|Как работает LLM — токены, контекст, галлюцинации]]
2. [[02 LLM API в Node.js|LLM API в Node.js — запрос, ответ, stop reasons]]
3. [[03 Streaming ответов LLM|Streaming ответов — SSE до браузера и отмена]]
4. [[04 Structured outputs и JSON|Structured outputs — надёжный JSON и zod]]
5. [[05 Function calling и tool use|Function calling и tool use — цикл и безопасность]]
6. [[06 Промпт-инжиниринг для бэкенда|Промпт-инжиниринг — разделы, примеры, версии]]
7. [[07 Стоимость задержка и кэширование LLM|Стоимость, задержка и кэширование]]
8. [[08 Надёжность и безопасность LLM|Надёжность и безопасность — injection, PII, логи]]
9. [[09 Оценка качества LLM evals|Evals — как проверить качество]]
10. [[10 AI-assisted coding|AI-assisted coding — как работать с ассистентами]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "16 AI/LLM в бэкенде"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "16 AI/LLM в бэкенде"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **2, 3, 5 и 7** — API, streaming, tool use и стоимость спрашивают почти всегда. Потом **8** — prompt injection: это частый follow-up, если в резюме есть AI-ассистент.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[LLM в бэкенде — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `ai/llm`.

## Материалы
В [awesome-backend](https://github.com/zhashkevych/awesome-backend) материалов по LLM нет, поэтому ссылки — из официальных источников:
- [Build with Claude — документация Anthropic](https://platform.claude.com/docs/en/build-with-claude/overview)
- [OpenAI API — документация](https://platform.openai.com/docs)
- [AI Engineer Roadmap — roadmap.sh](https://roadmap.sh/ai-engineer)

## Связи на карте
**Опирается на:** [[00 Node.js|Node.js]] · [[00 NestJS|NestJS]] · [[00 Real-time и WebSockets|Real-time]]

---
**Подробно в документации:**
- [Messages API — Claude Docs](https://platform.claude.com/docs/en/api/messages)
- [Tool use with Claude — Claude Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)

**Связанные темы:**
- [[00 RAG и агенты|RAG и агенты]]
- [[00 Observability|Observability]]
- [[00 Безопасность бэкенда|Безопасность бэкенда]]

**Назад:** [[00 AI|AI]]
