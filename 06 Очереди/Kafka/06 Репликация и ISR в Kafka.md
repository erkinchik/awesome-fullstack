---
status: 🔴 не начал
---
# Репликация, ISR и KRaft

> [!core] Одной фразой
> У каждой партиции есть leader и несколько followers на других брокерах. Запись считается надёжной, когда её получили все реплики из ISR — списка реплик, которые не отстают от leader'а.

## Как работает

- **`replication.factor`** — сколько копий у партиции. В проде обычно 3.
- **Leader** принимает записи и отдаёт данные consumers. **Followers** копируют журнал с leader'а.
- **ISR (in-sync replicas)** — leader и followers, которые успевают за ним. Follower, отставший дольше `replica.lag.time.max.ms`, исключается из ISR.
- **Committed** событие — то, что записано на все реплики ISR. Только такие события видят consumers.
- **`min.insync.replicas`** — минимальный размер ISR для записи с `acks=all`. Если ISR меньше, producer получает ошибку `NotEnoughReplicas`, и запись не проходит.
- **Падение leader'а** — новым leader'ом выбирают реплику из ISR, поэтому подтверждённые записи не теряются. Выбор реплики не из ISR (`unclean.leader.election.enable`) по умолчанию выключен: он сохраняет доступность ценой потери данных.
- **KRaft.** Метаданные кластера (кто leader, какие topics) раньше хранил ZooKeeper. Теперь их хранят сами брокеры-контроллеры по протоколу Raft. С Kafka 4.0 ZooKeeper удалён, работает только KRaft.

## Пример: RF=3, `min.insync.replicas=2`, `acks=all`

```
P0: leader=broker1, ISR=[1,2,3]  → write OK, all 3 confirm
broker3 down: ISR=[1,2]          → write OK, 2 >= min.insync.replicas
broker2 down: ISR=[1]            → producer gets NotEnoughReplicas
```

**Почему так:**
1. С `acks=all` producer ждёт подтверждения от всех реплик ISR. Пока ISR не меньше двух, каждая подтверждённая запись лежит минимум на двух брокерах.
2. Одного упавшего брокера кластер переживает без потерь и без остановки записи.
3. При двух упавших Kafka отказывает в записи, а не принимает её на одну копию. Это осознанный выбор надёжности вместо доступности.
4. Значения по умолчанию — `replication.factor=1` и `min.insync.replicas=1` — для прода не подходят.

> [!interview] На собесе спросят
> - **«`acks=all` без `min.insync.replicas` надёжен?»** Нет. Если ISR сжался до одного leader'а, `acks=all` означает «записано на одну копию».
> - **«Почему не `min.insync.replicas=3` при RF=3?»** Тогда падение любого брокера останавливает запись.
> - **«Зачем убрали ZooKeeper?»** Отдельная система, которую надо разворачивать и мониторить, плюс ограничение на число партиций и медленное восстановление контроллера. KRaft проще в эксплуатации и масштабируется лучше.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое ISR и когда реплика из него выпадает?
> - Как вместе работают `acks=all` и `min.insync.replicas`?
> - Что будет с записью при RF=3 и `min.insync.replicas=2`, если упадут два брокера?
> - Что такое KRaft и что он заменил?
>
> Ответы — в [[Kafka — карточки|карточках]] (колода `kafka`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Exactly-once и транзакции в Kafka\|Exactly-once]] | [[00 Kafka\|Kafka]] | [[07 Retention и log compaction в Kafka\|Retention и compaction]] |

**Подробно в документации:**
- [Kafka Design — Replication](https://kafka.apache.org/43/design/design/)
- [KRaft](https://kafka.apache.org/43/operations/kraft/)

**Связанные темы:**
- [[07 Репликация Sentinel Cluster|Репликация в Redis]]
