---
status: 🔴 не начал
---
# Реактивность во Vue: как Vue узнаёт об изменениях

> [!core] Одной фразой
> Vue 3 оборачивает состояние в `Proxy`: при чтении свойства запоминает, кто его читал, а при записи перезапускает именно этих «читателей» — render компонента, `computed`, `watch`.

## Как работает

1. **Обёртка.** `reactive(obj)` возвращает `Proxy` над объектом. Ловушки `get`, `set` и `deleteProperty` перехватывают любую операцию.
2. **track.** Когда выполняется эффект (render, `computed`, `watchEffect`) и читает `state.count`, ловушка `get` записывает: «эффект зависит от `count`».
3. **trigger.** Когда кто-то пишет `state.count = 5`, ловушка `set` находит все эффекты, зависящие от `count`, и ставит их в очередь на перезапуск.
4. **Батчинг.** DOM обновляется не сразу, а в следующем тике, один раз на все изменения. Дождаться обновления DOM — `await nextTick()`.

Зависимости хранятся в структуре `WeakMap<object, Map<key, Set<effect>>>`. Вложенные объекты оборачиваются в `Proxy` лениво — при первом обращении к ним.

**Vue 2 работал иначе:** `Object.defineProperty` вешал getter и setter на каждое существующее свойство при создании. Поэтому он не видел новые и удалённые свойства и запись по индексу массива — приходилось писать `Vue.set`.

## Пример

```js
// simplified Vue 3 core
function reactive(target) {
  return new Proxy(target, {
    get(t, key, receiver) {
      track(t, key);                       // remember who reads
      return Reflect.get(t, key, receiver);
    },
    set(t, key, value, receiver) {
      const ok = Reflect.set(t, key, value, receiver);
      trigger(t, key);                     // re-run dependent effects
      return ok;
    },
  });
}

const state = reactive({ items: [] });
state.items[0] = 'a';     // Vue 3: tracked; Vue 2: not tracked without Vue.set
state.newField = 1;       // Vue 3: tracked as well
```

**Почему так:** `Proxy` перехватывает операции над объектом целиком, а не над заранее известными свойствами. Поэтому новое поле или запись по индексу тоже проходят через `set` и вызывают `trigger`. В Vue 2 у нового поля просто не было setter'а.

> [!interview] На собесе спросят
> - **«Почему изменил state, а в DOM сразу старое значение?»** Vue копит изменения и обновляет DOM в следующем тике. Нужен `await nextTick()`.
> - **«Почему Vue 3 быстрее инициализирует большие объекты?»** Vue 2 сразу обходил все свойства рекурсивно. Vue 3 оборачивает вложенные объекты лениво, при первом чтении.
> - **«Чем реактивность Vue отличается от React?»** Vue сам отслеживает, какие данные читал компонент, и перерисовывает только зависящих. React перерисовывает компонент и его детей после `setState`, если не мемоизировать.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Как Vue 3 узнаёт, какой компонент перерисовать при изменении данных?
> - Что не умела реактивность Vue 2 и почему?
> - Почему после изменения state DOM обновился не сразу и как дождаться обновления?
>
> Ответы — в [[Vue — карточки|карточках]] (колода `frontend/vue`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| — | [[00 Vue\|Vue]] | [[02 ref и reactive во Vue\|ref и reactive]] |

**Подробно в справочнике:**
- [[interview-vue#1. Vue.js Reactivity System — How It Works Under the Hood 🔴|Vue.js Reactivity System]]
- [[interview-vue#Bonus: Vue 2 vs Vue 3 Key Differences|Vue 2 vs Vue 3]]
