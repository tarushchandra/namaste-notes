# JavaScript Async/Await

## Overview

Async/Await is a syntactic sugar built on top of Promises, providing a cleaner and more readable way to handle asynchronous operations. It makes async code look and behave more like synchronous code.

---

## Async Functions - Core Behavior

### Return Value Behavior

```javascript
async function getData() {
  return "Namaste";
}

console.log(getData());
// Promise { <fulfilled>: "Namaste" }
```

> [!info] Async Functions Always Return Promises Async functions **always** return a promise, regardless of what you return inside them.

### Three Return Scenarios

|Scenario|What Happens|Example|
|---|---|---|
|**Return a Promise**|Promise returned directly|`return Promise.resolve(42)`|
|**Return a Value**|Value wrapped in fulfilled promise|`return "hello"` → `Promise { "hello" }`|
|**No Return**|Promise with `undefined` value|`return;` → `Promise { undefined }`|

```javascript
async function example1() {
  return "value";  // Wrapped in promise
}

async function example2() {
  return Promise.resolve("value");  // Returned as-is
}

async function example3() {
  // No return statement
}

example1().then(val => console.log(val));  // "value"
example2().then(val => console.log(val));  // "value"
example3().then(val => console.log(val));  // undefined
```

---

## Two Ways to Handle Promises

### Method 1: Using .then() (Traditional)

```javascript
const promise = new Promise((resolve, reject) => {
  resolve("promise resolved");
});

function getData1() {
  promise.then((res) => console.log("using then CB -", res));
}

getData1();
```

### Method 2: Using await (Modern)

```javascript
const promise = new Promise((resolve, reject) => {
  resolve("promise resolved");
});

async function getData2() {
  const value = await promise;
  console.log("using await -", value);
}

getData2();
```

> [!warning] Await Restriction `await` can **only** be used inside an `async` function.

---

## Execution Flow: .then() vs await

### Using .then()

```javascript
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("promise resolved");
  }, 5000);
});

function getData1() {
  console.log("data 1 starts here -");
  promise.then((res) => console.log("1 -", res));
  console.log("Namaste JS 1");
}

getData1();
```

**Output:**

```
data 1 starts here -
Namaste JS 1
(after 5 seconds)
1 - promise resolved
```

**How it works:**

- `.then()` attaches callback to promise
- JS Engine **immediately moves** to next line
- Callback executes later via microtask queue

### Using await

```javascript
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("promise resolved");
  }, 5000);
});

async function getData2() {
  console.log("data 2 starts here -");
  const value = await promise;
  console.log("Namaste JS 2");
  console.log("2 -", value);
}

getData2();
```

**Output:**

```
data 2 starts here -
(5 second pause)
Namaste JS 2
2 - promise resolved
```

**How it works:**

- `await` **pauses** the function execution
- Waits for promise to resolve
- Then continues to next line
- **Does NOT block** the main thread

---

## Detailed Execution Flow: .then()

### Complete Step-by-Step Process

```javascript
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("promise resolved");
  }, 5000);
});

function getData1() {
  promise.then((res) => console.log(res));
}

getData1();
```

#### Execution Timeline

**T=0ms: Promise Creation**

```
1. Promise constructor executes
2. Callback function runs
3. setTimeout registers callback in Web APIs
4. Returns promise object: { state: "pending", data: undefined }
```

**T=0ms: Function Call**

```
5. getData1() called
6. .then() executed on promise object
7. Callback attached to promise object
8. "this" inside .then() points to promise
9. Function execution completes
10. GEC pops off call stack
```

**T=5000ms: Timer Expires**

```
11. setTimeout callback moves to callback queue
12. Event loop transfers to call stack
13. resolve() called with data
14. Promise state: { state: "fulfilled", data: "promise resolved" }
15. setTimeout callback forms closure with resolve function
```

**T=5000ms: Callback Execution**

```
16. Promise object exposed to JS runtime environment
17. Runtime checks promise state (fulfilled)
18. Retrieves .then() callback
19. Passes data to callback
20. Pushes callback to microtask queue
21. Event loop transfers to call stack
22. Callback executes and logs data
```

> [!tip] Promise Persistence Promise objects are stored in special memory space and **not garbage collected** when GEC is removed. They need to be referenced later, similar to closures.

---

## Detailed Execution Flow: async/await

### Complete Step-by-Step Process

```javascript
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("promise resolved");
  }, 5000);
});

async function getData1() {
  const val = await promise;
  console.log(val);
}

getData1();
```

#### Execution Timeline

**T=0ms: Promise Creation**

```
1. Promise created (same as .then() method)
2. setTimeout registered
3. Promise: { state: "pending", data: undefined }
```

**T=0ms: Async Function Call**

```
4. getData1() called
5. JS Engine encounters "await promise"
6. Function execution PAUSES
7. Waits for promise to complete
```

**T=0ms: GEC Suspension**

```
8. GEC pops off call stack
9. GEC stored in separate memory space (preserves execution state)
10. Call stack now empty for other operations
11. Main thread NOT blocked - browser remains responsive
```

