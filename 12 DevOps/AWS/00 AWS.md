---
tags: [карта-бэкенда]
---
# AWS

> **Одной фразой:** AWS — облако из управляемых сервисов: серверы, хранилища, базы, сеть и доступы, которые арендуешь вместо своего железа. На собесе бэкендера спрашивают не все двести сервисов, а как собрать из базовых безопасное и отказоустойчивое приложение.

Для чего используют: хостинг бэкенда и баз, хранение файлов, деплой контейнеров и функций, управление доступами, аутентификация пользователей.

## Читай по порядку

1. [[01 Базовые сервисы AWS|Базовые сервисы и типичная архитектура]]
2. [[02 IAM пользователи роли и политики|IAM — пользователи, роли и политики]]
3. [[03 STS и временные credentials|STS — временные credentials и AssumeRole]]
4. [[04 EC2 инстансы и AMI|EC2 — инстансы, AMI и User Data]]
5. [[05 VPC подсети и security groups|VPC — подсети, security groups и NACL]]
6. [[06 S3 и RDS в AWS|S3 и RDS — файлы и данные]]
7. [[07 Деплой приложения в AWS|Деплой — EC2, ECS, Lambda]]
8. [[08 AWS CDK и Infrastructure as Code|AWS CDK и Infrastructure as Code]]
9. [[09 Cognito User Pool и Identity Pool|Cognito — User Pool и Identity Pool]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "12 DevOps/AWS"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "12 DevOps/AWS"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **1, 2, 3 и 5** — архитектура, IAM-роли вместо ключей и security groups спрашивают почти всегда. Потом **7** — как деплоить без простоя.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[AWS — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `devops/aws`.

## Материалы
Проверенные ссылки из [awesome-backend](https://github.com/zhashkevych/awesome-backend):
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [Terraform Up & Running](https://www.terraformupandrunning.com/)

## Связи на карте
**Опирается на:** [[00 CI-CD и Docker|CI-CD и Docker]]

---
**Подробно в справочнике:**
- [[DevOps Table of Contents|DevOps — оглавление справочника]]
- [[AWS Interview Cheatsheet|AWS Interview Cheatsheet]]
- [[AWS IAM and STS|AWS IAM and STS]]
- [[EC2 for Interviews|EC2 for Interviews]]
- [[AWS Deployment Basics|AWS Deployment Basics]]
- [[AWS CDK Guide|AWS CDK Guide]]
- [[AWS Cognito Authentication|AWS Cognito Authentication]]

**Связанные темы:**
- [[00 CI-CD и Docker|CI/CD и Docker]]

**Назад:** [[00 DevOps|DevOps]]
