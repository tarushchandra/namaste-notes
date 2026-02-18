# JavaScript Promises

## Overview

Promises are objects that represent the eventual completion (or failure) of an asynchronous operation and its resulting value. They were introduced to solve callback hell and inversion of control issues.

---

## Pre-Promise Workflow (Callback Era)

### The Old Way

```javascript
let cart = ["shoes", "phones", "laptops"];

let api = {
  createOrder: function (cart, cb) {
    const orderId = Math.random().toString(36).substring(2, 9);
    console.log("order created");
    cb(orderId);
  },
  proceedToPayment: function (orderId) {
    console.log("order Id -", orderId);
    console.log("payment created");
  },
};

api.createOrder(cart, function (orderId) {
  api.proceedToPayment(orderId);
});
```

### Problems with This Approach

> [!danger] Critical Issues
> 
> - **External Control**: `createOrder` could exist in an external service/server
> - **No Guarantees**: No assurance that callback runs only when orderId is generated
> - **Multiple Executions**: Might call callback more than once
> - **No Execution**: Might never call the callback at all

**The Core Issue:** We're giving control to an external function without any safety guarantees.

---

## Promise-Based Approach

### What is a Promise?

> [!info] Promise Definition A Promise is an object that:
> 
> - Represents the eventual completion of an async operation
> - Contains data and its fulfillment state
> - Has states: **pending**, **fulfilled**, or **rejected**

### Basic Promise Usage

```javascript
const promise = api.createOrder(cart);

promise
  .then(function (res) {
    api.proceedToPayment(res.orderId);
  })
  .catch(function (error) {
    console.log("error happened -", error);
  });
```

---

## JS Engine Execution Flow

### Step-by-Step Breakdown

```javascript
const promise = api.createOrder(cart);  // Line 58

promise
  .then(function (res) {                // Line 60
    api.proceedToPayment(res.orderId);
  })
  .catch(function (error) {
    console.log("error happened -", error);
  });
```

## Execution Timeline

1. **GEC Creation**
    
    - Global Execution Context (GEC) pushed to call stack
2. **Promise Creation** (Line 58)
    
    ```
    Promise {
      state: "pending",
      data: undefined
    }
    ```
    
    - `api.createOrder()` returns a promise object
    - Initial state: `pending`
    - Initial data: `undefined`
3. **Async Operation Starts**
    
    - `createOrder` operation runs in background
    - Browser makes API calls to server
    - JS Engine doesn't wait - moves to next line
4. **Callback Registration** (Line 60)
    
    - JS Engine sees `promise.then()`
    - Callback function registered in Web APIs environment
    - **Important:** Callback forms a **closure** with `promise.result`
5. **GEC Completion**
    
    - All synchronous code executed
    - GEC pops off call stack
    - Now waiting for async operation to complete
6. **Data Received**
    
    ```
    Promise {
      state: "fulfilled",
      data: { orderId: "abc123" }
    }
    ```
    
    - Promise object updated with data
    - State changes to `fulfilled`
7. **Callback Execution**
    
    - Callback pushed to **microtask queue**
    - Event loop checks if call stack is empty
    - Callback moved from microtask queue → call stack
    - Callback executes with promise data

---

## Callbacks vs Promises: Key Differences

### Callback Approach

```javascript
// ❌ Passing callback TO the function
api.createOrder(cart, function (orderId) {
  api.proceedToPayment(orderId);
});
```

- Callback passed as parameter
- Invoker function calls our callback
- We lose control over when/how it's executed

### Promise Approach

```javascript
// ✅ Attaching callback TO the promise
const promise = api.createOrder(cart);

promise.then(function (res) {
  api.proceedToPayment(res.orderId);
});
```

- Promise object returned immediately
- Callback attached to promise object
- Callback forms closure with `promise.result`
- Callback executes only when promise resolves

---

## How Promise Callbacks Work

### The Closure Mechanism

```javascript
// 1. Promise created with undefined data
const promise = fetch(URL);  // { state: "pending", data: undefined }

// 2. Callback attached and forms closure with promise.result
promise.then(function callback(data) {
  console.log(data);  // Has reference to promise.result
});

// 3. GEC pops off - waiting for data

// 4. Data received - promise.result updated
// Promise { state: "fulfilled", data: {...} }

// 5. Callback in Web APIs now has access to updated promise.result
// 6. Callback pushed to microtask queue
// 7. Event loop moves callback to call stack
// 8. Callback executes with actual data
```