> [!success] Non-Blocking Behavior Even though the function "waits", the call stack is freed up. This allows other async operations to execute, preventing the browser from freezing.

**T=5000ms: Promise Resolution**

```
12. setTimeout callback executes
13. resolve() called
14. Promise: { state: "fulfilled", data: "promise resolved" }
15. Data automatically extracted from promise
```

**T=5000ms: Function Resumption**

```
16. GEC restored to call stack (same state as before)
17. Execution continues from where it paused
18. Variable assignment: val = "promise resolved"
19. console.log(val) executes
20. Function completes
```

> [!info] Synchronous-Like Execution After resumption, code executes **as if it were synchronous** - clean and linear flow.

---

## Multiple Await Statements

### Same Promise, Multiple Awaits

```javascript
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("promise resolved");
  }, 5000);
});

async function handlePromise() {
  console.log("start :-");

  const value1 = await promise;
  console.log("Namaste JS 1");
  console.log(value1);

  const value2 = await promise;
  console.log("Namaste JS 2");
  console.log(value2);
}

handlePromise();
```

**Output:**

```
start :-
(5 second pause)
Namaste JS 1
promise resolved
Namaste JS 2
promise resolved
```

> [!tip] Smart Await
> 
> - **First `await promise`**: Pauses execution (promise is pending)
> - **Second `await promise`**: Immediately extracts data (promise already fulfilled)

**Key Behavior:**

```javascript
// await only holds if promise state is PENDING
await promise;  // Waits if pending

// If promise is already FULFILLED, data extracted synchronously
await promise;  // No waiting needed
```

### Different Promises, Different Timers

```javascript
const promise1 = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("promise resolved 1");
  }, 20000);
});

const promise2 = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("promise resolved 2");
  }, 40000);
});

async function handlePromise() {
  console.log("start :-");

  const value1 = await promise1;
  console.log("Namaste JS 1");
  console.log(value1);

  const value2 = await promise2;
  console.log("Namaste JS 2");
  console.log(value2);
}

handlePromise();
```

**Output:**

```
start :-
(20 seconds - waiting for promise1)
Namaste JS 1
promise resolved 1
(20 more seconds - waiting for promise2)
Namaste JS 2
promise resolved 2
```

**Total Time:** 40 seconds (not 60!)

> [!info] Parallel Timer Execution Both setTimeout timers start simultaneously when promises are created. The function waits for each sequentially.

---

## Real-World Example: Fetch API

```javascript
const URL = "https://api.github.com/users/tarushchandra";

async function getData() {
  const res = await fetch(URL);
  const data = await res.json();
  console.log(data);
}

console.log(getData());
// Returns: Promise { <pending> }
```

**Why pending?**

- `getData()` is called synchronously
- Returns promise immediately
- Actual execution happens asynchronously

---

## How Async Functions Execute

> [!warning] Critical Understanding **Calling** an async function is **synchronous**, but the **execution** inside it can be asynchronous.

### Execution Patterns

#### Pattern 1: No Async Operations

```javascript
async function syncExecution() {
  console.log("1");
  const result = 10 + 20;
  console.log("2");
  return result;
}

console.log("start");
syncExecution().then(val => console.log(val));
console.log("end");
```

**Output:**

```
start
1
2
end
30
```

> [!info] Fully Synchronous If there's no async code (await, setTimeout, etc.), the function executes **completely synchronously** except for the promise return.

#### Pattern 2: With Async Operations

```javascript
async function asyncExecution() {
  console.log("1");
  const data = await fetch(URL);  // Async operation
  console.log("2");
  return data;
}

console.log("start");
asyncExecution();
console.log("end");
```

**Output:**

```
start
1
end
(later when fetch completes)
2
```

**Execution Flow:**

1. Executes **synchronously** until first `await`
2. Pauses at `await` (async operation)
3. Continues with remaining sync code
4. Resumes async function when operation completes

---

## Async/Await vs .then(): Same Result, Different Syntax

### Example 1: Using .then()

```javascript
console.log("start");
fn()
  .then((res) => res.json())
  .then((data) => console.log(data));
console.log("end");

async function fn() {
  console.log("async function called");
  return fetch("https://api.github.com/users/tarushchandra");
}
```

**Output:**

```
start
async function called
end
(data logs when fetch completes)
```

### Example 2: Using await

```javascript
console.log("start");
fn();
console.log("end");

async function fn() {
  console.log("async function called");
  const res = await fetch("https://api.github.com/users/tarushchandra");
  const data = await res.json();
  console.log(data);
}
```

**Output:**

```
start
async function called
end
(data logs when fetch completes)
```

> [!success] Syntactic Sugar Both examples produce **identical results**. Async/await is just cleaner syntax over promise chains.

---

## How setTimeout and Fetch Work with Async

### setTimeout Execution Flow

```javascript
async function example() {
  setTimeout(() => {
    console.log("Timer expired");
  }, 2000);
  console.log("After setTimeout");
}
```

**Two-Phase Execution:**

**Phase 1 (Synchronous):**

