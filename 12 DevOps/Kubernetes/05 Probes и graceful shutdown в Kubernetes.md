---
status: 🔴 не начал
---
# Probes и graceful shutdown в Kubernetes

> [!core] Одной фразой
> Probes говорят kubelet'у, когда контейнер перезапустить и когда слать ему трафик. При остановке под получает SIGTERM и `terminationGracePeriodSeconds` на то, чтобы доделать запросы, а потом его убивает SIGKILL.

## Как работает

Что проверяют `/health/live` и `/health/ready`, разобрано в [[09 Health checks liveness и readiness|Health checks]]. Здесь — как это настроить в манифесте.

- **startupProbe** — пока не прошла, liveness и readiness не запускаются. Нужна для медленного старта (миграции, прогрев).
- **livenessProbe** — `failureThreshold` провалов подряд (по умолчанию 3) → контейнер перезапускается.
- **readinessProbe** — провал → под убирают из endpoints Service, трафик на него не идёт.

**Остановка пода** (деплой, scale down, эвакуация узла):
1. Под помечается `Terminating`. **Параллельно** control plane начинает убирать его из endpoints — это занимает какое-то время.
2. kubelet запускает хук `preStop`, если он есть.
3. Процесс с PID 1 получает **SIGTERM**.
4. Через `terminationGracePeriodSeconds` (по умолчанию 30 с, время `preStop` входит в него) — **SIGKILL**.

**Ловушка:** шаги 1 и 3 идут одновременно. Если Node сразу закроет сервер, Ingress и kube-proxy ещё секунду-две шлют запросы на под, и клиенты получают ошибки соединения.

## Пример

```yaml
spec:
  terminationGracePeriodSeconds: 40
  containers:
    - name: api
      startupProbe:
        httpGet: { path: /health/live, port: 3000 }
        periodSeconds: 5
        failureThreshold: 24          # up to 2 minutes to start
      livenessProbe:
        httpGet: { path: /health/live, port: 3000 }
        periodSeconds: 10
      readinessProbe:
        httpGet: { path: /health/ready, port: 3000 }
        periodSeconds: 5
      lifecycle:
        preStop:
          exec: { command: ["sleep", "10"] }   # wait until endpoints are updated
```

**Почему так:**
1. `preStop: sleep 10` даёт балансировщикам время убрать под, пока сервер ещё принимает запросы. Нужен `sleep` в образе; в новых версиях есть встроенный `preStop.sleep`.
2. После SIGTERM Node делает graceful shutdown (см. [[13 Graceful shutdown|Graceful shutdown]]): `server.close()`, ждёт запросы, закрывает пул базы.
3. `terminationGracePeriodSeconds: 40` = 10 с `preStop` + до 30 с на завершение. Иначе SIGKILL оборвёт длинные запросы.
4. В `CMD` — exec-форма `["node", "dist/main.js"]`, иначе SIGTERM получит `npm` или `sh`, а не Node.

> [!interview] На собесе спросят
> - **«Зачем startupProbe, если есть initialDelaySeconds?»** Задержка одна на все запуски. StartupProbe ждёт ровно столько, сколько нужно, и потом включает быструю liveness.
> - **«При деплое бывают 502, хотя есть graceful shutdown — почему?»** Удаление из endpoints и SIGTERM идут параллельно. Помогает `preStop` с паузой перед закрытием сервера.
> - **«Что будет, если не уложиться в grace period?»** kubelet пришлёт SIGKILL, незавершённые запросы и задачи оборвутся.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем startup, liveness и readiness probe отличаются по последствиям провала?
> - Что происходит по шагам, когда Kubernetes останавливает под?
> - Почему при деплое бывают ошибки, даже если сервис обрабатывает SIGTERM?
> - Как выбрать `terminationGracePeriodSeconds`?
>
> Ответы — в [[Kubernetes — карточки|карточках]] (колода `devops/k8s`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 ConfigMap Secret и переменные окружения\|ConfigMap и Secret]] | [[00 Kubernetes\|Kubernetes]] | [[06 Ресурсы и автомасштабирование\|Ресурсы и HPA]] |

**Подробно в документации:**
- [Pod Lifecycle — Termination of Pods](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination)
- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)

**Связанные темы:**
- [[13 Graceful shutdown|Graceful shutdown]]
- [[09 Health checks liveness и readiness|Health checks]]
