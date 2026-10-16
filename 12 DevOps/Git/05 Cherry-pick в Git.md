---
status: 🔴 не начал
---
# Cherry-pick в Git

> [!core] Одной фразой
> `git cherry-pick` берёт изменения одного конкретного коммита и применяет их к текущей ветке как новый коммит с новым SHA. Вся ветка при этом не вливается.

## Как работает

1. Git смотрит, какие изменения внёс выбранный коммит (diff с его родителем).
2. Применяет этот diff к текущей ветке.
3. Создаёт новый коммит с тем же сообщением, но с другим SHA, потому что у него другой родитель.

Варианты:
```bash
git cherry-pick a1b2c3d              # one commit
git cherry-pick a1b2c3d..f6e5d4c     # range, a1b2c3d itself NOT included
git cherry-pick a1b2c3d^..f6e5d4c    # range, a1b2c3d included
git cherry-pick -n a1b2c3d           # apply changes, don't commit yet
git cherry-pick -x a1b2c3d           # add "(cherry picked from commit ...)" to message
```

## Пример: hotfix в старый релиз

```bash
# the bug is fixed on main in commit a1b2c3d
git switch release/1.2
git cherry-pick -x a1b2c3d
# on conflict: fix the file → git add . → git cherry-pick --continue
git push origin release/1.2
```

**Почему так:**
1. В `release/1.2` нужен только фикс, а не все новые фичи из `main`, поэтому `merge` не подходит.
2. `-x` оставляет в сообщении ссылку на исходный коммит: потом видно, откуда пришёл фикс.
3. Если фикс опирается на код, которого нет в релизной ветке, будет конфликт — его разрешают как обычно.

> [!interview] На собесе спросят
> - **«Когда cherry-pick нужен?»** Перенести hotfix в релизную ветку, спасти коммит, сделанный не в ту ветку, взять один полезный коммит из чужой ветки.
> - **«Чем он опасен?»** Получаются дубли: одинаковые изменения в двух коммитах с разными SHA. Если потом смержить ветки, возможны лишние конфликты и путаница в истории.
> - **«Нужна вся ветка — подойдёт cherry-pick?»** Нет. Для целой ветки используют `merge` или `rebase`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что делает `git cherry-pick` и почему у нового коммита другой SHA?
> - В каких ситуациях cherry-pick оправдан?
> - Чем опасен cherry-pick?
>
> Ответы — в [[Git — карточки|карточках]] (колода `devops/git`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Reset revert и restore в Git\|Reset и revert]] | [[00 Git\|Git]] | [[06 Interactive rebase и переписывание истории\|Interactive rebase]] |

**Подробно в справочнике:**
- [[git#git cherry-pick|git cherry-pick]]
- [[interview-testing-quality#17. Git Cherry Pick|Git Cherry Pick]]
