> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Асинхронный JavaScript]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».


The **browser’s rendering process** is deeply tied to the **JavaScript Event Loop**. Although JS is single-threaded, rendering happens **between tasks** when the main thread is free.

---

## 🔁 Event Loop Cycle (with Rendering Step)

Each tick of the Event Loop typically follows this pattern:

1. Run all **synchronous JavaScript** (call stack)
2. Execute all **microtasks** (`Promise.then`, `async/await`, etc.)
3. **✅ Render** if needed (layout → paint → composite)
4. Run the next **macrotask** (`setTimeout`, `fetch`, events)
5. Repeat

> 🧠 **Rendering only happens when the call stack and microtask queue are empty!**

---

## 🎯 Rendering Happens Between Microtasks and Macrotasks

If a DOM change occurs, the browser schedules a render. But:
- Rendering is **deferred** until the thread is free
- If tasks take too long → **frame drops / jank**
- Target frame rate is ~60 FPS (≈16.66ms per frame)

---

## 🧩 Render Pipeline Stages

When rendering happens, the browser goes through:

1. **Style recalculation**
   - Recomputing styles after DOM/CSSOM changes
2. **Layout (Reflow)**
   - Calculating sizes and positions of elements
3. **Paint**
   - Filling in pixels (colors, borders, text, images)
4. **Composite**
   - Assembling painted layers for the screen

---

## ⚠️ Heavy JavaScript Blocks Rendering

```js
while (true) {} // blocks rendering completely
```

## 🚀 Rendering Tips

- Use `requestAnimationFrame()` to run code **just before rendering**
```js
	requestAnimationFrame(() => {
	  element.style.transform = 'translateX(100px)';
	});
```
 - Avoid animating properties that trigger **layout or paint** (`top`, `width`, `color`)
    
- Use **GPU-accelerated properties** like `transform` and `opacity`


## ✅ Summary

| Stage                              | Description                                                              |
| ---------------------------------- | ------------------------------------------------------------------------ |
| 🧠 JS Execution                    | Call stack runs synchronous JavaScript code                             |
| 🧩 Microtasks                      | Executes tasks like `Promise.then`, `queueMicrotask`, `async/await`     |
| 🎯 requestAnimationFrame callbacks | Invokes functions scheduled to run **before the next repaint**          |
| 🖼️ Rendering                       | Browser performs **layout → paint → composite** if the DOM has changed |
| ⏲️ Macrotasks                     | Executes one queued task like `setTimeout`, `setInterval`, `fetch`, etc |
| 🔁 Next Frame (~16.6ms at 60fps)   | Event loop continues with the next cycle                                |

