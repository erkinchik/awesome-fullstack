---
tags: [карта-бэкенда]
---
# Git

> **Одной фразой:** Git — распределённая система контроля версий: каждый коммит — снимок проекта, ветка — подвижный указатель на коммит, а почти любую «потерю» можно отменить. На собесе проверяют не синтаксис, а понимание, что команда делает с историей и безопасно ли это для коллег.

Для чего используют: совместная работа над кодом, ревью через pull request, откат ошибок, релизы и hotfix'ы, основа любого CI/CD.

## Читай по порядку

1. [[01 Merge и rebase в Git|Merge и rebase — два способа объединить ветки]]
2. [[02 Стратегии ветвления Git|Стратегии ветвления — Git Flow, GitHub Flow, trunk-based]]
3. [[03 Разрешение конфликтов в Git|Разрешение конфликтов]]
4. [[04 Reset revert и restore в Git|Reset, revert и restore — как отменять изменения]]
5. [[05 Cherry-pick в Git|Cherry-pick — перенести один коммит]]
6. [[06 Interactive rebase и переписывание истории|Interactive rebase и правила переписывания истории]]
7. [[07 Reflog и восстановление в Git|Reflog — вернуть потерянные коммиты]]
8. [[08 Conventional Commits и git hooks|Conventional Commits и git hooks]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "12 DevOps/Git"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "12 DevOps/Git"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **1, 2 и 4** — merge vs rebase, стратегии ветвления и отмена изменений спрашивают почти всегда. Потом **7** — как спасти коммиты после ошибки.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[Git — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `devops/git`.

## Материалы
Проверенные ссылки из [awesome-backend](https://github.com/zhashkevych/awesome-backend):
- [Pro Git Book](https://git-scm.com/book/en/v2)
- [Learn Git Branching](https://learngitbranching.js.org/)
- [Oh Shit, Git!?!](https://ohshitgit.com/)
- [Trunk Based Development](https://trunkbaseddevelopment.com/)

---
**Подробно в справочнике:**
- [[git|Git — все детали]]
- [[interview-testing-quality|Testing, Code Quality & Git — фронтенд-справочник]]

**Связанные темы:**
- [[00 CI-CD и Docker|CI/CD и Docker]]

**Назад:** [[00 DevOps|DevOps]]
