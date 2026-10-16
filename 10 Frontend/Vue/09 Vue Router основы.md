---
status: 🔴 не начал
---
# Vue Router: основы

> [!core] Одной фразой
> Vue Router сопоставляет URL с компонентом и показывает его в `<RouterView>` без перезагрузки страницы. Guards решают, пускать ли пользователя на маршрут.

## Как работает

- **Маршруты** — массив `{ path, component }`. Динамический параметр пишется через двоеточие: `/users/:id`.
- **Чтение параметров** — `useRoute().params.id` в `<script setup>` или `$route.params.id` в шаблоне.
- **Переходы** — `<RouterLink to="/about">` в шаблоне или `router.push(...)` в коде.
- **Ленивая загрузка** — `component: () => import('./UserPage.vue')`: код страницы скачивается при первом переходе на неё.
- **Guards:**
  - `router.beforeEach((to, from) => ...)` — глобальная проверка перед каждым переходом;
  - `beforeEnter` в описании маршрута — только для него;
  - `onBeforeRouteLeave` и `onBeforeRouteUpdate` — внутри компонента;
  - `router.afterEach` — после перехода, отменить его уже нельзя (аналитика, заголовок страницы).

Guard возвращает: `false` — отменить переход, объект маршрута — перенаправить, ничего или `true` — пропустить. Третий аргумент `next` ещё поддерживается, но возвращать значение проще.

## Пример: закрытые страницы

```js
const routes = [
  {
    path: '/login',
    name: 'Login',
    component: () => import('./Login.vue'),
  },
  {
    path: '/users/:id',
    component: () => import('./UserPage.vue'),
    meta: { requiresAuth: true },
  },
];

router.beforeEach((to) => {
  if (
    to.meta.requiresAuth &&
    !auth.isLoggedIn &&
    to.name !== 'Login'
  ) {
    return { name: 'Login', query: { redirect: to.fullPath } };
  }
});
```

```js
// UserPage.vue: /users/1 -> /users/2 reuses the same instance
const route = useRoute();
watch(
  () => route.params.id,
  (id) => loadUser(id),
  { immediate: true },
);
```

**Почему так:**
1. `beforeEach` проверяет `meta.requiresAuth` у каждого перехода и перенаправляет на логин, запомнив, куда шёл пользователь.
2. Проверка `to.name !== 'Login'` защищает от бесконечного перенаправления.
3. При смене только параметра Router не пересоздаёт компонент, и `onMounted` второй раз не вызовется. Поэтому за `route.params.id` следит `watch`.

> [!interview] На собесе спросят
> - **«Защищает ли guard данные?»** Нет. Это только удобство интерфейса: код фронтенда можно обойти. Права проверяет бэкенд на каждом запросе.
> - **«`createWebHistory` или `createWebHashHistory`?»** History mode даёт чистые URL, но серверу нужно отдавать `index.html` на любой путь. Hash mode (`/#/users`) работает без настройки сервера.
> - **«Почему не обновились данные при переходе `/users/1` → `/users/2`?»** Компонент переиспользуется. Нужен `watch` на параметр или `onBeforeRouteUpdate`.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что может вернуть navigation guard и что это значит?
> - Почему при переходе с `/users/1` на `/users/2` данные не обновились и как это исправить?
> - Защищает ли guard на фронтенде данные от неавторизованного доступа?
>
> Ответы — в [[Vue — карточки|карточках]] (колода `frontend/vue`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[08 Pinia и глобальное состояние\|Pinia]] | [[00 Vue\|Vue]] | [[10 Производительность во Vue\|Производительность]] |

**Подробно в справочнике:**
- [[interview-vue#4. Dynamic Component Loading (Lazy Loading) 🟡|Dynamic Component Loading]]
- Отдельного раздела про Router в справочнике нет: [Vue Router — Navigation Guards](https://router.vuejs.org/guide/advanced/navigation-guards.html)
