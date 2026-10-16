---
tags: [карта-бэкенда]
---
# CI/CD и Docker

> **Одной фразой:** CI/CD — конвейер, который на каждый коммит проверяет код, собирает его в Docker-образ и выкатывает без простоя. На собесе спрашивают, как устроен этот путь от коммита до production и что может сломаться по дороге.

Для чего используют: автоматические проверки pull request'ов, воспроизводимые сборки, одинаковое окружение на ноутбуке и на сервере, деплой без простоя и быстрый откат.

## Читай по порядку

1. [[01 CI Continuous Delivery и Deployment|CI, Continuous Delivery и Continuous Deployment]]
2. [[02 Пайплайн в GitHub Actions|Пайплайн в GitHub Actions — этапы, jobs, steps]]
3. [[03 Docker образ и контейнер|Docker — образ, контейнер и чем он легче VM]]
4. [[04 Слои Dockerfile и кэш сборки|Слои Dockerfile и кэш сборки]]
5. [[05 Multi-stage сборка Docker|Multi-stage сборка — маленький образ]]
6. [[06 Docker Compose для локальной разработки|Docker Compose для локальной разработки]]
7. [[07 Стратегии деплоя rolling blue-green canary|Стратегии деплоя — rolling, blue-green, canary]]
8. [[08 Переменные окружения и секреты|Переменные окружения и секреты]]
9. [[09 Health checks liveness и readiness|Health checks — liveness и readiness]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "12 DevOps/CI-CD и Docker"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "12 DevOps/CI-CD и Docker"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **1, 3, 4 и 7** — CI vs CD, образ и контейнер, кэш слоёв и стратегии деплоя спрашивают почти всегда. Потом **9** — health checks.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[CI-CD и Docker — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `devops/cicd`.

## Материалы
Проверенные ссылки из [awesome-backend](https://github.com/zhashkevych/awesome-backend):
- [Learn Docker in 12 Minutes 🐳](https://youtu.be/YFl2mCHdv24)
- [Основы Docker. Большой практический выпуск](https://youtu.be/QF4ZF857m44)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [The Twelve-Factor App](https://12factor.net/)

## Связи на карте
**Опирается на:** [[00 Git|Git]] · [[00 Операционные системы|Операционные системы]]

---
**Подробно в справочнике:**
- [[cicd|CI/CD и Docker — все детали]]

**Связанные темы:**
- [[00 Git|Git]]
- [[00 AWS|AWS]]
- [[13 Graceful shutdown|Graceful shutdown]]

**Назад:** [[00 DevOps|DevOps]]
