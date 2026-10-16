---
status: 🔴 не начал
---
# Multi-stage сборка Docker

> [!core] Одной фразой
> В одном Dockerfile несколько `FROM`: первый этап собирает приложение со всеми инструментами, а в итоговый образ копируется только результат сборки. Образ получается меньше и безопаснее.

## Как работает

1. Каждый `FROM` начинает новый этап (stage) с чистого базового образа. Этапу можно дать имя: `FROM node:20-alpine AS builder`.
2. `COPY --from=builder` берёт файлы из другого этапа.
3. В итоговый образ попадает только последний этап. Компилятор TypeScript, dev-зависимости и исходники остаются в промежуточных этапах и в production не уходят.

## Пример

```dockerfile
# Stage 1: build with dev dependencies
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: runtime with production dependencies only
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /app/dist ./dist
USER node
CMD ["node", "dist/main.js"]
```

**Почему так:**
1. `builder` ставит все зависимости, включая `typescript` и тестовые библиотеки, потому что они нужны для `npm run build`.
2. `runner` начинается с чистого образа и ставит только production-зависимости (`--omit=dev`).
3. Из `builder` копируется только `dist`. Исходники, dev-зависимости и кэш сборки в итоговый образ не попадают: размер часто падает в несколько раз.
4. Меньше пакетов в образе — меньше уязвимостей, которые найдёт сканер, и быстрее скачивание при деплое.

> [!interview] На собесе спросят
> - **«Зачем multi-stage, если можно удалить лишнее в конце?»** Удаление в последнем `RUN` не уменьшает образ: файлы остаются в предыдущих слоях. Multi-stage просто не переносит их в итоговый образ.
> - **«Можно собрать только один этап?»** Да: `docker build --target builder .`. Так делают, например, отдельный образ для тестов.
> - **«`--only=production` или `--omit=dev`?»** В современных версиях npm флаг `--only=production` устарел, используют `--omit=dev`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое multi-stage сборка и что попадает в итоговый образ?
> - Почему удаление файлов в последнем `RUN` не уменьшает образ?
> - Что даёт маленький образ, кроме экономии места?
>
> Ответы — в [[CI-CD и Docker — карточки|карточках]] (колода `devops/cicd`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Слои Dockerfile и кэш сборки\|Слои и кэш]] | [[00 CI-CD и Docker\|CI/CD и Docker]] | [[06 Docker Compose для локальной разработки\|Docker Compose]] |

**Подробно в справочнике:**
- [[cicd#Multi-Stage Builds|Multi-Stage Builds]]
