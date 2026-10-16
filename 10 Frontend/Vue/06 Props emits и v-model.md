---
status: 🔴 не начал
---
# Props, emits и v-model

> [!core] Одной фразой
> Данные идут сверху вниз через props, события — снизу вверх через emits. `v-model` на компоненте — это сокращение для пары «prop `modelValue` + событие `update:modelValue`».

## Как работает

- **Props** — входные данные от родителя. Объявляются через `defineProps`. Ребёнок **не меняет** props: они только для чтения, и Vue предупредит о попытке записи.
- **Emits** — ребёнок сообщает родителю о событии: `emit('save', data)`. Объявляются через `defineEmits`.
- **`v-model` на компоненте** в Vue 3 разворачивается в `:modelValue` + `@update:modelValue`. В Vue 2 было `value` + `input`, это частый источник ошибок при миграции.
- **`defineModel()`** (Vue 3.4+) — макрос, который возвращает ref: читаешь — получаешь prop, пишешь — компонент отправляет `update:modelValue`.
- **Несколько `v-model`** — по имени: `v-model:firstName`, `v-model:lastName`. Заменили модификатор `.sync` из Vue 2.

Для передачи данных через много уровней есть `provide` / `inject` (см. [[08 Pinia и глобальное состояние|Pinia и глобальное состояние]]).

## Пример: свой input с v-model

```vue
<!-- Parent.vue -->
<MyInput v-model="username" />
<!-- same as: -->
<MyInput
  :modelValue="username"
  @update:modelValue="username = $event"
/>
```

```vue
<!-- MyInput.vue: explicit way -->
<script setup>
defineProps({ modelValue: String });
const emit = defineEmits(['update:modelValue']);
</script>
<template>
  <input
    :value="modelValue"
    @input="emit('update:modelValue', $event.target.value)"
  />
</template>
```

```vue
<!-- MyInput.vue: Vue 3.4+ -->
<script setup>
const model = defineModel();   // writable ref bound to the parent's v-model
</script>
<template>
  <input v-model="model" />
</template>
```

**Почему так:** ребёнок не меняет `username` сам. Он только сообщает «новое значение такое», а записывает его родитель. Поток данных остаётся однонаправленным: изменение всегда видно в том компоненте, которому принадлежат данные. `defineModel` генерирует тот же prop и emit, только без ручного кода.

> [!interview] На собесе спросят
> - **«Можно ли менять prop внутри ребёнка?»** Нет. Либо отправить событие родителю, либо скопировать prop в локальный ref, если нужна своя копия.
> - **«Prop — объект, ребёнок поменял его поле. Что будет?»** Сработает, потому что объект общий, но это плохая практика: родитель не знает, кто изменил его данные.
> - **«Что изменилось в v-model в Vue 3?»** Prop и событие теперь `modelValue` и `update:modelValue`, появились именованные `v-model:name` вместо `.sync`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Во что разворачивается `v-model` на компоненте в Vue 3?
> - Почему ребёнок не должен менять props?
> - Что делает `defineModel()`?
>
> Ответы — в [[Vue — карточки|карточках]] (колода `frontend/vue`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[05 Жизненный цикл компонента Vue\|Жизненный цикл]] | [[00 Vue\|Vue]] | [[07 Слоты во Vue\|Слоты]] |

**Подробно в справочнике:**
- [[interview-vue#3. v-model with Custom Components in Vue 3 🟡|v-model with Custom Components]]
