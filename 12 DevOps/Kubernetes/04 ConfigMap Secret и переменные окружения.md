---
status: 🔴 не начал
---
# ConfigMap, Secret и переменные окружения

> [!core] Одной фразой
> ConfigMap хранит обычную конфигурацию, Secret — пароли и ключи. Оба подставляются в под как переменные окружения или файлы, поэтому один и тот же образ работает в любом окружении.

## Как работает

- **ConfigMap** — пары «ключ → значение» для несекретных настроек: `LOG_LEVEL`, адреса сервисов, feature flags. Ограничение — 1 МиБ.
- **Secret** — то же самое для чувствительных данных: `DATABASE_URL`, `JWT_SECRET`, TLS-сертификаты.

**Два способа подключить:**
1. **Переменные окружения** (`env`, `envFrom`) — читаются один раз при старте контейнера. Изменил ConfigMap — нужен перезапуск: `kubectl rollout restart deployment/api`.
2. **Файлы в volume** — kubelet со временем обновляет смонтированные файлы сам, без рестарта. Исключение — монтирование через `subPath`: оно обновлений не получает.

**Secret — это не шифрование.** Значения в манифесте закодированы в base64, а в etcd по умолчанию лежат незашифрованными. Кто может читать Secrets через API или создавать поды в namespace, тот может их прочитать. Что делают:
- включают шифрование etcd (encryption at rest) и ограничивают доступ через RBAC;
- не коммитят Secret-манифесты в git;
- держат секреты во внешнем менеджере (AWS Secrets Manager, Vault) и синхронизируют их в кластер через External Secrets Operator или Secrets Store CSI Driver.

## Пример

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
data:
  LOG_LEVEL: info
  ORDERS_URL: http://orders:80
---
# in the Deployment, containers[0]:
envFrom:
  - configMapRef:
      name: api-config
env:
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef:
        name: api-secrets   # created by External Secrets, not committed to git
        key: database-url
```

```bash
echo 'cG9zdGdyZXM6Ly91OnBAZGI=' | base64 -d   # postgres://u:p@db — anyone can decode it
```

**Почему так:**
1. Настройки и секреты разделены: ConfigMap можно спокойно хранить в git, Secret — нет.
2. Приложение просто читает `process.env` и проверяет его схемой при старте (см. [[08 Переменные окружения и секреты|Env и секреты]]).
3. base64 нужен только для бинарных данных, защиты он не даёт.

> [!interview] На собесе спросят
> - **«Secret зашифрован?»** По умолчанию нет: base64 — кодировка, а в etcd данные лежат открыто, пока не включено шифрование.
> - **«Поменял ConfigMap, а сервис видит старое значение — почему?»** Переменные окружения читаются только при старте контейнера. Нужен `rollout restart` или монтирование файлом.
> - **«Где хранить секреты для Kubernetes в проде?»** Во внешнем менеджере секретов с синхронизацией в кластер, плюс RBAC и шифрование etcd.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем ConfigMap отличается от Secret?
> - Почему Secret в Kubernetes не считается зашифрованным?
> - Поменял ConfigMap — когда приложение увидит новое значение?
> - Как хранят секреты для Kubernetes в production?
>
> Ответы — в [[Kubernetes — карточки|карточках]] (колода `devops/k8s`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 Service Ingress и сеть в Kubernetes\|Service и Ingress]] | [[00 Kubernetes\|Kubernetes]] | [[05 Probes и graceful shutdown в Kubernetes\|Probes и shutdown]] |

**Подробно в справочнике:**
- [[cicd#Kubernetes Basics|Kubernetes Basics]]
- [[cicd#Environment Variables Management|Environment Variables Management]]
