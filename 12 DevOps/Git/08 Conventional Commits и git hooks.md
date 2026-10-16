---
status: 🔴 не начал
---
# Conventional Commits и git hooks

> [!core] Одной фразой
> Conventional Commits — договорённость писать сообщения коммитов в формате `type(scope): description`, чтобы их понимали и люди, и инструменты. Git hooks с Husky и commitlint проверяют это автоматически перед коммитом.

## Как работает

**Формат:**
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**Основные типы:** `feat` — новая функциональность, `fix` — исправление бага. Остальные — `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `chore` — версию не меняют.

**Связь с SemVer** (`MAJOR.MINOR.PATCH`):
- `fix` → PATCH (`1.4.2` → `1.4.3`);
- `feat` → MINOR (`1.4.2` → `1.5.0`);
- `!` после типа или футер `BREAKING CHANGE:` → MAJOR (`1.4.2` → `2.0.0`).

**Git hooks** — скрипты, которые Git запускает на событиях: `pre-commit` перед созданием коммита, `commit-msg` для проверки сообщения, `pre-push` перед отправкой. Сами по себе они лежат в `.git/hooks/` и не попадают в репозиторий. **Husky** хранит их в `.husky/` под контролем версий и включает у всех после `npm install`.

## Пример: проверки перед коммитом

```bash
# .husky/pre-commit
npx lint-staged

# .husky/commit-msg
npx --no -- commitlint --edit "$1"
```

```json
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"]
  }
}
```

```
feat(auth)!: drop session cookies in favour of JWT

BREAKING CHANGE: clients must send the Authorization header
```

**Почему так:**
1. `lint-staged` запускает линтер только на файлах из staging, поэтому хук работает секунды, а не минуты.
2. `commitlint` в хуке `commit-msg` не даст закоммитить сообщение вроде `fixed stuff`.
3. По таким сообщениям `semantic-release` сам вычисляет следующую версию и собирает changelog.

> [!interview] На собесе спросят
> - **«Зачем Conventional Commits?»** Читаемый `git log`, автоматическая версия по SemVer и changelog, понятный смысл изменений на ревью.
> - **«Хуки заменяют CI?»** Нет. Локальный хук можно пропустить через `git commit --no-verify`, поэтому те же проверки обязательно повторяют в CI.
> - **«Зачем Husky, если хуки есть в Git?»** Чтобы хуки лежали в репозитории и одинаково работали у всей команды без ручной настройки.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как выглядит сообщение по Conventional Commits?
> - Какой коммит поднимает MAJOR, MINOR и PATCH версию?
> - Зачем нужен Husky и что делает lint-staged?
> - Почему хуки не заменяют проверки в CI?
>
> Ответы — в [[Git — карточки|карточках]] (колода `devops/git`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 Reflog и восстановление в Git\|Reflog]] | [[00 Git\|Git]] | — |

**Подробно в справочнике:**
- [[git#Conventional Commits|Conventional Commits]]
- [[git#Pre-commit Hooks|Pre-commit Hooks]]
- [[interview-testing-quality#19. Why Husky is Useful|Why Husky is Useful]]
- [[cicd#Semantic Versioning|Semantic Versioning]]
