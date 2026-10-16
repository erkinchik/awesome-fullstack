---
tags: [карта-бэкенда]
---
# Kubernetes

> **Одной фразой:** Kubernetes — оркестратор контейнеров: ты описываешь желаемое состояние сервиса в YAML, а кластер сам размещает поды, перезапускает упавшие, обновляет версии и масштабирует их. Бэкенд-разработчику нужно понимать, как его сервис в нём живёт, а не как администрировать кластер.

Для чего используют: деплой многих сервисов на парк серверов, обновления без простоя, service discovery, автомасштабирование, единая платформа для команд. Рядом — serverless как другой способ не думать о серверах.

## Читай по порядку

1. [[01 Зачем нужен Kubernetes|Зачем нужен Kubernetes — desired state, control plane и узлы]]
2. [[02 Pod Deployment и ReplicaSet|Pod, Deployment и ReplicaSet — rolling update и откат]]
3. [[03 Service Ingress и сеть в Kubernetes|Service, Ingress и сеть — как трафик доходит до пода]]
4. [[04 ConfigMap Secret и переменные окружения|ConfigMap и Secret — конфигурация и секреты]]
5. [[05 Probes и graceful shutdown в Kubernetes|Probes и graceful shutdown — деплой без ошибок]]
6. [[06 Ресурсы и автомасштабирование|Ресурсы и автомасштабирование — requests, limits, HPA]]
7. [[07 Serverless и AWS Lambda|Serverless и AWS Lambda — cold start и лимиты]]
8. [[08 Service mesh|Service mesh — sidecar, mTLS, retries]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "12 DevOps/Kubernetes"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "12 DevOps/Kubernetes"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **2, 3, 5 и 6** — Deployment и rolling update, Service и Ingress, probes с остановкой пода и requests/limits спрашивают почти всегда. Потом **7** — когда serverless, а когда контейнер.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[Kubernetes — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `devops/k8s`.

## Материалы
В [awesome-backend](https://github.com/zhashkevych/awesome-backend) отдельных материалов по Kubernetes нет, поэтому оттуда — карта экосистемы и GitOps, остальное — официальные туториалы:
- [CNCF Landscape](https://landscape.cncf.io/)
- [Argo CD Documentation](https://argo-cd.readthedocs.io/)
- [Kubernetes Basics — интерактивный туториал](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
- [Kubernetes Concepts](https://kubernetes.io/docs/concepts/)

## Связи на карте
**Опирается на:** [[00 CI-CD и Docker|CI-CD и Docker]] · [[00 Сети|Сети]]

---
**Подробно в справочнике:**
- [[cicd#Kubernetes Basics|Kubernetes Basics]]

**Связанные темы:**
- [[00 Nginx|Nginx]]
- [[00 AWS|AWS]]
- [[00 Observability|Observability]]
- [[13 Graceful shutdown|Graceful shutdown]]

**Назад:** [[00 DevOps|DevOps]]
