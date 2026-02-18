# Event Loop & Async JavaScript Execution

## 🌐 The Window Object

> [!info] What is the Window Object? The **Window Object** is a special global object that represents the browser window and provides access to browser features.

### When Does Window Object Appear?

```javascript
console.log(window);
```

> [!abstract] Window Object Lifecycle **Creation Timeline:**
> 
> 1. 📦 **Global Execution Context (GEC)** is created
> 2. 🪟 **Window Object** comes along with GEC
> 3. 📥 Both are pushed to the **Call Stack**
> 4. ✨ This happens **BEFORE** any code executes
> 5. 💾 Window Object stays in memory until GEC is removed

### Key Characteristics

|Feature|Description|
|---|---|
|**Creation Time**|Before any code execution|
|**Lifetime**|Entire duration of GEC in call stack|
|**Availability**|Accessible anywhere in the program|
|**Contents**|Predefined variables and functions|
|**Scope**|Everything attached to it is global|

> [!success] Why Can We Use Window Properties Anywhere? Since the Window Object is created **before** our code runs and exists in memory throughout execution, we can access any property attached to it from anywhere in our program.

---

## 🎯 Accessing Window Properties

### Two Ways to Call Window Methods

```javascript
// Method 1: Explicit window reference
window.setTimeout(() => console.log("Hello"), 1000);

// Method 2: Direct call (relies on scope chain)
setTimeout(() => console.log("Hello"), 1000);
```

> [!tip] How They Differ

#### Method 1: `window.setTimeout()`

- ✅ **Direct access** to Window Object property
- 🎯 Works even inside local function scope
- 🔍 Bypasses scope chain lookup
- 📍 Explicitly references global Window Object

#### Method 2: `setTimeout()`

- 🔗 **Depends on scope chain** to find function
- 🔍 Searches local scope first, then global
- 🌐 Eventually finds it in global scope (Window Object)

**Execution Flow for Method 2:**

1. Check **local scope** of current function
2. If not found → Check **parent scope**
3. Continue up the scope chain
4. Find in **global scope** (Window Object)
5. Execute the function

---

## 📦 Variables and Window Object

### Example 1: Simple Object

```javascript
var obj = {
  a: 5,
};

console.log(window.obj); // { a: 5 }
console.log(obj.a);      // 5
```

> [!note] How It Works When `obj` is created with `var`:
> 
> 1. Created in memory during hoisting
> 2. Attached to **Window Object**
> 3. Accessible via global scope
> 4. Can access as `window.obj` or just `obj`

### Example 2: Self-Referencing Error ❌

```javascript
var obj = {
  a: 5,
  b: obj.a,  // ❌ ReferenceError!
};
```

> [!danger] Why This Fails **Problem:** `obj` is `undefined` at the time we try to access `obj.a`
> 
> **Execution Order:**
> 
> 1. Memory allocation starts
> 2. `obj` is being created (not yet complete)
> 3. Trying to access `obj.a` before `obj` exists
> 4. Result: "Cannot read property 'a' of undefined"
> 
> **Key Point:** We can only access an object **after** it's successfully stored in memory, not during its creation.

---

## 🌍 Web APIs - Browser Features

> [!abstract] What are Web APIs? **Web APIs** are features provided by the **browser** to the JavaScript Engine, enabling functionality beyond core JavaScript.

### Common Web APIs

|API|Purpose|
|---|---|
|`setTimeout()` / `setInterval()`|Timers|
|`DOM APIs`|Document manipulation|
|`fetch()`|HTTP requests|
|`localStorage` / `sessionStorage`|Storage|
|`console`|Logging|
|`location` / `history`|URL/Navigation|
|`geolocation`|Location services|
|`WebSocket`|Real-time communication|

> [!important] Key Facts About Web APIs
> 
> **Access:**
> 
> - 🪟 Browser provides access through **Window Object**
> - 🌐 Available in **global scope**
> - 📍 Part of browser environment, **not JavaScript itself**
> 
> **Environment:**
> 
> - ✅ Available in **browser** environment
> - ❌ **NOT** available in Node.js (has its own APIs)
> - 🔄 Different environments provide different APIs

### Web APIs Are NOT JavaScript

