---
status: 🔴 не начал
---
# Service mesh

> [!core] Одной фразой
> Service mesh выносит сетевую логику между сервисами — шифрование, retries, таймауты, метрики — из кода приложения в прокси рядом с каждым подом. Сервис просто шлёт HTTP-запрос, а остальное делает прокси.

## Как работает

- **Data plane** — прокси (обычно Envoy), через которые идёт весь трафик между сервисами. Классическая схема — **sidecar**: второй контейнер в каждом поде перехватывает входящий и исходящий трафик.
- **Control plane** (Istio `istiod`, Linkerd) — раздаёт прокси конфигурацию, сертификаты и правила маршрутизации.
- В Istio есть и **ambient mode** без sidecar'ов: L4-прокси на каждом узле и, при необходимости, L7-прокси на namespace. Меньше накладных расходов.

**Что даёт mesh, не меняя код:**
- **mTLS** между сервисами: шифрование и проверка, что запрос пришёл именно от `orders`, а не от чужого пода.
- **Traffic management**: retries, таймауты, circuit breaking, canary по весам (90% / 10%).
- **Observability**: метрики RED и трейсы по каждому вызову между сервисами.

## Пример: retries и таймаут в Istio

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: payments
spec:
  hosts: [payments]
  http:
    - timeout: 3s
      retries:
        attempts: 2
        perTryTimeout: 1s
        retryOn: 5xx,connect-failure
      route:
        # subsets come from a DestinationRule
        - destination: { host: payments, subset: v1 }
          weight: 90
        - destination: { host: payments, subset: v2 } # canary
          weight: 10
```

**Почему так:**
1. Политика одна для всех клиентов `payments`, на любом языке, без библиотек в каждом сервисе.
2. Retries безопасны только для идемпотентных запросов: повтор платежа без idempotency key спишет деньги дважды.
3. Retries в mesh **и** в коде перемножаются: 3 × 3 = 9 запросов на один вызов. Их настраивают в одном месте.

**Когда оправдан:** десятки сервисов, требование mTLS везде (compliance, zero trust), разные языки, нужен единый canary и трейсинг. **Когда нет:** несколько сервисов — проще Ingress, библиотека для retries и OpenTelemetry в коде. Mesh добавляет latency на каждый вызов, потребляет память и сложен в отладке.

> [!interview] На собесе спросят
> - **«Что такое sidecar?»** Вспомогательный контейнер в том же поде. В mesh это прокси, через который идёт весь сетевой трафик сервиса.
> - **«Чем mesh отличается от API Gateway?»** Gateway управляет трафиком снаружи внутрь (north-south). Mesh — трафиком между сервисами внутри кластера (east-west).
> - **«Чем опасны retries на уровне mesh?»** Повтор неидемпотентных запросов и шквал повторов (retry storm), который добивает упавший сервис.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое service mesh и как в нём работает sidecar?
> - Что mesh даёт без изменений в коде?
> - Чем service mesh отличается от API Gateway?
> - Когда service mesh не стоит своей сложности?
>
> Ответы — в [[Kubernetes — карточки|карточках]] (колода `devops/k8s`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 Serverless и AWS Lambda\|Serverless]] | [[00 Kubernetes\|Kubernetes]] | — |

**Подробно в документации:**
- [What is Istio?](https://istio.io/latest/docs/overview/what-is-istio/)

**Связанные темы:**
- [[05 API Gateway и BFF|API Gateway и BFF]]
- [[05 Распределённый трейсинг и OpenTelemetry|Трейсинг и OpenTelemetry]]
