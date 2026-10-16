---
status: 🔴 не начал
---
# CI, Continuous Delivery и Continuous Deployment

> [!core] Одной фразой
> CI автоматически собирает и тестирует каждое изменение. Continuous Delivery вдобавок держит каждую проверенную сборку готовой к релизу, а Continuous Deployment выкатывает её в production без участия человека.

## Как работает

**Continuous Integration (CI)** — разработчики вливают код в общую ветку часто, по несколько раз в день. На каждый push и pull request сервер CI:
1. собирает проект;
2. запускает линтер, проверку типов и тесты;
3. сообщает результат прямо в pull request.

Цель — найти проблему через минуты после коммита, а не через неделю на релизе.

**Continuous Delivery** — каждое изменение, прошедшее CI, автоматически собирается в артефакт (например, Docker-образ) и выкатывается на staging. В production его отправляет человек одной кнопкой.

**Continuous Deployment** — та же цепочка, но без кнопки: прошли все проверки — изменение само уходит в production.

```
commit → build + tests → deploy to staging → [manual approval] → production
         └── CI ──┘                              ↑
                         Continuous Delivery stops here;
                         Continuous Deployment skips the gate
```

## Пример: что нужно для каждого уровня

| Уровень | Что автоматизировано | Что нужно команде |
|---|---|---|
| CI | сборка и тесты на каждый коммит | быстрые надёжные тесты |
| Continuous Delivery | + артефакт и деплой на staging | staging, похожий на production |
| Continuous Deployment | + деплой в production | высокое покрытие тестами, feature flags, мониторинг и быстрый откат |

**Почему так:**
1. Каждый следующий уровень убирает ручной шаг и поэтому требует больше доверия к автоматическим проверкам.
2. Без хорошего мониторинга Continuous Deployment опасен: ошибку в production никто не заметит вовремя.
3. Большинство компаний останавливаются на Continuous Delivery и оставляют ручное подтверждение релиза.

> [!interview] На собесе спросят
> - **«Что значит "у нас CD"?»** Уточни, какое из двух: Delivery (в production по кнопке) или Deployment (в production автоматически). Это частая ловушка.
> - **«Есть CI-сервер — значит, есть CI?»** Нет. CI — практика частой интеграции. Если ветки живут неделями, сервер просто проверяет их раз в неделю (см. [[02 Стратегии ветвления Git|стратегии ветвления]]).
> - **«Что нужно для Continuous Deployment?»** Тесты, которым доверяешь, feature flags, мониторинг с алертами и откат за минуты.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем Continuous Integration отличается от Continuous Delivery и Continuous Deployment?
> - Где в пайплайне останавливается Continuous Delivery?
> - Что нужно команде, чтобы перейти на Continuous Deployment?
> - Почему CI-сервер ещё не означает, что в команде есть CI?
>
> Ответы — в [[CI-CD и Docker — карточки|карточках]] (колода `devops/cicd`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| — | [[00 CI-CD и Docker\|CI/CD и Docker]] | [[02 Пайплайн в GitHub Actions\|GitHub Actions]] |

**Подробно в справочнике:**
- [[cicd#CI vs CD|CI vs CD]]
- [[interview-testing-quality#Definitions|CI/CD — Definitions]]
