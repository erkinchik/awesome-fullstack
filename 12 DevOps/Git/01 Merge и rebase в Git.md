---
status: 🔴 не начал
---
# Merge и rebase в Git

> [!core] Одной фразой
> Оба способа переносят изменения одной ветки в другую. `merge` создаёт коммит слияния и сохраняет историю как есть, а `rebase` переписывает твои коммиты поверх чужих и делает историю линейной.

## Как работает

**Merge** берёт две ветки и создаёт **merge-коммит с двумя родителями**. Старые коммиты не меняются, видно, когда ветка ответвилась и когда вернулась.

```
main:     A──B──C──────M
               \      /
feature:        D──E─┘
```

**Rebase** берёт твои коммиты `D` и `E` и **заново применяет** их поверх `C`. Получаются новые коммиты `D'` и `E'` с теми же изменениями, но с **новыми SHA**.

```
main:     A──B──C
                 \
feature:          D'──E'
```

**Fast-forward.** Если в `main` с момента ответвления не было новых коммитов, `merge` просто передвигает указатель `main` вперёд, без merge-коммита. Флаг `--no-ff` заставляет всё равно создать merge-коммит, `--ff-only` запрещает всё, кроме fast-forward.

**Золотое правило:** не делай rebase коммитов, которые уже запушены в общую ветку. Коротко: «rebase — для локального, merge — для общего».

## Пример: обычный рабочий цикл

```bash
git switch feature/login
git fetch origin
git rebase origin/main          # replay my commits on top of fresh main
git push --force-with-lease     # my branch only: SHAs changed after rebase

git switch main
git merge --no-ff feature/login # keep a visible merge commit for the feature
```

**Почему так:**
1. Пока ветка твоя, `rebase` держит её свежей без лишних merge-коммитов вида «Merge main into feature».
2. После `rebase` у коммитов новые SHA, поэтому обычный `push` отклоняется. `--force-with-lease` перезапишет ветку, только если на сервере никто ничего не добавил после твоего последнего `fetch`.
3. Готовую фичу вливают через `merge`: история общей ветки не переписывается.

> [!interview] На собесе спросят
> - **«Почему нельзя ребейзить общую ветку?»** У коллег остались старые коммиты `D` и `E`, а у тебя — новые `D'` и `E'` с теми же изменениями. При следующем pull история задваивается и появляются конфликты.
> - **«Чем `git pull` отличается от `git fetch`?»** `fetch` только скачивает изменения в `origin/*` и ничего не трогает. `pull` = `fetch` + `merge` (или `rebase`, если `pull.rebase = true`).
> - **«Что лучше для `git bisect` и чтения `git log`?»** Линейная история после rebase: меньше merge-коммитов, проще найти, где сломалось.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем `merge` отличается от `rebase`?
> - Почему нельзя делать rebase общей ветки?
> - Что такое fast-forward и зачем флаг `--no-ff`?
> - Чем `git pull` отличается от `git fetch`?
>
> Ответы — в [[Git — карточки|карточках]] (колода `devops/git`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| — | [[00 Git\|Git]] | [[02 Стратегии ветвления Git\|Стратегии ветвления]] |

**Подробно в справочнике:**
- [[git#git merge vs git rebase|git merge vs git rebase]]
- [[interview-testing-quality#16. Git Rebase vs Merge|Git Rebase vs Merge]]
- [[interview-testing-quality#18. Git Fetch vs Git Pull|Git Fetch vs Git Pull]]
