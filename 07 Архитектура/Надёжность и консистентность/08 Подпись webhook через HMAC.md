---
status: 🔴 не начал
---
# Подпись webhook через HMAC

> [!core] Одной фразой
> Отправитель считает `HMAC(secret, body)` общим секретом и кладёт результат в заголовок. Получатель пересчитывает подпись тем же секретом: совпала — значит, запрос пришёл от того, у кого есть секрет, и тело не изменили.

## Как работает

Webhook — это `POST` от внешней системы (платёжки, GitHub) на твой публичный URL. Отправить такой запрос может кто угодно, поэтому его надо проверить.

1. При подключении у тебя и у отправителя появляется общий секрет.
2. Отправитель считает `HMAC-SHA256(secret, timestamp + "." + rawBody)` и шлёт подпись и timestamp в заголовках.
3. Ты пересчитываешь подпись от **сырых байтов** тела и сравниваешь за постоянное время.
4. Отклоняешь запрос, если timestamp старше нескольких минут.
5. Только после этого разбираешь JSON и обрабатываешь событие, отбрасывая дубли по его `id`.

## Пример: endpoint в NestJS

```ts
// main.ts: NestFactory.create(AppModule, { rawBody: true })

@Post('webhooks/payments')
async handle(
  @Req() req: RawBodyRequest<Request>,
  @Headers('x-signature') signature: string,
  @Headers('x-timestamp') timestamp: string,
) {
  if (!req.rawBody)
    throw new BadRequestException('Raw body is missing');
  const age = Math.abs(Date.now() / 1000 - Number(timestamp));
  if (!Number.isFinite(age) || age > 300)
    throw new UnauthorizedException('Stale webhook');

  const expected = createHmac('sha256', this.secret)
    .update(`${timestamp}.`)
    .update(req.rawBody)
    .digest('hex');
  const a = Buffer.from(expected);
  const b = Buffer.from(signature ?? '');
  if (a.length !== b.length || !timingSafeEqual(a, b))
    throw new UnauthorizedException();

  const event = JSON.parse(req.rawBody.toString('utf8'));
  // dedupe on the delivery id
  await this.webhooks.processOnce(event.id, event);
  return { received: true };
}
```

**Почему так:**
1. Подпись считается от `rawBody`. Если распарсить JSON и сериализовать заново, порядок ключей или пробелы могут измениться, и подпись не совпадёт.
2. Timestamp входит в подпись, поэтому его нельзя подменить. Перехваченный запрос через 5 минут уже не примут — это защита от replay.
3. `timingSafeEqual` сравнивает за одинаковое время и падает на буферах разной длины, поэтому длину проверяем заранее.
4. Подпись доказывает подлинность, но не защищает от повторов: отправитель шлёт webhook заново, если не получил `2xx`. Дубли отсекает `processOnce` по `event.id`.

> [!interview] На собесе спросят
> - **«Почему не `===`?»** Обычное сравнение останавливается на первом несовпавшем символе. По времени ответа атакующий подбирает подпись байт за байтом.
> - **«HMAC и шифрование — одно и то же?»** Нет. HMAC не скрывает содержимое, он доказывает подлинность и целостность. Скрывает данные TLS.
> - **«Обработка долгая — что делать?»** Проверить подпись, сохранить событие, сразу ответить `200`, а обработать в очереди. Иначе отправитель решит, что произошёл timeout, и пришлёт ещё раз.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как HMAC-подпись доказывает, что webhook пришёл от отправителя и не изменён?
> - Почему подпись считают от raw body, а не от распарсенного JSON?
> - Зачем в подпись включают timestamp?
> - Почему сравнивают через `timingSafeEqual`, а не `===`?
>
> Ответы — в [[Надёжность и консистентность — карточки|карточках]] (колода `arch/reliability`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 Circuit breaker и timeout\|Circuit breaker]] | [[00 Надёжность и консистентность\|Надёжность]] | [[09 Здоровье системы и pre-mortem\|Здоровье системы]] |

**Подробно в справочнике:**
- [[architecture#Webhook & Message Signing (HMAC)|Webhook & Message Signing (HMAC)]]
- [[security|Security]]