```javascript
// These are NOT part of JavaScript language:
setTimeout()  // ❌ Not JS - Browser API
fetch()       // ❌ Not JS - Browser API
console.log() // ❌ Not JS - Browser API
document      // ❌ Not JS - Browser API

// These ARE part of JavaScript:
Array         // ✅ JavaScript
Object        // ✅ JavaScript
Promise       // ✅ JavaScript (ES6+)
Math          // ✅ JavaScript
```

---

## 🏗️ JavaScript Runtime Environment

> [!abstract] Complete Picture **Browser → JS Engine → Call Stack**
> 
> JavaScript runtime environment is a **software environment** that provides infrastructure for executing JavaScript code.

### Components of Runtime Environment

```mermaid
graph TB
    A[JavaScript Runtime Environment] --> B[JS Engine]
    A --> C[Web APIs]
    A --> D[Event Loop]
    A --> E[Callback Queue]
    A --> F[Microtask Queue]
    A --> G[Call Stack]
    
    B --> G
    C --> E
    C --> F
    D --> G
    D --> E
    D --> F
```

---

## 🔧 Core Components Explained

### 1️⃣ JS Engine

> [!info] The Core
> 
> - **Interprets** and **executes** JavaScript code
> - Examples: V8 (Chrome), SpiderMonkey (Firefox), JavaScriptCore (Safari)
> - Contains the **Call Stack** where functions execute

### 2️⃣ Runtime Library (Web APIs)

> [!info] Extended Features
> 
> - **Pre-built functions** and objects
> - Extends core JavaScript features
> - Browser provides **Web APIs** to JS Engine
> - Platform-specific (different in browser vs Node.js)

### 3️⃣ Event Loop ⭐

> [!success] The Coordinator **Mechanism that handles asynchronous operations**
> 
> **Responsibilities:**
> 
> - 🔄 Manages execution of callback functions
> - 👀 Continuously monitors Call Stack and queues
> - 📤 Transfers callbacks from queues to Call Stack
> - ⏱️ Responds to events and timers
> 
> **How It Works:**
> 
> 1. Monitors Call Stack (is it empty?)
> 2. Checks Microtask Queue (any callbacks?)
> 3. Checks Callback Queue (any callbacks?)
> 4. If Call Stack empty → Move callback to stack
> 5. Repeat continuously

**Condition for Execution:**

```
IF (Call Stack is empty) AND (GEC is popped) THEN
  Transfer callback from queue to Call Stack
ELSE KEEP MONITORING CALLSTACK
```

### 4️⃣ Callback Queue (Task Queue)

> [!info] Regular Callbacks **Holds callback functions from:**
> 
> - `setTimeout` / `setInterval`
> - DOM events (click, keypress, etc.)
> - `setImmediate` (Node.js)
> 
> **Priority:** Lower (executes after Microtask Queue)

### 5️⃣ Microtask Queue ⭐

> [!success] High-Priority Callbacks **Holds callback functions from:**
> 
> - `Promise.then()` / `Promise.catch()` / `Promise.finally()`
> - `async/await`
> - `MutationObserver`
> - `queueMicrotask()`
> 
> **Priority:** Higher (executes before Callback Queue)

---

## 📊 Queue Priority

> [!important] Execution Order **Event Loop Priority:**
> 
> 1. 🥇 **Call Stack** - Currently executing synchronous code
> 2. 🥈 **Microtask Queue** - Promises, async/await, MutationObserver
> 3. 🥉 **Callback Queue** - setTimeout, DOM events
> 
> **Rule:** Event loop will transfer **ALL** callbacks from Microtask Queue first, then move to Callback Queue.

```javascript
// Example demonstrating priority
setTimeout(() => console.log('Callback Queue'), 0);

Promise.resolve().then(() => console.log('Microtask Queue'));

console.log('Call Stack');

// Output:
// Call Stack
// Microtask Queue
// Callback Queue
```

---

## 🎬 Complete Async Execution Example

```javascript
console.log("Start");

setTimeout(function cbT() {
  console.log("CB setTimeout");
}, 5000);

fetch("https://jsonplaceholder.typicode.com/users").then(function cbF() {
  console.log("CB fetch");
});

console.log("End");
```

**Output:**

```
Start
End
CB fetch
CB setTimeout (after 5 seconds)
```

---

## 🔍 Detailed Execution Flow

### Phase 1: Memory Allocation (Hoisting)

