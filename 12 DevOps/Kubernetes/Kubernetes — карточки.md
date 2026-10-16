# Kubernetes — карточки

> [!info] Это колода для Spaced Repetition, читать её глазами не нужно
> `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `devops/k8s`.
> Вопрос показывается без ответа: сначала объясни вслух, потом открывай.

#flashcards/devops/k8s

## [[01 Зачем нужен Kubernetes|Зачем нужен Kubernetes]]

Какие проблемы решает Kubernetes?
?
Размещает контейнеры по серверам с учётом ресурсов, перезапускает упавшие, обновляет версии без простоя с откатом, даёт service discovery и масштабирует по нагрузке.

Что такое desired state и reconciliation loop?
?
Ты описываешь в YAML желаемое состояние («3 пода api:1.4»), а контроллеры в цикле сравнивают его с фактическим и устраняют разницу. Поэтому упавший под пересоздаётся без отдельного скрипта.

Из чего состоят control plane и рабочий узел?
?
Control plane: `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`. Узел: `kubelet`, `kube-proxy` и container runtime (containerd).

Когда Kubernetes — перебор и что взять вместо него?
?
Один-два сервиса и маленькая команда без отдельной поддержки инфраструктуры. Вместо него — Docker Compose на сервере или PaaS (ECS Fargate, Render, Fly).

## [[02 Pod Deployment и ReplicaSet|Pod, Deployment и ReplicaSet]]

Чем Pod, ReplicaSet и Deployment отличаются друг от друга?
?
Pod — один экземпляр: контейнеры с общей сетью. ReplicaSet держит нужное число одинаковых подов. Deployment управляет ReplicaSet'ами: rolling update, история ревизий, откат.

Как Deployment и Service находят свои поды?
?
По labels: у подов в `template.metadata.labels` стоит, например, `app: api`, а Deployment и Service выбирают поды через `selector` с той же меткой.

Как работает rolling update и что значат `maxSurge` и `maxUnavailable`?
?
Deployment создаёт новый ReplicaSet и постепенно переносит в него поды. `maxSurge` — сколько подов можно создать сверх `replicas`, `maxUnavailable` — сколько может быть недоступно; по умолчанию оба 25%.

Почему в манифесте не используют тег `latest`?
?
Новый образ под тем же тегом не меняет `spec.template`, поэтому rollout не запускается, а откатиться не на что. Тег версии или commit SHA делает каждый деплой отдельной ревизией.

## [[03 Service Ingress и сеть в Kubernetes|Service, Ingress и сеть в Kubernetes]]

Зачем нужен Service, если у пода есть IP?
?
IP пода меняется при каждом пересоздании. Service даёт стабильное имя и адрес и балансирует запросы только между готовыми подами.

Чем отличаются ClusterIP, NodePort и LoadBalancer?
?
ClusterIP — адрес только внутри кластера (по умолчанию). NodePort — порт на каждом узле. LoadBalancer — облако создаёт внешний балансировщик перед Service.

Как сервисы находят друг друга внутри кластера?
?
По DNS-имени Service: `<service>.<namespace>.svc.cluster.local`, а из того же namespace — просто `http://orders`.

Что такое Ingress и почему без Ingress controller он не работает?
?
Ingress — правила HTTP-маршрутизации по хосту и пути к Service'ам. Сам ресурс только описание; применяет его controller — reverse proxy (например, nginx), который читает правила и настраивает себя.

## [[04 ConfigMap Secret и переменные окружения|ConfigMap, Secret и переменные окружения]]

Чем ConfigMap отличается от Secret?
?
ConfigMap — несекретные настройки (`LOG_LEVEL`, адреса сервисов). Secret — пароли, ключи, сертификаты; к нему отдельно ограничивают доступ. Оба подключаются как env или файлы.

Почему Secret в Kubernetes не считается зашифрованным?
?
Значения только закодированы в base64, а в etcd по умолчанию лежат открыто. Прочитать их может любой с доступом к API, к etcd или правом создавать поды в namespace.

Поменял ConfigMap — когда приложение увидит новое значение?
?
Если он подключён как env — только после перезапуска пода (`kubectl rollout restart`). Если смонтирован файлом — kubelet обновит файл через какое-то время, кроме монтирования через `subPath`.

