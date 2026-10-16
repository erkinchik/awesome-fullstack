---
status: 🔴 не начал
---
# Пайплайн в GitHub Actions

> [!core] Одной фразой
> Пайплайн — цепочка этапов от коммита до деплоя: проверки, сборка, деплой. В GitHub Actions он описывается YAML-файлом в `.github/workflows/`: workflow состоит из jobs, job — из steps.

## Как работает

**Типичные этапы:** установка зависимостей → линтер и проверка типов → unit- и интеграционные тесты → сборка артефакта → деплой на staging → деплой в production. Дешёвые и быстрые проверки идут первыми, чтобы падать как можно раньше (fail fast).

**Понятия GitHub Actions:**
- **workflow** — файл `.yml`, запускается событием из `on:` (push, pull_request, расписание, ручной запуск);
- **job** — набор шагов на отдельной машине (**runner**). Jobs по умолчанию идут параллельно, `needs:` задаёт порядок;
- **step** — команда (`run:`) или готовое действие (`uses:`).

## Пример

```yaml
# .github/workflows/ci.yml
name: CI
on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npm run lint && npm run type-check
      - run: npm test

  deploy:
    needs: test                          # only after tests pass
    if: github.ref == 'refs/heads/main'  # not for pull requests
    runs-on: ubuntu-latest
    environment: production              # can require a manual approval
    steps:
      - run: ./deploy.sh
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

**Почему так:**
1. `npm ci` ставит зависимости строго по `package-lock.json` и падает, если lock-файл не совпадает с `package.json`. Сборка воспроизводима.
2. `cache: npm` сохраняет кэш npm между запусками, установка идёт быстрее.
3. `needs: test` не даст задеплоить код, который не прошёл тесты. `if:` ограничивает деплой веткой `main`.
4. `environment: production` с правилом required reviewers — это и есть ручная кнопка Continuous Delivery.

> [!interview] На собесе спросят
> - **«Почему `npm ci`, а не `npm install`?»** `npm install` может обновить lock-файл и поставить другие версии. `npm ci` удаляет `node_modules` и ставит точно то, что записано в lock-файле.
> - **«Как ускорить пайплайн?»** Кэш зависимостей и слоёв Docker, параллельные jobs, быстрые проверки первыми.
> - **«Как хранить токены для деплоя?»** В GitHub Secrets: они зашифрованы и маскируются в логах. В YAML и в репозиторий их не пишут.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Из каких этапов состоит типичный CI/CD-пайплайн и почему быстрые проверки идут первыми?
> - Что такое workflow, job и step в GitHub Actions?
> - Почему в CI используют `npm ci`, а не `npm install`?
> - Как не дать задеплоить код, который не прошёл тесты?
>
> Ответы — в [[CI-CD и Docker — карточки|карточках]] (колода `devops/cicd`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 CI Continuous Delivery и Deployment\|CI и CD]] | [[00 CI-CD и Docker\|CI/CD и Docker]] | [[03 Docker образ и контейнер\|Образ и контейнер]] |

**Подробно в справочнике:**
- [[cicd#GitHub Actions & GitLab CI|GitHub Actions & GitLab CI]]
- [[interview-testing-quality#CI Pipeline — typical stages|CI Pipeline — typical stages]]
