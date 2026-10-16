---
tags: [карта-бэкенда]
---
# TypeScript

> **Одной фразой:** TypeScript — это JavaScript со статическими типами. Ошибки видны при компиляции, а не в проде, но в рантайме типов нет: данные извне всё равно нужно проверять.

Для чего используют: бэкенд на Node.js и NestJS, фронтенд на React и Next.js, общие типы между клиентом и сервером, безопасный рефакторинг больших кодовых баз.

## Читай по порядку

1. [[01 Type и interface в TypeScript|Type и interface — что выбрать]]
2. [[02 Структурная типизация и branded types|Структурная типизация и branded types]]
3. [[03 any, unknown и never|any, unknown и never]]
4. [[04 Union и discriminated union|Union, intersection и discriminated union]]
5. [[05 Narrowing и type guards|Narrowing и type guards]]
6. [[06 Generics в TypeScript|Generics и constraints]]
7. [[07 keyof, typeof и indexed access|keyof, typeof и indexed access]]
8. [[08 Utility types в TypeScript|Utility types — Partial, Pick, Omit, Record]]
9. [[09 Mapped и template literal types|Mapped и template literal types]]
10. [[10 Conditional types и infer|Conditional types и infer]]
11. [[11 Enum или union литералов|Enum или union литералов]]
12. [[12 Декораторы в TypeScript|Декораторы и DI в NestJS]]
13. [[13 Strict mode в tsconfig|Strict mode в tsconfig]]
14. [[14 Runtime-валидация и zod|Runtime-валидация и unknown в catch]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "02 TypeScript/TypeScript"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "02 TypeScript/TypeScript"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **1, 3, 4, 6 и 8** — по ним спрашивают почти всегда.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[TypeScript — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `typescript`.

## Материалы
В [awesome-backend](https://github.com/zhashkevych/awesome-backend) нет материалов по TypeScript, поэтому ссылки из официальной документации и Total TypeScript:
- [TypeScript Handbook: Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript Handbook: Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [TypeScript Handbook: Creating Types from Types](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)
- [Total TypeScript Essentials](https://www.totaltypescript.com/books/total-typescript-essentials) — бесплатная онлайн-книга

## Связи на карте
**Опирается на:** [[00 Ядро JavaScript|Ядро JavaScript]]

---
**Подробно в справочнике:**
- [[typescript|TypeScript — все детали (backend)]]
- [[interview-typescript|TypeScript — все детали (frontend)]]

**Связанные темы:**
- [[nestjs|NestJS]]

**Назад:** [[00 Старт|Старт]]
