---
status: 🔴 не начал
---
# Service, Ingress и сеть в Kubernetes

> [!core] Одной фразой
> Поды постоянно пересоздаются с новыми IP, поэтому к ним обращаются через Service — стабильное имя и адрес с балансировкой. Ingress принимает внешний HTTP-трафик и раскладывает его по Service'ам по домену и пути.

## Как работает

**Service** выбирает поды по `selector` и балансирует запросы только между **готовыми** (прошедшими readiness). Типы:
- `ClusterIP` (по умолчанию) — адрес доступен только внутри кластера. Так сервисы общаются между собой.
- `NodePort` — открывает порт (30000–32767) на каждом узле. Используют редко, в основном для отладки.
- `LoadBalancer` — облако создаёт внешний балансировщик (в AWS — NLB/ELB) перед Service.

**DNS.** Каждый Service получает имя `<service>.<namespace>.svc.cluster.local`. Из того же namespace хватает короткого имени: `http://orders:3000`. Это и есть service discovery — Consul или захардкоженные IP не нужны.

**Ingress** — правила HTTP-маршрутизации: `api.example.com/` → Service `api`. Сам ресурс ничего не делает: нужен **Ingress controller** — под с reverse proxy, чаще всего nginx (см. [[00 Nginx|Nginx]]), который читает правила и настраивает себя. Снаружи до него доходят через один `LoadBalancer`.

Ingress API заморожен, Kubernetes рекомендует преемника — **Gateway API**. Проект ingress-nginx выведен из поддержки (best-effort до марта 2026), новые кластеры обычно берут другой controller или Gateway API.

## Пример

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  type: ClusterIP
  selector:
    app: api            # pods from the Deployment
  ports:
    - port: 80          # port of the Service
      targetPort: 3000  # port of the container
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api
spec:
  ingressClassName: nginx
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend: { service: { name: api, port: { number: 80 } } }
```

**Почему так:**
1. Клиент → облачный балансировщик → Ingress controller → Service `api` → один из готовых подов.
2. Service типа `ClusterIP`: снаружи сервис доступен только через Ingress, где настроены TLS и маршруты.
3. Один балансировщик на все сервисы дешевле, чем `LoadBalancer` на каждый Service.

> [!interview] На собесе спросят
> - **«Чем Service отличается от Ingress?»** Service — стабильный адрес и балансировка для группы подов (L4). Ingress — HTTP-маршрутизация по хосту и пути снаружи кластера (L7).
> - **«Как один сервис находит другой?»** По DNS-имени Service: `http://orders.shop.svc.cluster.local` или просто `http://orders` в том же namespace.
> - **«Почему не ходить в под по IP?»** IP меняется при каждом пересоздании пода, а Service ещё и убирает неготовые поды из балансировки.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Зачем нужен Service, если у пода есть IP?
> - Чем отличаются ClusterIP, NodePort и LoadBalancer?
> - Как сервисы находят друг друга внутри кластера?
> - Что такое Ingress и почему без Ingress controller он не работает?
>
> Ответы — в [[Kubernetes — карточки|карточках]] (колода `devops/k8s`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 Pod Deployment и ReplicaSet\|Pod и Deployment]] | [[00 Kubernetes\|Kubernetes]] | [[04 ConfigMap Secret и переменные окружения\|ConfigMap и Secret]] |

**Подробно в справочнике:**
- [[cicd#Kubernetes Basics|Kubernetes Basics]]

**Связанные темы:**
- [[00 Nginx|Nginx]]
