---
status: 🔴 не начал
---
# gRPC и Protocol Buffers

> [!core] Одной фразой
> gRPC позволяет вызвать метод другого сервиса как локальную функцию. Контракт описан в `.proto`, данные идут в бинарном формате Protobuf поверх HTTP/2.

## Как работает

Три слоя:
1. **Контракт — `.proto`.** Описывает сервис, методы и сообщения. Из него генерируют код клиента и сервера.
2. **Сериализация — Protobuf.** Бинарный формат: меньше JSON и быстрее разбирается. Поле в байтах определяется **номером** (`= 1`), а не именем.
3. **Транспорт — HTTP/2.** Много параллельных вызовов в одном соединении, сжатие заголовков, нет нового TCP-handshake на каждый запрос.

**Четыре типа вызовов:** unary (запрос → ответ, как HTTP), server streaming, client streaming, bidirectional streaming. В продакшене чаще всего unary.

**Правила эволюции `.proto`:**
- номера полей не меняют и не переиспользуют;
- новые поля добавляют с новыми номерами;
- удалённое поле помечают `reserved`, чтобы номер не заняли снова.

## Пример: резерв товара перед заказом

```protobuf
service InventoryService {
  rpc CheckAndReserve (ReserveRequest) returns (ReserveReply);
}
message ReserveRequest {
  string item_id = 1;
  int32 quantity = 2;
  reserved 3; // removed field "warehouse", never reuse 3
}
message ReserveReply { bool reserved = 1; }
```

```ts
// inventory-service
@GrpcMethod('InventoryService', 'CheckAndReserve')
checkAndReserve(data: { itemId: string; quantity: number }) { /* ... */ }

// order-service
const { reserved } = await firstValueFrom(
  this.inventory.checkAndReserve({ itemId, quantity }),
);
if (!reserved) throw new ConflictException('Out of stock'); // 409 to the user
```

**Почему так:**
1. Пользователь ждёт ответа, поэтому нужен синхронный быстрый вызов, а не событие в очередь.
2. Резерв атомарный и происходит до создания заказа. Сто покупателей последнего товара не получат сто заказов, которые потом придётся отменять.
3. NestJS сам превращает `item_id` из `.proto` в `itemId` в TypeScript.

> [!interview] На собесе спросят
> - **«Когда gRPC, а когда очередь?»** gRPC — когда ответ нужен сейчас. Очередь (RabbitMQ, Kafka) — для асинхронных событий. Request-response через брокер добавляет два лишних перехода и точку отказа.
> - **«Почему нельзя менять номер поля?»** В бинарных данных поле определяется номером. Старый клиент прочитает новое значение как другое поле или потеряет его.
> - **«Как держать `.proto` в синхронизации между сервисами?»** Один источник: монорепозиторий с общей папкой, пакет со сгенерированным кодом или schema registry (Buf) с проверкой ломающих изменений в CI.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Из каких трёх слоёв состоит gRPC?
> - Почему номера полей в `.proto` нельзя менять и как удалить поле?
> - Когда выбрать gRPC, а когда очередь сообщений?
> - Как не допустить расхождения `.proto` между сервисами?
>
> Ответы — в [[API — карточки|карточках]] (колода `arch/api`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 REST vs GraphQL vs gRPC\|REST vs GraphQL vs gRPC]] | [[00 API\|API]] | [[10 Контракты фронтенда и бэкенда\|Контракты FE и BE]] |

**Подробно в справочнике:**
- [[architecture#gRPC|gRPC]]
- [[architecture#When to use gRPC|When to use gRPC]]
- [[architecture#Keeping `.proto` in sync|Keeping .proto in sync]]
