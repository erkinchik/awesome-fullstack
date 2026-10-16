# DevOps

> [!core] Одной фразой
> Как код попадает от твоего коммита до работающего сервера: история в Git, сборка и проверки в CI, контейнер в Docker и инфраструктура в облаке.

## Темы по порядку

| # | Тема | О чём | Колода |
|---|---|---|---|
| 1 | [[00 Git\|Git]] | merge и rebase, ветвление, конфликты, reset и revert, reflog, conventional commits | `devops/git` |
| 2 | [[00 CI-CD и Docker\|CI/CD и Docker]] | CI/CD, GitHub Actions, образы и слои, multi-stage, Compose, стратегии деплоя, health checks | `devops/cicd` |
| 3 | [[00 AWS\|AWS]] | IAM и STS, EC2, VPC, S3 и RDS, деплой, CDK, Cognito | `devops/aws` |
| 4 | [[00 Nginx\|Nginx]] | reverse proxy для Node, location, upstream, TLS, WebSocket, 502 и 504 | `devops/nginx` |
| 5 | [[00 Observability\|Observability]] | логи, метрики, трейсинг, перцентили, SLO, алерты, разбор инцидента | `devops/observability` |
| 6 | [[00 Kubernetes\|Kubernetes]] | Pod и Deployment, Service и Ingress, probes, ресурсы и HPA, serverless, service mesh | `devops/k8s` |

## Самое важное, если времени нет
Из темы 1 — merge vs rebase и reset vs revert. Из темы 2 — слои Dockerfile, multi-stage и стратегии деплоя. Из темы 3 — IAM-роли.

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "12 DevOps"
WHERE status
GROUP BY status
```

---
**Связано:** [[13 Graceful shutdown|Graceful shutdown в Node.js]] · [[00 Безопасность бэкенда|Безопасность]]

**Назад:** [[00 Старт|Старт]]