```
1. setTimeout called
2. Callback stored in Web APIs environment
3. Timer attached (2000ms)
4. setTimeout returns immediately
```

**Phase 2 (Asynchronous):**

```
5. Sync code continues executing
6. When timer expires (after 2000ms)
7. Callback exposed to JS runtime
8. Moved to callback queue
9. Event loop transfers to call stack
10. Callback executes
```

### Fetch Execution Flow

```javascript
async function example() {
  const data = await fetch(URL);
  console.log(data);
}
```

**Two-Phase Execution:**

**Phase 1 (Synchronous):**

```
1. fetch(URL) called
2. Browser (runtime) makes HTTP request
3. Returns promise immediately
4. Promise state: pending
```

**Phase 2 (Asynchronous):**

```
5. Sync code continues
6. When response received
7. Promise resolved with data
8. Callback (with data) pushed to microtask queue
9. Event loop transfers to call stack
10. Callback executes with response data
```

> [!tip] Half Sync, Half Async
> 
> - **setTimeout**: Registration is sync, callback execution is async
> - **Fetch**: Request initiation is sync, response handling is async

---

## Async Function Calling Another Async Function

```javascript
console.log("start");
console.log(handlePromise());
console.log("end");

async function handlePromise() {
  const data = await fn();
  console.log("data retrieved from promise -", data);
}

async function fn() {
  console.log("async function called");
  const res = await fetch("https://api.github.com/users/tarushchandra");
  const data = await res.json();
  return data;
}
```

**Output:**

```
start
Promise { <pending> }
end
async function called
(when fetch completes)
data retrieved from promise - {...userData...}
```

**Call Stack Order:**

```mermaid
graph TD
    A[handlePromise called] --> B[fn called]
    B --> C[fetch initiated]
    C --> D[handlePromise paused]
    D --> E[fn paused]
    E --> F[Sync code continues]
    F --> G[Fetch completes]
    G --> H[fn resumes]
    H --> I[fn returns data]
    I --> J[handlePromise resumes]
    J --> K[Data logged]
```

**Key Points:**

1. `handlePromise()` calls `fn()`
2. `fn()` pauses at `await fetch()`
3. Both functions suspended
4. Remaining sync code executes
5. When fetch completes, `fn()` resumes
6. `fn()` returns data
7. `handlePromise()` resumes with data
8. Final log executes

---

## Key Differences Summary

### .then() vs await

|Aspect|.then()|await|
|---|---|---|
|**Syntax**|Callback-based|Synchronous-looking|
|**Flow**|Non-blocking immediately|Pauses function execution|
|**Call Stack**|Callback queued later|Function suspended and restored|
|**Readability**|Chain can get complex|Linear and clean|
|**Error Handling**|.catch() required|try-catch works|
|**Usage**|Anywhere|Only in async functions|

### Execution Behavior

```javascript
// .then() - doesn't pause
promise.then(data => console.log(data));
console.log("This runs immediately");

// await - pauses function
const data = await promise;
console.log(data);
console.log("This waits for promise");
```

---

## Best Practices

### ✅ Do's

```javascript
// 1. Use try-catch for error handling
async function fetchData() {
  try {
    const res = await fetch(URL);
    const data = await res.json();
    return data;
  } catch (err) {
    console.error("Error:", err);
  }
}

// 2. Parallel execution when possible
async function fetchMultiple() {
  const [user, posts] = await Promise.all([
    fetch('/user'),
    fetch('/posts')
  ]);
}

// 3. Always return values for chaining
async function processData() {
  const data = await getData();
  const processed = process(data);
  return processed;  // ✅ Can be chained
}
```

### ❌ Don'ts

```javascript
// 1. Don't use await in loops (sequential)
async function bad() {
  for (let i = 0; i < 10; i++) {
    await fetch(`/api/${i}`);  // ❌ Slow
  }
}

// Better: Use Promise.all()
async function good() {
  const promises = [];
  for (let i = 0; i < 10; i++) {
    promises.push(fetch(`/api/${i}`));
  }
  await Promise.all(promises);  // ✅ Fast
}

// 2. Don't forget error handling
async function bad() {
  const data = await fetch(URL);  // ❌ Unhandled errors
  return data;
}

// Better: Use try-catch
async function good() {
  try {
    const data = await fetch(URL);  // ✅ Errors handled
    return data;
  } catch (err) {
    console.error(err);
  }
}
```

---

## Summary

### Core Concepts

> [!success] Key Takeaways
> 
> 1. **Async functions always return promises**
> 2. **await pauses function execution, not the main thread**
> 3. **GEC is suspended and restored when using await**
> 4. **await only waits if promise is pending**
> 5. **Async/await is syntactic sugar over promises**
> 6. **Function call is sync, execution can be async**

### Execution Rules

|Rule|Description|
|---|---|
|**Promise State Check**|await only pauses if promise is pending|
|**Non-Blocking**|Call stack freed when function paused|
|**GEC Preservation**|Execution context saved and restored|
|**Synchronous Call**|Calling async function is synchronous|
|**Asynchronous Execution**|Inside execution can pause at await|

---

## Next topic: [[Promise APIs]]