Как хранят секреты для Kubernetes в production?
?
Во внешнем менеджере (AWS Secrets Manager, Vault) с синхронизацией в кластер через External Secrets Operator или Secrets Store CSI Driver, плюс RBAC и шифрование etcd. Secret-манифесты не коммитят в git.

## [[05 Probes и graceful shutdown в Kubernetes|Probes и graceful shutdown в Kubernetes]]

Чем startup, liveness и readiness probe отличаются по последствиям провала?
?
Startup: пока не прошла, остальные пробы не запускаются; провал — перезапуск. Liveness: провал — перезапуск контейнера. Readiness: провал — под убирают из балансировки, но не перезапускают.

Что происходит по шагам, когда Kubernetes останавливает под?
?
Под становится `Terminating` и параллельно удаляется из endpoints. kubelet запускает `preStop`, затем шлёт SIGTERM процессу с PID 1. Через `terminationGracePeriodSeconds` (30 с по умолчанию) — SIGKILL.

Почему при деплое бывают ошибки, даже если сервис обрабатывает SIGTERM?
?
Удаление из endpoints и SIGTERM идут одновременно, и балансировщики ещё немного шлют запросы на под. Если сервер закрылся сразу, они падают; помогает `preStop` с паузой в несколько секунд.

Как выбрать `terminationGracePeriodSeconds`?
?
Время `preStop` плюс самый долгий запрос или задача, которые нужно дождаться, с запасом. Время `preStop` входит в этот период, а после него приходит SIGKILL.

## [[06 Ресурсы и автомасштабирование|Ресурсы и автомасштабирование]]

Чем requests отличаются от limits?
?
Requests — гарантированный резерв, по нему scheduler выбирает узел. Limits — потолок, выше которого контейнер подняться не может.

Что происходит при превышении лимита памяти и лимита CPU?
?
Память: ядро убивает процесс, статус `OOMKilled`, контейнер перезапускается. CPU: процесс не убивают, а притормаживают (throttling), и растёт latency.

Как HPA решает, сколько подов нужно?
?
Раз в 15 секунд: `ceil(currentReplicas × currentMetric / targetMetric)`. CPU считается в процентах от requests, поэтому без requests и Metrics Server HPA по CPU не работает.

Зачем задавать `--max-old-space-size` для Node в контейнере?
?
Чтобы куча V8 была меньше лимита контейнера с запасом под Buffer'ы и нативную память. Иначе процесс убьёт OOM killer до того, как GC успеет освободить память.

## [[07 Serverless и AWS Lambda|Serverless и AWS Lambda]]

Как Lambda обрабатывает одновременные запросы?
?
Одно execution environment обрабатывает один вызов за раз. 100 одновременных запросов — 100 окружений; по умолчанию concurrency ограничена 1000 на регион.

Что такое cold start и как его уменьшить?
?
Создание нового окружения: загрузка кода и инициализация перед первым вызовом. Помогают маленький бандл, ленивые импорты, лёгкая инициализация и provisioned concurrency.

Какие лимиты Lambda важно помнить?
?
До 15 минут на вызов, память 128 МБ – 10 ГБ, payload 6 МБ синхронно и 1 МБ асинхронно, zip до 50 МБ (250 МБ распакованным) или образ до 10 ГБ.

Почему Lambda может исчерпать соединения с базой и что с этим делать?
?
Каждое окружение держит свои соединения, а окружений могут быть тысячи. Ставят RDS Proxy или PgBouncer, держат пул вне handler'а с `max: 1` и ограничивают concurrency.

## [[08 Service mesh|Service mesh]]

Что такое service mesh и как в нём работает sidecar?
?
Слой прокси, через который идёт трафик между сервисами, плюс control plane с их настройками. Sidecar — прокси (Envoy) вторым контейнером в каждом поде, перехватывает входящий и исходящий трафик.

Что mesh даёт без изменений в коде?
?
mTLS между сервисами, retries, таймауты, circuit breaking, canary по весам и метрики с трейсами по каждому вызову.

Чем service mesh отличается от API Gateway?
?
Gateway управляет трафиком снаружи внутрь (north-south), mesh — трафиком между сервисами внутри кластера (east-west).

Когда service mesh не стоит своей сложности?
?
Когда сервисов несколько: хватит Ingress, библиотеки retries и OpenTelemetry в коде. Mesh добавляет latency, потребляет память и усложняет отладку.
