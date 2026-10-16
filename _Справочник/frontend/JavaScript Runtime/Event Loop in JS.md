> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Асинхронный JavaScript]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».


The **Event Loop** is the mechanism that enables JavaScript — a single-threaded language — to handle asynchronous operations **non-blockingly** (like timers, network requests, UI updates).

It allows **code execution**, **event handling**, and **task coordination** in the browser (or Node.js).

### 🧵 Why It Matters

JavaScript runs on a **single thread** — meaning it can only do one thing at a time.  
But we want to:

- Fetch data from servers (async)
    
- Wait for timers (setTimeout)
    
- Respond to user input
    
- Update the UI smoothly

The **Event Loop** manages all this efficiently without freezing the page.

## 🧠 Core Components

### 1. **Call Stack**

- A stack data structure where function calls are placed
    
- Executes code **synchronously**
    
- If the stack is busy, nothing else can run


### 2. **Web APIs (in browser)**

- Provided by the browser (or Node.js) to handle:
    
    - `setTimeout`
        
    - `fetch()`
        
    - DOM events
        
    - etc.
    
- These APIs run outside the call stack


### 3. **Callback / Task Queues**

- **Macro-task queue**:
    
    - For `setTimeout`, `setInterval`, `DOM events`, `fetch.then`
        
    - Called "task queue" or "callback queue"
    
- **Micro-task queue**:
    
    - For `Promise.then`, `async/await`, `MutationObserver`, `queueMicrotask`
        
    - Always processed **before** the next macro-task


### 4. **Event Loop**

- Constantly checks:
    
    - Is the **call stack** empty?
        
    - Are there any **microtasks** to run?
        
    - Then runs the next macro-task


### 🔄 Event Loop Flow (Simplified)

1. Execute all synchronous code (top-down) 
2. Move async callbacks (promises, timeouts) into queues 
3. When call stack is empty:   
	 a. Run all microtasks (in order)   
	 b. Take 1 macro-task from queue → run
4. Repeat forever

## 💡 Don't forget to check [[Rendering and Event Loop]]