### Then and Catch Registration

```javascript
promise
  .then(onSuccess)   // Registered in Web APIs
  .catch(onError);   // Registered in Web APIs

// Only ONE callback forwarded to microtask queue:
// - If promise RESOLVED → then's callback
// - If promise REJECTED → catch's callback
```

---

## Advantages of Promises Over Callbacks

### 1. Guaranteed Execution

> [!success] Certainty Promises guarantee that the callback will be called **only when** the promise is resolved or rejected.

### 2. Single Execution

> [!success] One-Time Execution A promise can be resolved or rejected **only once**. The callback will run exactly once - never more, never less.

### 3. Control Restored (Solving Inversion of Control)

#### Problem with Callbacks

```javascript
// ❌ Callback might execute anywhere
externalAPI.doSomething(function myCallback() {
  // Could run on remote server
  // We can't debug or see execution
  // No control over when/where it runs
});
```

#### Solution with Promises

```javascript
// ✅ Callback executes in OUR context
const promise = externalAPI.doSomething();

promise.then(function myCallback() {
  // Runs in our codebase
  // We control the execution context
  // Easy to debug and maintain
});
```

**Key Point:** Even if the promise comes from an external source, **our callback runs in our context**.

### 4. Immutability

> [!tip] Data Security Promise objects are **immutable** - you cannot modify or delete properties from the resolved data.

```javascript
promise.then((data) => {
  // ✅ Can use the data
  console.log(data);
  
  // ❌ Cannot modify promise.result directly
  // Promise data is read-only
});
```

This makes promises more secure and prevents accidental data corruption.

---

## Real-World Example

```javascript
const URL = "https://api.github.com/users/tarushchandra";

const userPromise = fetch(URL);

console.log(userPromise);
// Output: Promise { <state>: "pending" }

userPromise
  .then((res) => res.json())
  .then((res) => console.log(res));
// Output: User data object
```

### Promise Chain Execution

1. `fetch(URL)` returns a promise immediately
2. First `.then()` waits for response, converts to JSON
3. Second `.then()` receives parsed JSON data
4. Each `.then()` returns a new promise (promise chaining)

---

## Promise Internals

### How Promises Are Created

> [!info] Promise Architecture
> 
> - **Promise Constructor**: Part of the JavaScript Engine
> - **JS Engine**: Defines promise behavior and methods
> - **Runtime Environment**: Facilitates execution and management
>     - Manages microtask queue
>     - Handles async operations
>     - Coordinates with event loop

```javascript
// Promise constructor (built into JS Engine)
const myPromise = new Promise((resolve, reject) => {
  // Async operation
  if (success) {
    resolve(data);
  } else {
    reject(error);
  }
});
```

### Promise States

```mermaid
graph LR
    A[Pending] -->|Success| B[Fulfilled]
    A -->|Failure| C[Rejected]
    B -->|Immutable| B
    C -->|Immutable| C
```

|State|Description|Data|Can Change?|
|---|---|---|---|
|**Pending**|Initial state|`undefined`|Yes|
|**Fulfilled**|Success|Resolved value|No|
|**Rejected**|Failure|Error reason|No|

---

## Comparison Summary

|Aspect|Callbacks|Promises|
|---|---|---|
|**Control**|Given to external function|Retained in our code|
|**Execution Guarantee**|No guarantee|Guaranteed when resolved/rejected|
|**Multiple Execution**|Possible|Impossible (runs once)|
|**Data Security**|Mutable|Immutable|
|**Error Handling**|Manual|Built-in (.catch)|
|**Debugging**|Difficult|Easier|
|**Code Location**|May run externally|Always runs in our context|

---

## Key Takeaways

> [!success] Why Promises Are Better
> 
> 1. **Predictable**: Callbacks execute exactly once when promise settles
> 2. **Controllable**: We control when and how callbacks run
> 3. **Secure**: Promise data is immutable
> 4. **Debuggable**: Callbacks always run in our context
> 5. **Chainable**: Can create promise chains for sequential operations

> [!warning] Remember The callback function attached to a promise forms a **closure** with `promise.result`, giving it access to the resolved data when available.

---

## Next topic: [[Custom Promises]]