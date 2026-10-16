---
status: 🔴 не начал
---
# Pinia и глобальное состояние во Vue

> [!core] Одной фразой
> Для данных, нужных многим компонентам, есть три уровня: `provide` / `inject` для поддерева, composable с состоянием на уровне модуля для простого случая и Pinia — официальный store для серьёзного приложения.

## Как работает

**`provide` / `inject`** — предок кладёт значение, любой потомок на любой глубине его достаёт. Решает prop drilling. Видно только внутри поддерева. Подходит для темы, локали, контекста формы.

**Composable-синглтон** — ref объявлен на уровне модуля, вне функции. Модуль выполняется один раз, поэтому все компоненты получают одно и то же состояние.

**Pinia** — store, который официально рекомендуется для Vue 3 вместо Vuex:
- store объявляется через `defineStore`, в стиле Options (`state`, `getters`, `actions`) или как setup-функция с `ref` и `computed`;
- мутаций, как в Vuex, нет: состояние меняют actions или сам компонент;
- store'ы плоские, без вложенных namespaced-модулей; один store может использовать другой;
- есть devtools, поддержка SSR и полноценный вывод типов в TypeScript.

## Пример: store и ловушка деструктуризации

```js
// stores/user.js
export const useUserStore = defineStore('user', () => {
  const user = ref(null);
  const isLoggedIn = computed(() => user.value !== null);
  async function login(creds) { user.value = await api.login(creds); }
  return { user, isLoggedIn, login };
});
```

```js
// in a component
const store = useUserStore();

const { user } = store;                          // ❌ loses reactivity
const { user: userRef, isLoggedIn } = storeToRefs(store); // ✅ refs
const { login } = store;                         // functions can be destructured
```

**Почему так:** store — это reactive-объект. Деструктуризация читает значение один раз и теряет связь, как у любого `reactive`. `storeToRefs` превращает state и getters в ref'ы, связанные со store. Actions — обычные функции, им реактивность не нужна.

| | `provide` / `inject` | composable-синглтон | Pinia |
|---|---|---|---|
| Область | поддерево | всё приложение | всё приложение |
| Devtools | нет | нет | да |
| SSR | безопасно | состояние общее для всех запросов | безопасно |

> [!interview] На собесе спросят
> - **«Почему Pinia, а не Vuex?»** Нет мутаций, меньше шаблонного кода, хорошая типизация. Pinia — официальная рекомендация для Vue 3.
> - **«Чем опасен composable-синглтон при SSR?»** Модуль на сервере загружается один раз, и состояние одного пользователя увидят другие запросы. Pinia создаёт store на каждый экземпляр приложения.
> - **«Как не дать потомку менять то, что пришло через `inject`?»** Передавать `readonly(ref)` и отдельную функцию для изменения.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем Pinia отличается от Vuex?
> - Зачем `storeToRefs`?
> - Когда хватит `provide` / `inject`, а когда нужен store?
> - Чем опасен composable-синглтон при SSR?
>
> Ответы — в [[Vue — карточки|карточках]] (колода `frontend/vue`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[07 Слоты во Vue\|Слоты]] | [[00 Vue\|Vue]] | [[09 Vue Router основы\|Vue Router]] |

**Подробно в справочнике:**
- [[interview-vue#Bonus: Pinia vs Vuex Basics|Pinia vs Vuex]]
- [[interview-vue#7. Global State Management Without Vuex/Pinia (provide/inject) 🟡|Global State без store (provide/inject)]]
