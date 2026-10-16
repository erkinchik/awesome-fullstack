---
status: 🔴 не начал
---
# OWASP Top 10

> [!core] Одной фразой
> OWASP Top 10 — список десяти самых опасных классов уязвимостей веб-приложений. Его используют как общий язык: «у нас Broken Access Control» понятно любому разработчику и аудитору.

## Как работает

OWASP (Open Worldwide Application Security Project) — некоммерческое сообщество. Раз в несколько лет оно собирает статистику уязвимостей и выпускает новый список. Актуальная версия — **2025**, до неё была 2021.

| # | Категория 2025 | Пример |
|---|---|---|
| A01 | **Broken Access Control** | чужой заказ по `/orders/42`; сюда вошёл и SSRF |
| A02 | **Security Misconfiguration** | пароли по умолчанию, открытый bucket, stack trace в ответе |
| A03 | **Software Supply Chain Failures** | уязвимая или подменённая npm-зависимость |
| A04 | **Cryptographic Failures** | пароли в MD5, данные без TLS |
| A05 | **Injection** | SQL-инъекция, XSS, command injection |
| A06 | **Insecure Design** | нет лимита на попытки ввода кода из SMS |
| A07 | **Authentication Failures** | слабые пароли, нет MFA, credential stuffing |
| A08 | **Software or Data Integrity Failures** | небезопасная десериализация, скрипт с CDN без SRI |
| A09 | **Security Logging and Alerting Failures** | атаку не заметили, потому что её не логировали |
| A10 | **Mishandling of Exceptional Conditions** | при ошибке система «открывается» вместо отказа |

Заучивать список не нужно. Важнее глубоко знать 4–5 пунктов и уметь назвать защиту для каждого.

## Пример: SSRF — сервер ходит туда, куда скажет атакующий

```http
POST /api/avatar/from-url
{ "url": "http://169.254.169.254/latest/meta-data/iam/security-credentials/" }
```

```ts
// ❌ fetches any URL, including internal ones
const res = await fetch(dto.url);

// ✅ allowlist of hosts, only https
const url = new URL(dto.url);
if (url.protocol !== 'https:' || !ALLOWED_HOSTS.has(url.hostname)) {
  throw new BadRequestException('URL is not allowed');
}
```

**Почему так:**
1. Сервер находится внутри сети и видит то, что не видно снаружи: metadata облака, Redis, админки.
2. Адрес `169.254.169.254` отдаёт временные ключи облачного аккаунта. Атакующий получает их ответом своего же запроса.
3. Чёрный список (`localhost`, `127.0.0.1`) легко обойти: другие записи IP, DNS-имя на внутренний адрес, редирект. Поэтому используют белый список.

> [!interview] На собесе спросят
> - **«Какой пункт первый и почему?»** Broken Access Control: его находят чаще всего. Типичный пример — IDOR, когда по чужому id отдают чужие данные.
> - **«Чем 2025 отличается от 2021?»** Появились Supply Chain Failures и Mishandling of Exceptional Conditions, а SSRF вошёл в Broken Access Control.
> - **«Как защищаешься от уязвимых зависимостей?»** `npm audit`, Dependabot или Snyk в CI, lock-файл, обновления по расписанию.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое OWASP Top 10 и зачем его знать?
> - Назови 5 категорий из OWASP Top 10 и пример для каждой.
> - Что такое SSRF и как от него защититься?
>
> Ответы — в [[Безопасность бэкенда — карточки|карточках]] (колода `security`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| — | [[00 Безопасность бэкенда\|Безопасность бэкенда]] | [[02 Контроль доступа RBAC ABAC и IDOR\|Контроль доступа]] |

**Подробно в справочнике:**
- [[security#Q1 — OWASP Top 10|OWASP Top 10]]
- [[interview-general#1. Security Vulnerabilities Overview — OWASP|OWASP глазами фронтенда]]
