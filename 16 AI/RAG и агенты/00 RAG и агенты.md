---
tags: [карта-бэкенда]
---
# RAG и агенты

> **Одной фразой:** RAG подключает к LLM поиск по твоим данным, чтобы модель отвечала по фактам, а агенты дают ей инструменты и цикл, чтобы она сама выполняла задачи из нескольких шагов.

Для чего используют: умный (семантический) поиск по каталогу, ассистент поддержки и покупок, ответы по базе знаний со ссылками на источники, автоматизация задач через инструменты.

## Читай по порядку

1. [[01 Embeddings и векторы|Embeddings и векторы — поиск по смыслу]]
2. [[02 Векторный поиск и pgvector|Векторный поиск и pgvector — ANN-индексы]]
3. [[03 Как устроен RAG|Как устроен RAG — retrieve, augment, generate]]
4. [[04 Chunking и индексация документов|Chunking и индексация — как готовить данные]]
5. [[05 Гибридный поиск и reranking|Гибридный поиск и reranking]]
6. [[06 Оценка качества RAG|Оценка качества RAG — метрики и golden set]]
7. [[07 AI-агенты и agent loop|AI-агенты и agent loop]]
8. [[08 MCP Model Context Protocol|MCP — стандарт подключения инструментов]]
9. [[09 Мультиагентные системы|Мультиагентные системы — паттерны]]
10. [[10 AI-ассистент в продакшене|AI-ассистент в продакшене — разбор целиком]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "16 AI/RAG и агенты"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "16 AI/RAG и агенты"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **1, 3, 7 и 10** — embeddings, устройство RAG, агенты и разбор ассистента целиком. Если в резюме есть умный поиск, добавь **2 и 5**.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[RAG и агенты — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `ai/rag`.

## Материалы
Проверенная ссылка из [awesome-backend](https://github.com/zhashkevych/awesome-backend) и официальные источники:
- [What is a Vector Database? (Pinecone)](https://www.pinecone.io/learn/vector-database/)
- [Building effective agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents)
- [Model Context Protocol — документация](https://modelcontextprotocol.io)
- [pgvector](https://github.com/pgvector/pgvector)

## Связи на карте
**Опирается на:** [[00 LLM в бэкенде|LLM в бэкенде]] · [[00 PostgreSQL|PostgreSQL]]

---
**Связанные темы:**
- [[05 Function calling и tool use|Tool use]]
- [[09 Оценка качества LLM evals|Evals]]
- [[01 Elasticsearch и полнотекстовый поиск|Elasticsearch]]
- [[02 Dual write и Outbox pattern|Outbox]]

**Назад:** [[00 AI|AI]]
