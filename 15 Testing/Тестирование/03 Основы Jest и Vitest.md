---
status: 🔴 не начал
---
# Основы Jest и Vitest

> [!core] Одной фразой
> Jest и Vitest — тест-раннеры с почти одинаковым API: `describe` группирует тесты, `it` описывает один случай, `expect` проверяет результат, хуки готовят и очищают окружение.

## Как работает

- **`describe` / `it` (или `test`)** — группа и отдельный тест. `it.only` запускает только этот тест, `it.skip` пропускает. `.only` нельзя коммитить.
- **Хуки:** `beforeAll` / `afterAll` — один раз на блок `describe`, `beforeEach` / `afterEach` — вокруг каждого теста. Состояние сбрасывают в `beforeEach`, чтобы тесты не зависели друг от друга.
- **Матчеры:**
  - `toBe` — строгое равенство `===`, для примитивов;
  - `toEqual` — глубокое сравнение объектов;
  - `toStrictEqual` — как `toEqual`, но учитывает свойства со значением `undefined` и класс объекта;
  - `toMatchObject` — частичное совпадение; `expect.any(Number)` — «любое число».
- **Mock-функции:** `jest.fn()` в Jest, `vi.fn()` в Vitest. Ответ задают через `mockReturnValue`, `mockResolvedValue`, `mockRejectedValue`.
- **Моки модулей:** `jest.mock('./email')` / `vi.mock('./email')`. Вызов поднимается в начало файла, поэтому срабатывает до импортов.

**Jest или Vitest?** Vitest нативно работает с ESM и TypeScript через Vite и обычно быстрее. Jest — давний стандарт, его по умолчанию использует NestJS.

## Пример: структура теста (Arrange — Act — Assert)

```ts
describe('PriceService', () => {
  let rates: { get: jest.Mock };
  let service: PriceService;

  beforeEach(() => {
    rates = { get: jest.fn() };          // fresh mock for every test
    service = new PriceService(rates);
  });

  it('converts price using current rate', async () => {
    rates.get.mockResolvedValue(90);                     // Arrange
    const result = await service.convert(10, 'USD');     // Act
    expect(result).toEqual({ amount: 900, currency: 'RUB' }); // Assert
    expect(rates.get).toHaveBeenCalledWith('USD');
  });
});
```

**Почему так:**
1. Мок создаётся заново в `beforeEach`: настройки и счётчики вызовов из одного теста не попадут в другой.
2. Зависимость передаётся в конструктор, поэтому её легко заменить без мока модуля.
3. Тест разбит на три части: подготовка, действие, проверка. Его легко читать и понятно, что именно сломалось.

> [!interview] На собесе спросят
> - **«`toBe` или `toEqual`?»** `toBe` сравнивает по ссылке, поэтому два одинаковых объекта не пройдут. Для объектов — `toEqual`.
> - **«Зачем `beforeEach`, если есть `beforeAll`?»** `beforeAll` создаёт общее состояние на весь блок, и тесты начинают влиять друг на друга. Изменяемое состояние создают в `beforeEach`.
> - **«Чем `mockClear` отличается от `mockReset`?»** `mockClear` очищает историю вызовов, `mockReset` ещё и убирает заданную реализацию. `mockRestore` возвращает оригинал после `spyOn`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем `toBe` отличается от `toEqual` и `toStrictEqual`?
> - Когда использовать `beforeEach`, а когда `beforeAll`?
> - Как замокать модуль в Jest и Vitest и почему вызов срабатывает до импортов?
> - Чем Vitest отличается от Jest?
>
> Ответы — в [[Тестирование — карточки|карточках]] (колода `testing`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 Unit integration и e2e тесты\|Unit, integration, e2e]] | [[00 Тестирование\|Тестирование]] | [[04 Mock stub spy и fake\|Mock, stub, spy, fake]] |

**Подробно в справочнике:**
- [[testing#Q7 — Jest Basics|Jest Basics]]
- [[interview-testing-quality#2. Unit Testing|Unit Testing (frontend)]]
