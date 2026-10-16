---
status: 🔴 не начал
---
# Pod, Deployment и ReplicaSet

> [!core] Одной фразой
> Pod — один запущенный экземпляр сервиса, ReplicaSet держит нужное число одинаковых подов, а Deployment управляет ReplicaSet'ами и делает обновления и откаты.

## Как работает

- **Pod** — минимальная единица в Kubernetes: один или несколько контейнеров с общей сетью (общий IP, общаются через `localhost`) и общими volume. Под одноразовый: упал или переехал — создаётся новый с новым IP.
- **ReplicaSet** — следит, чтобы подов с нужными labels было ровно `replicas`. Руками его не создают.
- **Deployment** — описание сервиса. При изменении `spec.template` (например, тега образа) создаёт новый ReplicaSet и постепенно переносит поды из старого в новый.

**Labels и selectors** связывают всё вместе. У подов есть метки (`app: api`), а Deployment и Service находят свои поды по `selector`. В `apps/v1` селектор Deployment нельзя изменить после создания.

**Rolling update** по умолчанию: `maxSurge: 25%` (сколько подов можно создать сверх `replicas`) и `maxUnavailable: 25%` (сколько может быть недоступно). Старые ReplicaSet'ы хранятся (`revisionHistoryLimit: 10`), поэтому откат — это обратное масштабирование на старый ReplicaSet.

## Пример: Deployment для NestJS-сервиса

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  strategy:
    rollingUpdate:
      maxSurge: 1        # one extra pod during rollout
      maxUnavailable: 0  # never go below 3 ready pods
  template:
    metadata:
      labels:
        app: api         # must match the selector
    spec:
      containers:
        - name: api
          image: registry.example.com/api:1.4.2   # immutable tag, not latest
          ports: [{ containerPort: 3000 }]
```

```bash
kubectl set image deployment/api api=registry.example.com/api:1.4.3
kubectl rollout status deployment/api
kubectl rollout undo deployment/api        # back to the previous ReplicaSet
```

**Почему так:**
1. `maxUnavailable: 0` + `maxSurge: 1` — новый под поднимается и проходит readiness, только потом гасится старый. Ёмкость не падает.
2. Тег версии, а не `latest`: иначе изменение образа не меняет `spec.template`, rollout не запускается, а откатиться не на что.
3. `rollout undo` быстрый: старый ReplicaSet уже существует, его просто масштабируют обратно.

> [!interview] На собесе спросят
> - **«Зачем Deployment, если есть ReplicaSet?»** ReplicaSet умеет только держать число подов. Обновление версий, история и откат — это Deployment.
> - **«Почему не запускать голый Pod?»** Если он упадёт вместе с узлом, его никто не пересоздаст.
> - **«Меняю `replicas` — это новый rollout?»** Нет. Новую ревизию создаёт только изменение `spec.template`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем Pod, ReplicaSet и Deployment отличаются друг от друга?
> - Как Deployment и Service находят свои поды?
> - Как работает rolling update и что значат `maxSurge` и `maxUnavailable`?
> - Почему в манифесте не используют тег `latest`?
>
> Ответы — в [[Kubernetes — карточки|карточках]] (колода `devops/k8s`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 Зачем нужен Kubernetes\|Зачем Kubernetes]] | [[00 Kubernetes\|Kubernetes]] | [[03 Service Ingress и сеть в Kubernetes\|Service и Ingress]] |

**Подробно в справочнике:**
- [[cicd#Kubernetes Basics|Kubernetes Basics]]

**Связанные темы:**
- [[07 Стратегии деплоя rolling blue-green canary|Стратегии деплоя]]
