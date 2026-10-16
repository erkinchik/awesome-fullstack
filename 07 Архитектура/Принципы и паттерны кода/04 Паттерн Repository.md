---
status: 🔴 не начал
---
# Паттерн Repository

> [!core] Одной фразой
> Repository — слой между бизнес-логикой и базой. Для бизнес-кода он выглядит как коллекция доменных объектов: «найди заказ», «сохрани заказ», без SQL и ORM.

## Как работает

1. **Интерфейс** живёт в доменном слое и говорит на языке предметной области: `findActiveByCustomer`, а не `select ... where`.
2. **Реализация** живёт в инфраструктуре: TypeORM, Prisma, сырой SQL, внешний API.
3. **Маппер** превращает строку базы (entity) в доменный объект и обратно.
4. Сервис получает репозиторий через DI и не знает, какая база внизу.

**Repository vs DAO.** DAO ближе к таблице: методы вроде `insert`, `update`, возвращает сырые данные. Repository ближе к домену: работает с целыми агрегатами и доменными объектами.

## Пример

```ts
// domain layer: speaks the business language
interface OrderRepository {
  findById(id: string): Promise<Order | null>;
  findUnpaidOlderThan(date: Date): Promise<Order[]>;
  save(order: Order): Promise<void>;
}

// infrastructure layer: TypeORM details stay here
@Injectable()
export class TypeOrmOrderRepository implements OrderRepository {
  constructor(
    @InjectRepository(OrderEntity)
    private readonly repo: Repository<OrderEntity>,
  ) {}

  async findById(id: string) {
    const row = await this.repo.findOne({ where: { id } });
    return row ? OrderMapper.toDomain(row) : null;
  }

  findUnpaidOlderThan(date: Date) {
    return this.repo
      .find({
        where: { status: 'unpaid', createdAt: LessThan(date) },
      })
      .then((rows) => rows.map(OrderMapper.toDomain));
  }

  async save(order: Order) {
    await this.repo.save(OrderMapper.toEntity(order));
  }
}
```

**Почему так:**
1. Сервис вызывает `findUnpaidOlderThan` и не знает про `LessThan` из TypeORM. Смена ORM не затрагивает бизнес-код.
2. В тестах подставляют `InMemoryOrderRepository` с массивом внутри: тесты быстрые и без базы.
3. Все запросы к заказам собраны в одном классе, а не разбросаны по сервисам.

> [!interview] На собесе спросят
> - **«TypeORM `Repository` — это уже репозиторий. Зачем обёртка?»** Он отдаёт ORM-сущности и ORM-синтаксис запросов. Своя обёртка прячет ORM и отдаёт доменные объекты. В простом CRUD-сервисе обёртка может быть лишней — это нормальный ответ.
> - **«Generic-репозиторий `BaseRepository<T>` для всех сущностей — хорошо?»** Обычно нет: появляются методы, которые для части сущностей не имеют смысла. Лучше методы под реальные сценарии.
> - **«Где транзакции?»** Не в репозитории: транзакция охватывает бизнес-операцию, поэтому её открывает сервис или Unit of Work.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что даёт Repository бизнес-логике?
> - Чем Repository отличается от DAO?
> - Зачем оборачивать TypeORM `Repository` в свой класс и когда это лишнее?
> - Почему транзакцию не открывают внутри репозитория?
>
> Ответы — в [[Принципы и паттерны кода — карточки|карточках]] (колода `arch/principles`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 DIP и Dependency Injection\|DIP и DI]] | [[00 Принципы и паттерны кода\|Принципы и паттерны]] | [[05 Strategy Factory Adapter\|Strategy, Factory, Adapter]] |

**Подробно в справочнике:**
- [[architecture#Repository Pattern|Repository Pattern]]

**Связанные темы:**
- [[architecture#Hexagonal Architecture|Hexagonal Architecture]]