> [!note] Before Code Execution
> 
> **What Happens:**
> 
> - ✅ GEC created and pushed to Call Stack
> - ✅ Variables are hoisted (if any with `var`)
> - ✅ Function declarations are stored
> - ⚠️ `setTimeout` and `fetch` **immediately start executing**
> 
> **Key Point:** Even if timer expires or fetch completes, callbacks **cannot execute** until GEC finishes!

**Why Can't They Execute?**

- 🚫 GEC is still in Call Stack
- 🚫 Synchronous code must complete first
- ⏳ Callbacks wait in their respective queues

**Parallel Execution:**

```
Memory Allocation Phase:
├── setTimeout timer starts (5000ms)  ⏲️
├── fetch API call sent (completes ~200ms) 🌐
└── Both run in Web API environment
```

---

### Phase 2: Code Execution

> [!abstract] Step-by-Step Execution

| Step | Action                         | Call Stack | Callback Queue | Microtask Queue |
| ---- | ------------------------------ | ---------- | -------------- | --------------- |
| 1    | `console.log("Start")`         | GEC        | Empty          | Empty           |
| 2    | Register `cbT` in Web API      | GEC        | Empty          | Empty           |
| 3    | Register `cbF` in Web API      | GEC        | Empty          | Empty           |
| 4    | `console.log("End")`           | GEC        | Empty          | Empty           |
| 5    | GEC pops off                   | Empty      | Empty          | `cbF` ready     |
| 6    | Event Loop pushes `cbF`        | `cbF`      | Empty          | Empty           |
| 7    | `console.log("CB fetch")`      | `cbF`      | Empty          | Empty           |
| 8    | `cbF` pops off                 | Empty      | `cbT` ready    | Empty           |
| 9    | Event Loop pushes `cbT`        | `cbT`      | Empty          | Empty           |
| 10   | `console.log("CB setTimeout")` | `cbT`      | Empty          | Empty           |
| 11   | `cbT` pops off                 | Empty      | Empty          | Empty           |

---

### Detailed Step-by-Step

#### Step 1-4: Synchronous Execution

```javascript
// Step 1: Print "Start"
console.log("Start"); // ✅ Executes immediately

// Step 2: setTimeout registered
setTimeout(function cbT() { ... }, 5000);
// → Timer starts in Web API environment
// → Will move to Callback Queue after 5000ms

// Step 3: fetch registered
fetch("...").then(function cbF() { ... });
// → API call sent in Web API environment
// → Will move to Microtask Queue when resolved (~200ms)

// Step 4: Print "End"
console.log("End"); // ✅ Executes immediately
```

**At this point:**

- ✅ "Start" printed
- ✅ "End" printed
- ⏳ `cbT` waiting (timer not expired yet)
- ✅ `cbF` ready in Microtask Queue (~200ms passed)

#### Step 5-7: Microtask Queue Execution

```javascript
// Step 5: GEC finishes and pops off
// Call Stack is now EMPTY

// Step 6: Event Loop checks:
// 1. Call Stack empty? ✅ Yes
// 2. Microtask Queue has callbacks? ✅ Yes (cbF)
// → Push cbF to Call Stack

// Step 7: Execute cbF
function cbF() {
  console.log("CB fetch"); // ✅ Prints "CB fetch"
}
// → cbF execution context pops off
```

#### Step 8-11: Callback Queue Execution

```javascript
// Step 8: Timer expires (5000ms passed)
// cbT moves to Callback Queue

// Step 9: Event Loop checks:
// 1. Call Stack empty? ✅ Yes
// 2. Microtask Queue empty? ✅ Yes
// 3. Callback Queue has callbacks? ✅ Yes (cbT)
// → Push cbT to Call Stack

// Step 10: Execute cbT
function cbT() {
  console.log("CB setTimeout"); // ✅ Prints "CB setTimeout"
}
// → cbT execution context pops off

// Step 11: Program complete
```

---

## 🎯 Why This Order?

