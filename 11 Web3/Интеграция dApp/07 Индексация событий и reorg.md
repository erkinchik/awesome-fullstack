---
status: 🔴 не начал
---
# Индексация событий, reorg и идемпотентность

> [!core] Одной фразой
> Надёжная индексация — это опрос `getLogs` от сохранённого курсора блоков, ожидание подтверждений и идемпотентная запись по ключу `(txHash, logIndex)`. По сути, доставка «хотя бы один раз» с идемпотентными обработчиками.

## Как работает

**Два способа узнать о событиях:**
- **Подписка (push)** — `watchContractEvent` через WebSocket. Быстро, но при переподключении подписка обрывается, и события теряются.
- **Опрос (pull)** — `getLogs({ fromBlock, toBlock })` с курсором `lastProcessedBlock` в базе. Медленнее, зато без пропусков.

В проде делают оба: WebSocket для быстрого интерфейса и периодический `getLogs` как основной источник.

**Reorg** — сеть отменяет последние блоки и заменяет их другими. Событие, которое ты уже обработал, может «не случиться». Три защиты:
1. **Ждать подтверждений.** Не считать событие окончательным, пока сверху нет N блоков. Или читать только до блока с тегом `safe`/`finalized`.
2. **Идемпотентность.** Ключ события — `(transactionHash, logIndex)` с `UNIQUE`. Повторная доставка ничего не меняет — как с webhook'ами платёжки.
3. **Пересканирование.** При reorg откатить курсор на несколько блоков назад и прочитать заново. Благодаря идемпотентности это безопасно.

## Пример: поллер с курсором

```ts
const CONFIRMATIONS = 10n;
const BATCH = 2_000n; // providers limit the block range per getLogs call

async function tick() {
  const head = await publicClient.getBlockNumber();
  const safeTip = head - CONFIRMATIONS;
  const from = (await db.cursor.get('usdc-transfers')) + 1n;
  if (from > safeTip) return;
  const to =
    from + BATCH - 1n < safeTip ? from + BATCH - 1n : safeTip;

  const logs = await publicClient.getLogs({
    address: USDC,
    event: transferEvent,
    fromBlock: from,
    toBlock: to,
  });

  await db.transaction(async (tx) => {
    for (const log of logs) {
      await tx.query(
        `INSERT INTO transfers (tx_hash, log_index, "from", "to", value, block)
         VALUES ($1, $2, $3, $4, $5, $6) ON CONFLICT (tx_hash, log_index) DO NOTHING`,
        [
          log.transactionHash,
          log.logIndex,
          log.args.from,
          log.args.to,
          log.args.value,
          log.blockNumber,
        ],
      );
    }
    // same DB transaction as the inserts
    await tx.cursor.set('usdc-transfers', to);
  });
}
```

**Почему так:**
1. Читаем только до `head - CONFIRMATIONS`: недавние блоки ещё могут отмениться.
2. Курсор сохраняется в той же транзакции, что и события: падение посередине не создаст пропуск.
3. `ON CONFLICT DO NOTHING` по `(tx_hash, log_index)` делает повторную обработку безопасной.
4. Диапазон блоков ограничен: провайдеры отклоняют слишком большие запросы `getLogs`.

> [!interview] На собесе спросят
> - **«Как надёжно индексировать события?»** `getLogs` от курсора в базе, а не только WebSocket; ждать подтверждений; ключ `(txHash, logIndex)` с `UNIQUE`; при reorg пересканировать несколько блоков назад.
> - **«Сколько подтверждений ждать?»** Зависит от сети и цены ошибки. На L1 для денег — блок `finalized` (около 13 минут). На L2 — несколько блоков для интерфейса и дольше для крупных сумм.
> - **«Почему не доверять только WebSocket-подписке?»** Она обрывается при переподключении, и события за это время теряются.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Почему опрос `getLogs` надёжнее WebSocket-подписки?
> - Что такое reorg и чем он опасен для индексатора?
> - Как сделать обработку событий идемпотентной?
> - Зачем сохранять курсор в той же транзакции, что и события?
>
> Ответы — в [[Интеграция dApp — карточки|карточках]] (колода `web3/integration`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Зачем dApp бэкенд\|Зачем бэкенд]] | [[00 Интеграция dApp\|Интеграция dApp]] | [[08 Отправка транзакций с бэкенда\|Отправка транзакций]] |

**Подробно в справочнике:**
- [[backend-integration-nodejs#Listening to events reliably|Listening to events reliably]]
- [[backend-integration-nodejs#Reorgs, confirmations, idempotency|Reorgs, confirmations, idempotency]]
- [[web3-frontend-integration#Indexing — reading history at scale|Indexing — reading history at scale]]
