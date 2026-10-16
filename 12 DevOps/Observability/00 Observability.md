---
tags: [карта-бэкенда]
---
# Observability

> **Одной фразой:** Observability — способность по логам, метрикам и трейсам понять, что происходит внутри работающей системы. На собесе спрашивают, как ты узнаешь о проблеме раньше пользователей и как найдёшь её причину в production.

Для чего используют: дашборды и алерты, поиск медленных запросов, разбор ошибок по логам, отслеживание запроса через несколько сервисов, цели по надёжности (SLO) и разбор инцидентов.

## Читай по порядку

1. [[01 Мониторинг и observability|Мониторинг и observability — три столпа]]
2. [[02 Структурированные логи в Node.js|Структурированные логи в Node.js — pino, request id, что нельзя логировать]]
3. [[03 Метрики и Prometheus|Метрики и Prometheus — counter, gauge, histogram]]
4. [[04 RED USE и перцентили latency|RED, USE и перцентили — почему среднее врёт]]
5. [[05 Распределённый трейсинг и OpenTelemetry|Распределённый трейсинг и OpenTelemetry]]
6. [[06 SLI SLO SLA и error budget|SLI, SLO, SLA и error budget]]
7. [[07 Алертинг по симптомам|Алертинг — по симптомам, а не по причинам]]
8. [[08 Разбор инцидента в production|Разбор инцидента — от алерта до лога]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "12 DevOps/Observability"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "12 DevOps/Observability"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **1, 4 и 6** — три столпа, перцентили и SLO спрашивают почти всегда. Потом **8** — разбор инцидента: это частый вопрос на senior-собесе.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[Observability — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `devops/observability`.

## Материалы
Проверенные ссылки из [awesome-backend](https://github.com/zhashkevych/awesome-backend):
- [Prometheus and Grafana Crash Course](https://youtu.be/9TJx7QTrTyo)
- [OpenTelemetry Crash Course](https://youtu.be/r8UvWSX3KA8)
- [Google SRE Book (free)](https://sre.google/sre-book/table-of-contents/)

## Связи на карте
**Опирается на:** [[00 Node.js|Node.js]] · [[00 CI-CD и Docker|CI-CD и Docker]]

---
**Подробно в справочнике:**
- [[cicd#Monitoring and Alerting Basics|Monitoring and Alerting Basics]]
- [[nodejs#Logging with Winston|Logging with Winston]]
- [[nodejs#Debugging Node.js|Debugging Node.js]]

**Связанные темы:**
- [[09 Health checks liveness и readiness|Health checks]]
- [[11 Мониторинг и back-pressure RabbitMQ|Мониторинг очередей]]
- [[09 Здоровье системы и pre-mortem|Pre-mortem]]
- [[14 Утечки памяти в Node.js|Утечки памяти]]

**Назад:** [[00 DevOps|DevOps]]
