---
status: 🔴 не начал
---
# Feature-Sliced Design

> [!core] Одной фразой
> FSD раскладывает код фронтенда по слоям с жёстким правилом: слой импортирует только из слоёв ниже. Поэтому зависимости идут в одну сторону, и код не превращается в паутину.

## Как работает

**Слои** (сверху вниз):

| Слой | Что лежит | Пример |
|---|---|---|
| `app` | инициализация: провайдеры, роутер, глобальные стили | `App.tsx` |
| `pages` | страницы, собранные из виджетов и фич | `ProductPage` |
| `widgets` | крупные самостоятельные блоки | `Header`, `ProductCard` |
| `features` | действия пользователя | `AddToCart`, `AuthForm` |
| `entities` | бизнес-сущности | `User`, `Product`, `Order` |
| `shared` | UI-kit, утилиты, API-клиент, конфиги | `Button`, `httpClient` |

**Слайсы** — слои, кроме `app` и `shared`, делятся по бизнес-доменам: `features/auth`, `features/add-to-cart`.

**Сегменты** — внутри слайса код делится по назначению: `ui`, `model`, `api`, `lib`.

**Public API** — у каждого слайса есть `index.ts`, и снаружи импортируют только через него.

## Пример: правила импорта

```ts
// pages/product/ui/ProductPage.tsx
import { AddToCart } from '@/features/add-to-cart';   // ✅ page -> feature (down)
import { ProductCard } from '@/widgets/product-card'; // ✅ page -> widget (down)

// features/add-to-cart/ui/AddToCart.tsx
import { Product } from '@/entities/product';         // ✅ feature -> entity (down)
import { ProductPage } from '@/pages/product';        // ❌ feature -> page (up)
import { AuthForm } from '@/features/auth';           // ❌ feature -> feature (same layer)
import { cartApi } from '@/features/cart/api/cartApi'; // ❌ bypasses the public API
```

**Почему так:**
1. Импорт только вниз исключает циклические зависимости между слоями.
2. Фичи не знают друг о друге. Если двум фичам нужно общее, это выносят в `entities` или соединяют на уровне страницы.
3. Импорт только через `index.ts` позволяет менять внутренности слайса, не ломая тех, кто им пользуется.

Нарушения ловит линтер, например плагин `steiger` или правила `eslint-plugin-boundaries`.

> [!interview] На собесе спросят
> - **«Чем FSD лучше папок `components/hooks/utils`?»** Код одной фичи лежит рядом, а не размазан по технической структуре. Видно, кто от кого зависит.
> - **«Две фичи должны взаимодействовать. Как?»** Не напрямую. Общие данные — в `entities`, сборка — на уровне `widgets` или `pages`.
> - **«Минусы FSD?»** Порог входа и споры, в какой слой что класть. Для маленького проекта это лишние церемонии.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Какие слои есть в FSD и какое главное правило импорта?
> - Почему фичи в FSD не импортируют друг друга?
> - Зачем каждому слайсу `index.ts`?
>
> Ответы — в [[Архитектура фронтенда — карточки|карточках]] (колода `frontend/arch`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[01 Микрофронтенды и Module Federation\|Микрофронтенды]] | [[00 Архитектура фронтенда\|Архитектура фронтенда]] | [[03 Модульная архитектура и Big Ball of Mud\|Модульная архитектура]] |

**Подробно в справочнике:**
- [[interview-architecture#4. Feature-Sliced Design|Feature-Sliced Design]]
