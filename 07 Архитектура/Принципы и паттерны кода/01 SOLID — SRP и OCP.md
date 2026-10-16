---
status: 🔴 не начал
---
# SOLID: SRP и OCP

> [!core] Одной фразой
> SRP: у модуля одна причина для изменения. OCP: новое поведение добавляют новым кодом, а не правкой старого.

## Как работает

**S — Single Responsibility Principle.** «Одна ответственность» — это не «один метод». Это одна причина меняться, то есть один заказчик изменений. Если класс меняют и из-за писем, и из-за отчётов, и из-за правил регистрации, правка в одном месте ломает другое.

**O — Open/Closed Principle.** Код открыт для расширения и закрыт для изменения. Признак нарушения — `if/else` или `switch` по типу, который растёт с каждой новой фичей. Решение — общий интерфейс и отдельный класс на каждый вариант.

Оба принципа про одно: изменения должны затрагивать как можно меньше уже работающего кода.

## Пример: SRP

```ts
// ❌ three reasons to change: registration, email copy, PDF layout
class UserService {
  createUser(dto: CreateUserDto) {
    /* ... */
  }
  sendWelcomeEmail(user: User) {
    /* ... */
  }
  generatePdfReport(user: User) {
    /* ... */
  }
}

// ✅ one reason to change per class
class UserService {
  createUser(dto: CreateUserDto) {
    /* ... */
  }
}
class EmailService {
  sendWelcome(user: User) {
    /* ... */
  }
}
class ReportService {
  generatePdf(user: User) {
    /* ... */
  }
}
```

## Пример: OCP

```ts
// ❌ every new provider means editing this function
function pay(type: string, amount: number) {
  if (type === 'stripe') {
    /* ... */
  } else if (type === 'paypal') {
    /* ... */
  }
}

// ✅ a new provider is a new class, pay() stays untouched
interface PaymentProvider {
  charge(amount: number): Promise<void>;
}
class StripeProvider implements PaymentProvider {
  /* ... */
}
class PaypalProvider implements PaymentProvider {
  /* ... */
}

const pay = (provider: PaymentProvider, amount: number) =>
  provider.charge(amount);
```

**Почему так:**
1. В SRP-версии маркетинг меняет текст письма в `EmailService` и не может сломать регистрацию.
2. В OCP-версии новый провайдер — новый файл. Функцию `pay` не трогают, значит, её тесты остаются зелёными.
3. Выбор нужного провайдера переезжает в одно место (фабрика или DI), а не размазан по коду.

> [!interview] На собесе спросят
> - **«SRP — это один метод в классе?»** Нет. Это одна причина для изменения. Класс с десятью методами про одну сущность может соблюдать SRP.
> - **«OCP значит, что код нельзя менять вообще?»** Нет. Баги исправляют. Принцип про то, чтобы новые варианты поведения не требовали правки ядра.
> - **«Где грань?»** Не дробить заранее. Интерфейс вводят, когда появился второй вариант или он точно будет. Иначе это лишняя абстракция.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что значит «одна ответственность» в SRP?
> - По какому признаку в коде видно нарушение OCP?
> - Как добавить нового платёжного провайдера, не меняя существующий код?
> - Когда вводить интерфейс ради OCP рано?
>
> Ответы — в [[Принципы и паттерны кода — карточки|карточках]] (колода `arch/principles`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| — | [[00 Принципы и паттерны кода\|Принципы и паттерны]] | [[02 SOLID — LSP и ISP\|LSP и ISP]] |

**Подробно в справочнике:**
- [[architecture#S — Single Responsibility Principle|S — Single Responsibility Principle]]
- [[architecture#O — Open/Closed Principle|O — Open/Closed Principle]]