> [!success] Execution Priority Explained
> 
> **Why "CB fetch" prints before "CB setTimeout"?**
> 
> 1. ⚡ `fetch` completes faster (~200ms)
> 2. 🥈 Goes to **Microtask Queue** (high priority)
> 3. ⏰ `setTimeout` expires later (5000ms)
> 4. 🥉 Goes to **Callback Queue** (lower priority)
> 5. 🏆 **Microtask Queue always executes first!**
> 
> **If setTimeout was 0ms: if callback function is present inside callback queue and the microtask queue is empty**
> 1. Now, the Callback queue would execute first.
> 2. The callback function from microtask queue will only execute first if both the callbacks are present (the one from callback queue as well as microtask queue because microtask queue has a much higher priority) 
> 
> This is by design in JavaScript event loop

---

## 🎓 Importance of Event Loop

> [!abstract] Why Event Loop Matters

### Critical Functions:

1. **Monitoring** 👀
    - Continuously watches Call Stack
    - Checks queue status
    - Determines when to transfer callbacks
2. **Coordination** 🔄
    - Manages async operation timing
    - Ensures proper execution order
    - Prevents blocking
3. **Non-Blocking I/O** ⚡
    - Allows JavaScript to be asynchronous
    - Despite being single-threaded
    - Enables concurrent operations

> [!danger] Without Event Loop
> 
> - ❌ No async operations
> - ❌ Browser would freeze during I/O
> - ❌ No setTimeout/fetch/events
> - ❌ JavaScript would be synchronous only

---

## 🎯 Importance of Callback Queue

> [!success] Why We Need Callback Queue

### Problem Without Queue:

```javascript
// Without Callback Queue, each Web API would need:
setTimeout(() => {
  // Logic to check if Call Stack is empty
  // Logic to push callback to Call Stack
  // Duplicate code for every API!
}, 1000);

fetch('url').then(() => {
  // Same logic repeated!
  // Check Call Stack
  // Push to Call Stack
});

// This violates DRY principle!
```

### Solution: Centralized Queue

> [!tip] Benefits of Callback Queue

**1. Code Reusability** 🔄

- Single place for "push to Call Stack" logic
- No duplication across different Web APIs
- Decoupled from individual APIs

**2. Better Visibility** 👁️

- See **exact order** of pending callbacks
- Easy debugging (inspect queue state)
- Clear execution sequence

**3. Order Maintenance** 📋

- Guarantees FIFO (First In, First Out)
- Predictable execution order
- Easier to reason about code flow

**4. Separation of Concerns** 🎯

- Web APIs handle their specific tasks
- Queue handles execution ordering
- Event Loop handles coordination

---

## 🔬 Visual Summary

```
┌─────────────────────────────────────────────────────────┐
│                    WEB APIs ENVIRONMENT                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐             │
│  │setTimeout│  │  fetch   │  │   DOM    │             │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘             │
│       │             │             │                     │
└───────┼─────────────┼─────────────┼─────────────────────┘
        │             │             │
        ↓             ↓             ↓
  ┌──────────┐  ┌──────────────┐  ┌──────────┐
  │ Callback │  │  Microtask   │  │ Callback │
  │  Queue   │←─│    Queue     │→ │  Queue   │
  └────┬─────┘  └──────┬───────┘  └────┬─────┘
       │               │               │
       └───────────────┼───────────────┘
                       ↓
                 ┌──────────┐
                 │Event Loop│ ← Continuously monitors
                 └────┬─────┘
                      ↓
                 ┌──────────┐
                 │Call Stack│
                 └──────────┘
```

---

## 📚 Key Takeaways

> [!abstract] Summary

### Window Object:

- 🪟 Created **before** any code executes
- 🌐 Provides access to **Web APIs**
- 💾 Stays in memory with GEC
- 🎯 Accessible anywhere in program

### Web APIs:

- 🌍 Provided by **browser**, not JavaScript
- 🔌 Accessed through Window Object
- ⚙️ Handle async operations
- 📍 Environment-specific (browser vs Node.js)

### Event Loop:

- 🔄 Enables **async JavaScript**
- 👀 Monitors Call Stack and queues
- 📤 Transfers callbacks to Call Stack
- ⚡ Makes JavaScript non-blocking

### Queue Priority:

- 🥇 **Call Stack** (currently executing)
- 🥈 **Microtask Queue** (Promises, async/await)
- 🥉 **Callback Queue** (setTimeout, events)

### Execution Rules:

- ✅ Sync code executes first
- ✅ Microtasks execute before callbacks
- ✅ Call Stack must be empty for async
- ✅ GEC must complete before callbacks

---

## Next topic: [[JS Engine]]