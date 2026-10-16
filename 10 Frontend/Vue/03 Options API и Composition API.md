---
status: 🔴 не начал
---
# Options API и Composition API

> [!core] Одной фразой
> Options API раскладывает код компонента по типам (`data`, `computed`, `methods`), а Composition API — по задачам, внутри `setup()` или `<script setup>`. Логику из Composition API легко вынести в переиспользуемую функцию — composable.

## Как работает

**Options API** — компонент описывается объектом с опциями. Всё доступно через `this`. Логика одной задачи (например, загрузки пользователя) размазана по `data`, `watch`, `methods` и `mounted`.

**Composition API** — состояние и логика объявляются функциями: `ref`, `computed`, `watch`, `onMounted`. Код одной задачи лежит рядом. С `<script setup>` всё объявленное сразу доступно в шаблоне.

**Composable** — обычная функция `useXxx()`, которая создаёт ref'ы, вешает watch и хуки и возвращает нужное. Это замена mixins из Vue 2.

Чем плохи mixins:
- непонятно, откуда в компоненте взялось поле — из какого mixin;
- два mixin с одинаковым полем конфликтуют;
- TypeScript плохо выводит типы через `this`.

Options API **не устарел** и поддерживается в Vue 3.

## Пример: composable вместо mixin

```js
// composables/useMouse.js
import { ref, onMounted, onUnmounted } from 'vue';

export function useMouse() {
  const x = ref(0);
  const y = ref(0);
  const update = (e) => {
    x.value = e.pageX;
    y.value = e.pageY;
  };
  onMounted(() => window.addEventListener('mousemove', update));
  onUnmounted(() => window.removeEventListener('mousemove', update));
  return { x, y };
}
```

```vue
<script setup>
import { useMouse } from './composables/useMouse';
const { x, y } = useMouse(); // explicit source, no name clashes
</script>
```

**Почему так:** состояние, подписка и отписка лежат в одной функции. В компоненте видно, откуда пришли `x` и `y`, и их можно переименовать при деструктуризации. Каждый вызов `useMouse()` создаёт свои ref'ы, поэтому компоненты не делят состояние.

> [!interview] На собесе спросят
> - **«Что выбрать для нового проекта?»** Composition API: группировка по задачам, composables и полноценный вывод типов в TypeScript.
> - **«Чем composable отличается от mixin?»** Composable явно возвращает значения, их источник виден, конфликтов имён нет. Mixin молча подмешивает поля в `this`.
> - **«Как сделать composable с общим состоянием?»** Объявить ref на уровне модуля, вне функции. Тогда все вызовы получат одно и то же состояние (см. [[08 Pinia и глобальное состояние|Pinia и глобальное состояние]]).

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем Options API отличается от Composition API?
> - Что такое composable и чем он лучше mixin?
> - Устарел ли Options API в Vue 3?
>
> Ответы — в [[Vue — карточки|карточках]] (колода `frontend/vue`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[02 ref и reactive во Vue\|ref и reactive]] | [[00 Vue\|Vue]] | [[04 computed watch и watchEffect\|computed и watch]] |

**Подробно в справочнике:**
- [[interview-vue#Bonus: Options API vs Composition API Comparison|Options API vs Composition API]]
