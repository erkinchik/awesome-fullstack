---
status: 🔴 не начал
---
# Service Worker и стратегии кэширования

> [!core] Одной фразой
> Service Worker — скрипт в отдельном потоке, который стоит между страницей и сетью как прокси. Он перехватывает каждый `fetch` и сам решает, отдать ответ из Cache API или сходить в сеть. Так делают офлайн-режим и PWA.

## Как работает

- **Жизненный цикл:** `register` → `install` (заранее кладём оболочку приложения в кэш) → `activate` (удаляем кэши старых версий) → `fetch` (перехват запросов).
- Работает только по HTTPS (и на `localhost`), нет доступа к DOM.
- Браузер может остановить воркер в любой момент простоя, поэтому состояние в переменных не хранят. Фоновую работу продлевают через `event.waitUntil()`.
- Новая версия воркера ждёт, пока закроются все вкладки со старой. `skipWaiting()` ускоряет это.

**Стратегии:**

| Стратегия | Как | Для чего |
|:---|:---|:---|
| Cache first | кэш, иначе сеть | шрифты, иконки, бандлы с хешем |
| Network first | сеть, при ошибке кэш | лента, данные пользователя |
| Stale-while-revalidate | сразу кэш, в фоне обновить | аватары, некритичные данные |
| Network only / cache only | без вариантов | платежи / офлайн-оболочка |

## Пример: stale-while-revalidate

```js
self.addEventListener('fetch', (event) => {
  event.respondWith(
    (async () => {
      const cache = await caches.open('runtime-v1');
      const cached = await cache.match(event.request);

      const update = fetch(event.request).then((res) => {
        cache.put(event.request, res.clone()); // body can be read only once
        return res;
      });
      // keep the worker alive until the cache is updated
      event.waitUntil(
        update.catch((err) =>
          console.warn('revalidate failed', event.request.url, err),
        ),
      );

      return cached || update;
    })(),
  );
});
```

**Почему так:**
1. Если ответ есть в кэше, пользователь получает его мгновенно.
2. Параллельно идёт запрос в сеть, и следующий визит увидит свежие данные.
3. `clone()` нужен, потому что тело ответа — поток: его можно прочитать один раз, а нужно дважды — в кэш и странице.
4. `waitUntil` не даёт браузеру остановить воркер, пока обновление не записалось.

> [!interview] На собесе спросят
> - **«Чем Cache API отличается от HTTP-кэша?»** HTTP-кэшем управляет сервер заголовками. Cache API управляет ваш JS: что класть, когда удалять, что отдавать офлайн.
> - **«Главный риск Service Worker?»** Ошибка в стратегии надолго показывает пользователям старый сайт. Поэтому кэши версионируют и чистят в `activate`.
> - **«Какую стратегию для API?»** Обычно network first или stale-while-revalidate. Cache first для API почти всегда отдаёт устаревшие данные.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Что такое Service Worker и что он умеет?
> - Опиши стратегии cache first, network first и stale-while-revalidate.
> - Зачем вызывать `response.clone()` перед `cache.put()`?
> - Как удалить кэш старой версии приложения?
>
> Ответы — в [[Браузер — карточки|карточках]] (колода `frontend/browser`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[09 HTTP-кэш в браузере\|HTTP-кэш]] | [[00 Браузер\|Браузер]] | [[11 Resource hints preload prefetch preconnect\|Resource hints]] |

**Подробно в справочнике:**
- [[Service Worker Cache|Service Worker Cache]]
- [[Caching Strategies#🧰 Summary Table|Caching Strategies — сравнение]]
- [[Caching Strategies#6. 🆕 Versioned Cache + Activation Cleanup|Versioned Cache + Activation Cleanup]]
