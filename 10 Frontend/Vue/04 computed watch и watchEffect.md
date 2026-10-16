---
status: 🔴 не начал
---
# computed, watch и watchEffect

> [!core] Одной фразой
> `computed` вычисляет новое значение из состояния и кэширует его. `watch` и `watchEffect` выполняют побочные действия, когда состояние меняется: запрос к API, запись в `localStorage`.

## Как работает

- **`computed`** — производное значение. Пересчитывается, только когда изменились его зависимости. Если зависимости те же, возвращает закэшированный результат. Должен быть чистым: без запросов и изменения другого состояния.
- **`watch(source, cb)`** — следит только за указанным источником: ref, геттер `() => state.x` или массив источников. В колбэк приходят новое и старое значения. По умолчанию не запускается сразу и следит неглубоко.
- **`watchEffect(fn)`** — сразу выполняет функцию и сам собирает зависимости: всё реактивное, что она прочитала. Старого значения нет.

Опции `watch`: `immediate: true` — запустить сразу; `deep: true` — следить за вложенными полями; `once: true` (Vue 3.4+) — сработать один раз.

**Ловушка `watchEffect` с `async`:** зависимости собираются только во время синхронного выполнения. Всё, что прочитано после первого `await`, не отслеживается.

## Пример

```js
const userId = ref(1);
const user = ref(null);
const todos = ref([]);
const filter = ref('');

// derived value: cached, no side effects
const visibleTodos = computed(() =>
  todos.value.filter((t) => t.title.includes(filter.value)),
);

// side effect with explicit source and old value
watch(
  userId,
  async (id, oldId) => {
    user.value = await fetchUser(id);
  },
  { immediate: true },
);

// auto-tracked: userId is read before await, so it is tracked
watchEffect(async () => {
  user.value = await fetchUser(userId.value);
});
```

**Почему так:** список задач — это производное значение, поэтому `computed`: при повторном рендере он не фильтрует заново. Загрузка пользователя — побочное действие, поэтому `watch`. В `watchEffect` `userId.value` прочитан до `await`, иначе эффект не узнал бы о зависимости.

| | `computed` | `watch` | `watchEffect` |
|---|---|---|---|
| Возвращает | ref со значением | функцию остановки | функцию остановки |
| Зависимости | автоматически | явно | автоматически |
| Старое значение | нет | есть | нет |
| Для чего | производные данные | побочные действия | побочные действия |

> [!interview] На собесе спросят
> - **«Почему не метод вместо `computed`?»** Метод выполняется при каждом рендере. `computed` берёт значение из кэша, пока зависимости не изменились.
> - **«`watch` на объект из `reactive` — глубокий?»** Да, на сам reactive-объект watch неявно глубокий. На геттер, который возвращает объект, нужен `deep: true`.
> - **«Как отменить старый запрос при быстрой смене id?»** Через `onCleanup` в колбэке `watch` или `onWatcherCleanup` (Vue 3.5+) и `AbortController`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Когда `computed`, а когда `watch`?
> - Чем `watch` отличается от `watchEffect`?
> - Какая ловушка у `watchEffect` с `async`-функцией?
> - Почему `computed` лучше метода для производных данных?
>
> Ответы — в [[Vue — карточки|карточках]] (колода `frontend/vue`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[03 Options API и Composition API\|Options и Composition API]] | [[00 Vue\|Vue]] | [[05 Жизненный цикл компонента Vue\|Жизненный цикл]] |

**Подробно в справочнике:**
- [[interview-vue#2. computed vs watch 🟡|computed vs watch]]
