---
status: 🔴 не начал
---
# Webpack: entry, loaders и plugins

> [!core] Одной фразой
> Webpack начинает с entry, обходит все `import` и собирает граф зависимостей в бандлы. Loaders превращают отдельные файлы (TS, SCSS, картинки) в модули, а plugins работают со сборкой целиком.

## Как работает

1. **Entry** — файл, с которого начинается обход: `./src/index.tsx`.
2. **Граф зависимостей** — Webpack идёт по `import` и находит все модули.
3. **Loaders** — каждый файл, который не является JS, проходит через подходящий loader. Правило `test` выбирает файлы, `use` — цепочку loader'ов.
4. **Plugins** — подключаются к этапам сборки: генерируют HTML, выносят CSS в отдельный файл, задают переменные окружения.
5. **Output** — куда и под какими именами положить результат.
6. **Mode** — `development` (быстрая пересборка, source maps) или `production` (минификация, tree shaking).

| | Loader | Plugin |
|---|---|---|
| Работает с | одним файлом | всей сборкой |
| Задача | преобразовать файл в модуль | всё остальное: HTML, вынос CSS, оптимизации |
| Пример | `ts-loader`, `css-loader` | `HtmlWebpackPlugin`, `MiniCssExtractPlugin` |

## Пример

```js
// webpack.config.js
module.exports = {
  mode: 'production',
  entry: './src/index.tsx',
  output: {
    filename: '[name].[contenthash].js',
    path: path.resolve(__dirname, 'dist'),
    clean: true, // replaces CleanWebpackPlugin in Webpack 5
  },
  module: {
    rules: [
      { test: /\.tsx?$/, use: 'ts-loader', exclude: /node_modules/ },
      {
        test: /\.scss$/,
        use: [
          MiniCssExtractPlugin.loader,
          'css-loader',
          'sass-loader',
        ],
      },
    ],
  },
  plugins: [
    new HtmlWebpackPlugin({ template: './src/index.html' }),
    new MiniCssExtractPlugin(),
  ],
};
```

**Почему так:**
1. Loaders в `use` применяются **справа налево**: `sass-loader` компилирует SCSS в CSS, `css-loader` разбирает `@import` и `url()`, `MiniCssExtractPlugin.loader` передаёт CSS плагину, а тот пишет его в отдельный файл.
2. `[contenthash]` в имени меняется только при изменении содержимого. Браузер может кэшировать файл надолго.
3. `HtmlWebpackPlugin` создаёт `index.html` и сам подставляет в него бандлы с хэшами в именах.

> [!interview] На собесе спросят
> - **«Чем loader отличается от plugin?»** Loader преобразует один файл при импорте. Plugin подключается к этапам сборки и работает с результатом целиком.
> - **«`style-loader` или `MiniCssExtractPlugin`?»** `style-loader` вставляет CSS через тег `<style>` из JS — удобно в разработке. В production CSS выносят в файл: он грузится параллельно и кэшируется отдельно.
> - **«Зачем Babel, если есть TypeScript?»** `babel-loader` с `preset-env` переводит современный JS под целевые браузеры. TS может делать это сам, но Babel быстрее, потому что не проверяет типы.

> [!check] Проверь себя
> Закрой страницу и объясни вслух, не подглядывая:
> - Чем loader отличается от plugin в Webpack?
> - В каком порядке применяются loaders в `use`?
> - Зачем `[contenthash]` в имени файла?
> - Чем отличаются режимы `development` и `production`?
>
> Ответы — в [[Архитектура фронтенда — карточки|карточках]] (колода `frontend/arch`).

---
| ← Назад | Раздел | Дальше → |
|:---|:---:|---:|
| [[06 Архитектура состояния на фронтенде\|Архитектура состояния]] | [[00 Архитектура фронтенда\|Архитектура фронтенда]] | [[08 Code splitting и tree shaking\|Code splitting и tree shaking]] |

**Подробно в справочнике:**
- [[Webpack#⚙️ Core Concepts|Core Concepts]]
- [[Webpack#🧰 Loaders|Loaders]]
- [[Webpack#🔌 Plugins|Plugins]]
- [[Webpack#🔄 Mode|Mode]]
- [[Webpack#🎯 Babel|Babel]]
