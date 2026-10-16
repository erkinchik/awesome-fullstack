---
status: 🔴 не начал
---
# Жизненный цикл компонента Vue

> [!core] Одной фразой
> Компонент создаётся, монтируется в DOM, обновляется и удаляется. На каждый этап есть хук, и главное — знать, где DOM уже доступен и где нужно убирать за собой.

## Как работает

| Хук (Composition API) | Когда вызывается | Для чего |
|---|---|---|
| `setup()` / `<script setup>` | до всего, DOM ещё нет | состояние, composables |
| `onBeforeMount` | перед первой вставкой в DOM | редко нужен |
| `onMounted` | компонент уже в DOM | доступ к DOM, сторонние библиотеки (карты, графики) |
| `onBeforeUpdate` / `onUpdated` | до и после перерисовки | чтение DOM до и после обновления |
| `onBeforeUnmount` / `onUnmounted` | перед удалением и после | снять таймеры, слушатели, подписки |
| `onActivated` / `onDeactivated` | показ и скрытие внутри `<KeepAlive>` | поставить на паузу и возобновить работу |
| `onErrorCaptured` | ошибка в дочернем компоненте | граница ошибок |

Отдельных `beforeCreate` и `created` в Composition API нет: их работу делает сам `setup()`.

В Vue 3 переименовали хуки удаления: `beforeDestroy` → `beforeUnmount`, `destroyed` → `unmounted`.

## Пример: подписка без утечки

```vue
<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';

const width = ref(0);            // no window access here: setup also runs on SSR
const onResize = () => { width.value = window.innerWidth; };

onMounted(() => {
  onResize();
  window.addEventListener('resize', onResize);
});

onBeforeUnmount(() => {
  window.removeEventListener('resize', onResize); // otherwise the listener leaks
});
</script>
```

**Почему так:**
1. В `setup` к `window` не обращаемся: при SSR этот код выполняется и на сервере, где `window` нет.
2. В `onMounted` код выполняется только в браузере, и DOM уже есть.
3. Слушатель на `window` живёт дольше компонента. Без отписки он останется в памяти и будет обновлять уже удалённый компонент.

> [!interview] На собесе спросят
> - **«Где делать запрос к API?»** Можно прямо в `setup`: запрос не зависит от DOM. Если нужен DOM — в `onMounted`. В Nuxt для SSR есть `useFetch` и `useAsyncData`.
> - **«Почему `onMounted` не вызвался при переходе с `/users/1` на `/users/2`?»** Router переиспользует тот же экземпляр компонента. Нужно следить за `route.params` (см. [[09 Vue Router основы|Vue Router]]).
> - **«Что меняет `<KeepAlive>`?»** Компонент не удаляется при скрытии, поэтому вместо `unmounted` и `mounted` вызываются `deactivated` и `activated`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - В каком хуке впервые доступен DOM?
> - Что нужно делать в `onBeforeUnmount` и что будет, если этого не сделать?
> - Почему нельзя обращаться к `window` прямо в `setup` при SSR?
> - Какие хуки вызываются у компонента внутри `<KeepAlive>`?
>
> Ответы — в [[Vue — карточки|карточках]] (колода `frontend/vue`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[04 computed watch и watchEffect\|computed и watch]] | [[00 Vue\|Vue]] | [[06 Props emits и v-model\|Props, emits и v-model]] |

**Подробно в справочнике:**
- [[interview-vue#Bonus: Vue Lifecycle Hooks Reference Table|Vue Lifecycle Hooks]]
- [[interview-vue#SSR-specific considerations|SSR-specific considerations]]
