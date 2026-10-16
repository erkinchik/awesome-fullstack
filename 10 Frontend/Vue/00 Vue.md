# Vue

> **Одной фразой:** Vue — фреймворк для интерфейсов, который сам отслеживает, какие данные читает компонент, и обновляет только то, что от них зависит.

Для чего используют: SPA и админки, интерактивные части серверных страниц, SSR-приложения на Nuxt.

## Читай по порядку

1. [[01 Реактивность во Vue|Реактивность — как Vue узнаёт об изменениях]]
2. [[02 ref и reactive во Vue|ref и reactive — что выбрать]]
3. [[03 Options API и Composition API|Options API и Composition API, composables]]
4. [[04 computed watch и watchEffect|computed, watch и watchEffect]]
5. [[05 Жизненный цикл компонента Vue|Жизненный цикл компонента]]
6. [[06 Props emits и v-model|Props, emits и v-model — связь компонентов]]
7. [[07 Слоты во Vue|Слоты и scoped slots]]
8. [[08 Pinia и глобальное состояние|Pinia, provide/inject и глобальное состояние]]
9. [[09 Vue Router основы|Vue Router — маршруты и guards]]
10. [[10 Производительность во Vue|Производительность — v-show, key, shallowRef, v-memo]]

## Прогресс

```dataview
TABLE WITHOUT ID status AS "Статус", length(rows) AS "Тем"
FROM "10 Frontend/Vue"
WHERE status
GROUP BY status
```

```dataview
TABLE WITHOUT ID file.link AS "Тема", status AS "Статус"
FROM "10 Frontend/Vue"
WHERE status
SORT file.name ASC
```

Статус меняешь в свойствах страницы (поле `status` вверху): `🔴 не начал` → `🟡 повторить` → `🟢 знаю`.

## Самое важное, если времени нет
Страницы **1, 2, 4 и 10** — по ним спрашивают почти всегда.

## Проверка
В конце каждой страницы — вопросы, на которые нужно ответить вслух. Ответы спрятаны в [[Vue — карточки|карточках]]: `Cmd+P` → «Spaced Repetition: Review flashcards from all notes» → колода `frontend/vue`.

## Материалы
В [awesome-backend](https://github.com/zhashkevych/awesome-backend) материалов по Vue нет, поэтому ссылки на официальную документацию:
- [Vue — Reactivity in Depth](https://vuejs.org/guide/extras/reactivity-in-depth.html)
- [Vue — Composition API FAQ](https://vuejs.org/guide/extras/composition-api-faq.html)
- [Pinia — Introduction](https://pinia.vuejs.org/introduction.html)
- [Vue Router — Navigation Guards](https://router.vuejs.org/guide/advanced/navigation-guards.html)

---
**Подробно в справочнике:**
- [[interview-vue|Vue — все детали]]

**Связанные темы:**
- [[00 Архитектура фронтенда|Архитектура фронтенда]]

**Назад:** [[00 Frontend|Frontend]]
