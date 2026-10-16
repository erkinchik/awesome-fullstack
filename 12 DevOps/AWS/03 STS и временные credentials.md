---
status: 🔴 не начал
---
# STS и временные credentials

> [!core] Одной фразой
> STS (Security Token Service) выдаёт временные credentials: ключ, секрет и session token, которые сами перестают работать через заданное время. Через него «надевают» роль: из другого аккаунта, из CI или через внешний identity provider.

## Как работает

1. Кто-то вызывает `AssumeRole` (или `AssumeRoleWithWebIdentity` для OIDC).
2. STS проверяет **trust policy** роли: кому разрешено её брать.
3. Если разрешено — возвращает `AccessKeyId`, `SecretAccessKey`, `SessionToken` и время истечения. По умолчанию сессия живёт 1 час, максимум задаётся в настройках роли (до 12 часов).
4. Запросы с этими credentials получают права роли.

**У роли две политики:** trust policy — **кто** может взять роль; permissions policy — **что** можно делать с ней.

Где используют:
- **Cross-account** — сервис из аккаунта A работает с ресурсами аккаунта B;
- **Федерация** — вход через корпоративный SSO или внешний identity provider;
- **CI/CD** — GitHub Actions получает роль через OIDC без хранения ключей.

## Пример: деплой из GitHub Actions без ключей

```yaml
permissions:
  id-token: write   # allow the job to request an OIDC token
  contents: read

steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789012:role/DeployRole
      aws-region: eu-central-1
  - run: aws sts get-caller-identity   # shows the assumed role
```

**Почему так:**
1. GitHub выдаёт job'у OIDC-токен, подписанный GitHub.
2. Action обменивает его через `AssumeRoleWithWebIdentity` на временные credentials роли `DeployRole`.
3. Trust policy роли разрешает это только конкретному репозиторию (и, например, ветке `main`).
4. В GitHub Secrets нет долгоживущих ключей AWS, которые могли бы утечь.

> [!interview] На собесе спросят
> - **«Почему временные credentials безопаснее?»** Утёкший ключ перестанет работать сам через час. Постоянный ключ действует, пока его кто-то не заметит и не отзовёт.
> - **«Как проверить, под кем ты работаешь в CLI?»** `aws sts get-caller-identity` — показывает аккаунт и ARN пользователя или роли.
> - **«Как дать доступ к ресурсам другого аккаунта?»** Роль в аккаунте B с trust policy на аккаунт A; сервис из A вызывает `AssumeRole`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что делает STS и что возвращает `AssumeRole`?
> - Чем trust policy роли отличается от permissions policy?
> - Как задеплоить из GitHub Actions в AWS без хранения ключей?
> - Почему временные credentials безопаснее постоянных?
>
> Ответы — в [[AWS — карточки|карточках]] (колода `devops/aws`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 IAM пользователи роли и политики\|IAM]] | [[00 AWS\|AWS]] | [[04 EC2 инстансы и AMI\|EC2]] |

**Подробно в справочнике:**
- [[AWS IAM and STS#STS (Security Token Service)|STS (Security Token Service)]]
- [[AWS IAM and STS#Common CLI examples|Common CLI examples]]
