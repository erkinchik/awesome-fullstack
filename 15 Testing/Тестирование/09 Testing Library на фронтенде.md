---
status: 🔴 не начал
---
# Testing Library на фронтенде

> [!core] Одной фразой
> React Testing Library проверяет компонент так, как им пользуется человек: находит элементы по роли и тексту, кликает и печатает через `user-event`, а не лезет во внутреннее состояние.

## Как работает

**Принцип:** чем больше тест похож на работу пользователя, тем больше ему можно доверять. Поэтому тест не знает про state, props и названия CSS-классов.

**Приоритет запросов:**
1. `getByRole('button', { name: /save/i })` — по роли и доступному имени. Заодно проверяет доступность (a11y).
2. `getByLabelText` — поля формы по подписи.
3. `getByText` — обычный текст.
4. `getByTestId` — последний вариант, когда остальное не подходит.

**Варианты запросов:**
- `getBy*` — элемент должен быть, иначе ошибка;
- `queryBy*` — возвращает `null`: для проверки, что элемента **нет**;
- `findBy*` — промис, ждёт появления элемента: для асинхронного UI.

**`user-event` вместо `fireEvent`:** `fireEvent.click` создаёт одно событие. `user-event` воспроизводит всю цепочку, как браузер: hover, focus, mousedown, click, ввод по символу.

**Сеть подменяют через MSW** — перехват запросов на уровне сети. Компонент делает настоящий `fetch`, а модули импорта не мокаются.

## Пример

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  http.post('/api/login', () => HttpResponse.json({ name: 'Alice' })),
);
beforeAll(() => server.listen());
afterAll(() => server.close());

it('shows greeting after login', async () => {
  const user = userEvent.setup();
  render(<LoginForm />);

  await user.type(screen.getByLabelText(/email/i), 'alice@test.com');
  await user.click(screen.getByRole('button', { name: /log in/i }));

  expect(await screen.findByText('Hello, Alice')).toBeInTheDocument();
  expect(screen.queryByRole('alert')).not.toBeInTheDocument();
});
```

**Почему так:**
1. Элементы ищутся по подписи и роли, как их видит пользователь. Переименование класса или переписывание на хуки тест не сломает.
2. `findByText` ждёт, пока придёт ответ сервера и компонент перерисуется.
3. MSW отвечает на настоящий запрос: проверяется и код запроса, и обработка ответа.

> [!interview] На собесе спросят
> - **«Почему `getByRole`, а не `getByTestId`?»** Роль видит пользователь и скринридер, test id — нет. Тест по роли заодно проверяет доступность.
> - **«Чем `getBy`, `queryBy` и `findBy` отличаются?»** `get` бросает ошибку, если элемента нет; `query` возвращает `null`; `find` асинхронно ждёт появления.
> - **«Зачем MSW, если можно `jest.mock` API-модуля?»** MSW перехватывает на уровне сети: проверяется настоящий код запроса, а моки можно переиспользовать в тестах и при разработке.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Почему Testing Library советует искать элементы по роли?
> - Чем отличаются `getBy`, `queryBy` и `findBy`?
> - Чем `user-event` лучше `fireEvent`?
> - Зачем подменять сеть через MSW, а не мокать модуль API?
>
> Ответы — в [[Тестирование — карточки|карточках]] (колода `testing`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 Контрактное тестирование Pact\|Pact]] | [[00 Тестирование\|Тестирование]] | [[10 TDD и цикл red-green-refactor\|TDD]] |

**Подробно в справочнике:**
- [[interview-testing-quality#2. Unit Testing|Unit Testing (frontend)]]
- [[interview-testing-quality#3. Integration Testing|Integration Testing (frontend)]]
