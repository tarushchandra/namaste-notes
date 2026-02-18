1. JS is a single threaded synchronous language.
    - Single threaded language means it has only one call stack through which it needs to execute all of its code
    - Synchronous language means it executes the code line by line without creating any gaps or jumping from 1 line to another


# JavaScript - Single Threaded & Synchronous

#javascript #fundamentals #execution-model

## Core Definition

> [!important] Key Concept JavaScript is a **single-threaded, synchronous** language.

---

## What Does This Mean?

### 🧵 Single Threaded

**Definition:** JavaScript has only **one call stack** through which it executes all of its code.

**Implications:**

- Only one task can be executed at a time
- One call stack = one thread of execution
- Cannot run multiple operations simultaneously (in the main thread)

```javascript
function taskOne() {
  console.log("Task 1");
}

function taskTwo() {
  console.log("Task 2");
}

taskOne();  // Executes first
taskTwo();  // Waits for taskOne to complete
```

**Call Stack Behavior:**

```
┌─────────────┐
│  taskTwo()  │  ← Executes second
├─────────────┤
│  taskOne()  │  ← Executes first
├─────────────┤
│  Global EC  │
└─────────────┘
```

### ⏱️ Synchronous

**Definition:** JavaScript executes code **line by line** without creating any gaps or jumping from one line to another.

**Characteristics:**

- Sequential execution
- Each line waits for the previous line to complete
- No automatic parallelism
- Blocking behavior by default

```javascript
console.log("First");   // Line 1: Executes
console.log("Second");  // Line 2: Waits for Line 1, then executes
console.log("Third");   // Line 3: Waits for Line 2, then executes

// Output (in order):
// First
// Second
// Third
```

---

## Visual Representation

### Single Thread Execution Flow

```
Start
  ↓
Line 1 → Execute → Complete
  ↓
Line 2 → Execute → Complete
  ↓
Line 3 → Execute → Complete
  ↓
End
```

**No jumping, no skipping, no parallel execution!**

---

## Real-World Analogy

Think of JavaScript like a **single cashier at a store**:

|Concept|Store Analogy|
|---|---|
|Single Threaded|Only **one cashier** serving customers|
|Synchronous|Customers are served **one at a time, in order**|
|Call Stack|The **queue** of customers waiting|

The cashier must finish with one customer before starting with the next. No multitasking!

---

## Common Misconception

> [!warning] Wait, but what about async/await and callbacks? While JavaScript is single-threaded and synchronous by nature, it can handle **asynchronous operations** using:
> 
> - Web APIs (browser features)
> - Event Loop
> - Callback Queue
> 
> These allow JavaScript to appear asynchronous, but the core language remains single-threaded!

---

## Comparison Table

|Feature|JavaScript|Multi-threaded Languages (Java, C++)|
|---|---|---|
|Call Stacks|1|Multiple|
|Execution|Sequential|Can be parallel|
|Complexity|Simpler|More complex|
|Race Conditions|Rare|Common|


---
## Example: Blocking Behavior

```javascript
console.log("Start");

// This blocks the thread for 3 seconds
for (let i = 0; i < 3000000000; i++) {
  // Heavy computation
}

console.log("End");

// "Start" appears immediately
// Then there's a long pause (blocking!)
// Then "End" appears
```

> [!caution] Problem with Synchronous Blocking If one operation takes too long, it blocks everything else. This is why we need asynchronous patterns!


---
## Key Takeaways

- [x] JavaScript = One call stack = Single threaded
- [x] Code executes line by line = Synchronous
- [x] No automatic parallel execution
- [x] Each operation must complete before the next begins
- [x] Asynchronous behavior is achieved through browser APIs, not multi-threading

---
## Next Topic: [[Execution Context|Execution Context]]
