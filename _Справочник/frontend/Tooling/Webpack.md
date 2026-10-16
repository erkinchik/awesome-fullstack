> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Архитектура фронтенда]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».


## 🔧 What is Webpack?

**Webpack** is a module bundler for JavaScript applications. It analyzes your project structure, resolves dependencies, and bundles everything into optimized assets.

### ✅ Why use it?

- Handles JS, TS, SCSS, images, fonts
- Code splitting and lazy loading
- Tree shaking (removes unused code)
- Transpilation via Babel
- Optimized builds for production

---

## ⚙️ Core Concepts

### 📌 Entry

```js
entry: './src/index.tsx'
```
Defines the main file to start bundling.

---
## 📤 Output

```js
output: {
  filename: 'bundle.js',
  path: path.resolve(__dirname, 'dist')
}
```
Specifies where the output files are stored.

---
### 🧰 Loaders

Transform non-JS files into modules.

Examples:

```js
{
  test: /\.tsx?$/,
  use: 'ts-loader',
  exclude: /node_modules/
},
{
  test: /\.scss$/,
  use: ['style-loader', 'css-loader', 'sass-loader']
}
```

---
### 🔌 Plugins

Extend Webpack features.

Common ones:

```js
new HtmlWebpackPlugin({ template: './src/index.html' })
new MiniCssExtractPlugin()
```

To clean `dist/` before each build, webpack 5 has `output: { clean: true }` built in — `CleanWebpackPlugin` is no longer needed.

---
## 🔄 Mode

```js
mode: 'development' // or 'production'
```
- **development**: detailed logs, fast rebuilds, source maps
    
- **production**: minification, tree shaking, smaller bundles

---

## 🌲 Tree Shaking

> Tree shaking removes unused code from the final bundle.

⚠️ Works only with ES modules (`import/export`).

---

## 🔀 Code Splitting & Lazy Loading

Split bundles into smaller pieces:

```js
const AboutPage = React.lazy(() => import('./AboutPage'))
```

Use with `Suspense` in React:
```js
<Suspense fallback={<Loader />}><AboutPage /></Suspense>
```

---
## 🎯 Babel

Transpiles modern JavaScript to older versions.

`.babelrc` example:

```json
{   
	"presets": ["@babel/preset-env", "@babel/preset-react"] 
}
```
Used via `babel-loader` in Webpack.

---

## ⚡ Alternatives to Webpack

### ✅ Vite

- Uses native ES modules (fast dev)
    
- Built-in support for React/TS
    
- Ideal for modern apps

> I prefer Vite for its blazing-fast startup and HMR.

Other options:

- Parcel
    
- esbuild (Vite used esbuild for dev and Rollup for production builds; since Vite 8 both are replaced by Rolldown, with Oxc for transforms/minification)


---
## 🚀 CI/CD Build Process (for interviews)

> "In CI/CD, I run type checks, linting, unit tests, and Webpack builds using GitHub Actions or GitLab CI. I optimize with dependency caching and build the production version to ensure everything is stable before deploy."

Example steps:

1. Install dependencies
    
2. Run `eslint`, `tsc`, and `jest`
    
3. Build via `webpack --mode production`
    
4. Deploy artifacts or run Docker build