---
status: 🔴 не начал
---
# MVC и MVVM на фронтенде

> [!core] Одной фразой
> Обе схемы отделяют данные (Model) от отображения (View). В MVC ввод пользователя обрабатывает Controller, а в MVVM View сама связана с ViewModel через data binding, и ViewModel не трогает DOM.

## Как работает

**MVC (Model-View-Controller):**
- **Model** — данные и бизнес-логика.
- **View** — отображение, читает данные из Model.
- **Controller** — принимает действия пользователя, меняет Model и выбирает View.

Типичный пример — серверные приложения (Rails, Django): контроллер обрабатывает запрос и рендерит шаблон.

**MVVM (Model-View-ViewModel):**
- **Model** — данные.
- **ViewModel** — состояние и команды для View, без ссылок на DOM.
- **View** — шаблон, привязанный к ViewModel. Изменилось состояние — обновилась View; пользователь ввёл текст — обновилось состояние.

Примеры: Vue (`v-model`), Angular (`[(ngModel)]`), Knockout.

**React** ни туда, ни сюда: компонент совмещает View и ViewModel, а store (Redux, Zustand) играет роль Model. Поток данных однонаправленный.

## Пример: Vue как MVVM

```vue
<script setup>
// ViewModel: state + commands, no DOM access
import { ref, computed } from 'vue';
import { saveUser } from '@/entities/user/api'; // Model layer

const name = ref('');
const canSave = computed(() => name.value.trim().length > 0);
const save = () => saveUser({ name: name.value });
</script>

<template>
  <!-- View: declarative bindings only -->
  <input v-model="name" />
  <button :disabled="!canSave" @click="save">Save</button>
</template>
```

**Почему так:**
1. В `<script setup>` нет ни одного `document.querySelector`: логику можно тестировать без браузера.
2. `v-model` связывает поле с `name` в обе стороны, кнопка сама становится активной через `canSave`.
3. Работа с сервером вынесена в слой Model (`saveUser`), ViewModel только вызывает её.

| | MVC | MVVM |
|---|---|---|
| Поток данных | в основном однонаправленный | двусторонний binding |
| Что тестировать | Controller | ViewModel без DOM |
| Где уместно | серверный рендеринг | формы, насыщенные данными интерфейсы |

> [!interview] На собесе спросят
> - **«Vue — это MVVM?»** Документация Vue говорит, что Vue вдохновлён MVVM, но строго ей не следует. Компонент со своим состоянием и шаблоном — это и есть пара ViewModel + View.
> - **«Чем плох двусторонний binding?»** В большом приложении трудно понять, кто изменил данные. Поэтому между компонентами Vue оставляет однонаправленный поток: props вниз, события вверх.
> - **«Где здесь паттерны вроде Observer?»** Реактивность — это Observer: View подписана на состояние. См. [[06 Decorator Observer Singleton|Decorator, Observer, Singleton]].

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем MVC отличается от MVVM?
> - К какой схеме относятся Vue и React?
> - Почему ViewModel не должна обращаться к DOM?
>
> Ответы — в [[Архитектура фронтенда — карточки|карточках]] (колода `frontend/arch`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 Atomic Design и библиотека компонентов\|Atomic Design]] | [[00 Архитектура фронтенда\|Архитектура фронтенда]] | [[06 Архитектура состояния на фронтенде\|Архитектура состояния]] |

**Подробно в справочнике:**
- [[interview-architecture#9. MVC vs MVVM|MVC vs MVVM]]
- [[interview-architecture#5. Design Patterns — Observer, Singleton, Factory|Design Patterns — Observer, Singleton, Factory]]
