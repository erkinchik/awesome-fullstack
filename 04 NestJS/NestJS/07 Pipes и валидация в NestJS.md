---
status: 🔴 не начал
---
# Pipes и валидация в NestJS

> [!core] Одной фразой
> Pipe получает аргумент handler'а до вызова и либо преобразует его (`"42"` → `42`), либо выбрасывает исключение, и тогда handler не вызывается.

## Как работает

- Pipe реализует `PipeTransform` с методом `transform(value, metadata)`.
- Встроенные: `ValidationPipe`, `ParseIntPipe`, `ParseUUIDPipe`, `ParseBoolPipe`, `ParseEnumPipe`, `DefaultValuePipe` и др.
- Подключают на параметр (`@Param('id', ParseIntPipe)`), на метод или класс (`@UsePipes()`) и глобально (`useGlobalPipes` или `APP_PIPE`).
- Pipes работают внутри зоны исключений: ошибка из pipe уходит в exception filter, по умолчанию клиент получает 400.

**`ValidationPipe` + class-validator.** DTO — класс с декораторами `@IsString()`, `@IsInt()`, `@Min()`. Нужен именно класс: интерфейс исчезает после компиляции, и проверять будет нечего.

**Zod** — альтернатива: схема вместо декораторов, свой `ZodValidationPipe` вызывает `schema.parse(value)`. Тип DTO выводится из схемы через `z.infer`, и схема с типом не расходятся.

## Пример: глобальная валидация

```ts
app.useGlobalPipes(new ValidationPipe({
  whitelist: true,            // strip properties without decorators
  forbidNonWhitelisted: true, // 400 instead of silent strip
  transform: true,            // plain object -> DTO instance, '5' -> 5 for typed params
}));

export class CreateOrderDto {
  @IsUUID() productId: string;
  @IsInt() @Min(1) quantity: number;
  @ValidateNested() @Type(() => AddressDto) address: AddressDto;
}
```

**Почему так:**
1. Без `whitelist` клиент может прислать лишнее поле (`isAdmin: true`), и оно уйдёт дальше в сервис и в базу.
2. `forbidNonWhitelisted` превращает тихое удаление лишних полей в явную ошибку 400.
3. Без `transform` в handler приходит обычный объект, а не экземпляр `CreateOrderDto`, и `@Param('id') id: number` остаётся строкой.
4. Вложенный объект проверяется только с `@ValidateNested()` и `@Type()` из class-transformer.

> [!interview] На собесе спросят
> - **«Что делает `whitelist: true`?»** Удаляет из body поля, у которых в DTO нет декораторов валидации. Это защита от mass assignment.
> - **«Почему DTO — класс, а не interface?»** Interface не существует в runtime. `ValidationPipe` нужен класс с метаданными декораторов.
> - **«Pipe или middleware для валидации?»** Pipe: он знает тип и метаданные конкретного аргумента. Middleware видит только сырой request.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие две задачи решают pipes и что будет, если pipe выбросит исключение?
> - Что делают `whitelist`, `forbidNonWhitelisted` и `transform` в `ValidationPipe`?
> - Почему DTO для валидации — класс, а не interface?
> - Как провалидировать вложенный объект в DTO?
>
> Ответы — в [[NestJS — карточки|карточках]] (колода `nestjs`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Guards в NestJS\|Guards]] | [[00 NestJS\|NestJS]] | [[08 Interceptors в NestJS\|Interceptors]] |

**Подробно в справочнике:**
- [[nestjs#7. Pipes 🔴|Pipes]]
- [[nestjs#ValidationPipe with class-validator|ValidationPipe with class-validator]]
