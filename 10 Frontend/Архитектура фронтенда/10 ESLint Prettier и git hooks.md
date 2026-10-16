---
status: 🔴 не начал
---
# ESLint, Prettier, git hooks и code review

> [!core] Одной фразой
> ESLint ищет ошибки и плохие паттерны, Prettier форматирует код, а git hooks и CI запускают их автоматически. Тогда на code review обсуждают логику и архитектуру, а не отступы.

## Как работает

- **ESLint** — статический анализ: неиспользуемые переменные, `==` вместо `===`, нарушенные правила хуков, запрещённые импорты. Многие правила умеет исправлять сам (`--fix`).
- **Prettier** — только форматирование: отступы, кавычки, переносы. Логику не меняет. Конфликтующие правила форматирования в ESLint выключает `eslint-config-prettier`.
- **Style guide** (например, Airbnb) — набор договорённостей, оформленный как конфиг ESLint.
- **Git hooks** — скрипты на события git: `pre-commit`, `commit-msg`, `pre-push`. Сами по себе лежат в `.git/hooks` и не попадают в репозиторий.
- **Husky** хранит хуки в `.husky/` внутри репозитория, поэтому у всей команды одинаковые проверки.
- **lint-staged** запускает линтер только на файлах, добавленных в коммит, поэтому хук работает быстро.
- **CI** повторяет те же проверки: хук можно пропустить через `--no-verify`, а CI — нет.

## Пример

```json
// package.json
{
  "scripts": { "prepare": "husky" },
  "lint-staged": {
    "*.{ts,tsx,vue}": ["eslint --fix", "prettier --write"],
    "*.{css,scss,md}": ["prettier --write"]
  }
}
```

```sh
# .husky/pre-commit
npx lint-staged

# .husky/commit-msg
npx commitlint --edit "$1"
```

**Почему так:**
1. `prepare` срабатывает после `npm install`, и Husky подключает хуки у каждого разработчика без ручной настройки.
2. Перед коммитом проверяются только изменённые файлы, а не весь проект.
3. `commitlint` проверяет формат сообщения (`feat:`, `fix:`), и по истории можно автоматически собрать changelog.
4. Ревьюер видит уже отформатированный код без очевидных ошибок и смотрит на суть.

> [!interview] На собесе спросят
> - **«ESLint или Prettier?»** Оба: ESLint отвечает за качество кода, Prettier — за форматирование. Чтобы они не спорили, подключают `eslint-config-prettier`.
> - **«Зачем линтер в CI, если есть pre-commit?»** Хук локальный, его можно пропустить или не установить. CI — обязательная проверка перед merge.
> - **«На что смотреть в code review?»** Корректность, границы модулей, читаемость, тесты на важную логику, лишняя сложность (KISS, YAGNI). Стиль проверяют инструменты, а не человек.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем ESLint отличается от Prettier?
> - Зачем Husky и lint-staged?
> - Зачем запускать линтер в CI, если он уже есть в pre-commit?
> - На что смотреть в code review, если стиль проверяют инструменты?
>
> Ответы — в [[Архитектура фронтенда — карточки|карточках]] (колода `frontend/arch`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[09 Vite и почему он быстрый\|Vite]] | [[00 Архитектура фронтенда\|Архитектура фронтенда]] | [[11 Agile и Scrum\|Agile и Scrum]] |

**Подробно в справочнике:**
- [[interview-testing-quality#13. Clean Code Tools — Git Hooks, ESLint, Prettier, SonarLint|Clean Code Tools — Git Hooks, ESLint, Prettier, SonarLint]]
- [[interview-testing-quality#6. Style Guides — Airbnb|Style Guides — Airbnb]]
- [[interview-testing-quality#19. Why Husky is Useful|Why Husky is Useful]]
- [[interview-testing-quality#7. CI/CD|CI/CD]]
