# JavaScript Promise Chaining

## Overview

Promise chaining allows you to execute multiple asynchronous operations in sequence, where each operation starts when the previous one succeeds. This solves the callback hell problem by making code grow **vertically** instead of **horizontally**.

---

## API Setup Example

```javascript
let api = {
  createOrder: function (cart) {
    return new Promise((resolve, reject) => {
      if (cart.length > 0) {
        const orderId = Math.random().toString(36).substring(2, 9);
        resolve(orderId);
      } else {
        reject(new Error("cart is not valid"));
      }
    });
  },
  proceedToPayment: function (orderId) {
    return new Promise((resolve, reject) => {
      if (orderId) {
        resolve("Payment Successful");
      } else {
        reject(new Error("Payment failed"));
      }
    });
  },
  showOrderSummary: function () {
    return new Promise((resolve, reject) => {
      resolve("Order Summary shown");
    });
  },
  updateWallet: function () {
    return new Promise((resolve, reject) => {
      resolve("Wallet Updated");
    });
  },
};
```

---

## Basic Promise Chain

### Example: E-commerce Flow

```javascript
const cart = ["shoes"];

api
  .createOrder(cart)
  .then((orderId) => {
    console.log("OrderId -", orderId);
    return orderId;
  })
  .then((orderId) => {
    return api.proceedToPayment(orderId);
  })
  .then((paymentInfo) => {
    console.log(paymentInfo);
    return api.showOrderSummary();
  })
  .then((orderSummary) => {
    console.log(orderSummary);
    return api.updateWallet();
  })
  .then((walletDetails) => {
    console.log(walletDetails);
  })
  .catch((err) => console.log(err.message));
```

**Output:**

```
OrderId - abc1234
Payment Successful
Order Summary shown
Wallet Updated
```

> [!success] Vertical Growth Code now grows **vertically** instead of horizontally (callback pyramid), making it more readable and maintainable.

---

## How Promise Chaining Works

### Execution Flow

```mermaid
graph TD
    A[createOrder] -->|Resolved| B[then 1: Get orderId]
    A -->|Rejected| F[catch: Handle error]
    B --> C[then 2: proceedToPayment]
    C --> D[then 3: showOrderSummary]
    D --> E[then 4: updateWallet]
    E --> G[Chain Complete]
    F --> H[Error Handled]
```

### Core Principles

#### 1. Sequential Execution

> [!info] Chain Sequence When a promise is **resolved**, all `.then()` callbacks in the chain execute **one by one** in sequence.

```javascript
promise
  .then(() => console.log("Step 1"))  // Executes first
  .then(() => console.log("Step 2"))  // Then this
  .then(() => console.log("Step 3")); // Finally this
```

#### 2. Error Handling with Catch

> [!warning] Catch Behavior When a promise is **rejected**, the first `.catch()` encountered will handle the error. After that, subsequent `.then()` callbacks continue executing.

```javascript
promise
  .then(() => { /* Step 1 */ })
  .then(() => { throw new Error("Failed!"); })  // Error here
  .catch((err) => {
    console.log(err.message);  // Catches error
    return "recovered";         // Chain continues
  })
  .then((data) => {
    console.log(data);  // "recovered" - chain continues!
  });
```

**Key Point:** `.catch()` only catches errors from promises **above** it in the chain.

---

## Returning Values in Promise Chains

### Types of Return Values

You can return two types of values from `.then()` or `.catch()`:

1. **Primitive Values** (string, number, boolean, etc.)
2. **Promises**

### Returning Primitive Values

```javascript
api
  .createOrder(cart)
  .then((orderId) => {
    console.log("OrderId -", orderId);
    return orderId;  // ✅ Returning primitive value
  })
  .then((orderId) => {
    // ✅ Receives orderId directly as parameter
    console.log("Received:", orderId);
  });
```

> [!tip] Direct Pass Primitive values are **directly passed** as parameters to the next `.then()` callback.

### Returning Promises

```javascript
api
  .createOrder(cart)
  .then((orderId) => {
    return api.proceedToPayment(orderId);  // ✅ Returning promise
  })
  .then((paymentInfo) => {
    // ✅ Receives RESOLVED VALUE of promise as parameter
    console.log(paymentInfo);  // "Payment Successful"
  });
```

> [!tip] Promise Resolution When returning a promise, the **resolved value** of that promise is passed as parameter to the next `.then()` callback.

### Comparison Table

|Return Type|What Next `.then()` Receives|Example|
|---|---|---|
|**Primitive Value**|The value itself|`return "hello"` → receives `"hello"`|
|**Promise**|Resolved value of promise|`return Promise.resolve("data")` → receives `"data"`|
|**Nothing**|`undefined`|No return statement → receives `undefined`|

---

## Optional Returns

### Chains Without Return Values

> [!info] Return Not Mandatory It's **not mandatory** to return a value to continue the promise chain. Only return when you need that value in the next `.then()`.

```javascript
let cart = ["shoes"];

api
  .createOrder(cart)
  .then((res) => {
    console.log(res);     // Has data: orderId
    console.log("1");
    // ❌ No return statement
  })
  .then((res) => {
    console.log(res);     // undefined
    console.log("2");
    // ❌ No return statement
  })
  .then((res) => {
    console.log(res);     // undefined
    console.log("3");
    // ❌ No return statement
  })
  .then((res) => {
    console.log(res);     // undefined
    console.log("4");
  });
```

**Output:**

```
abc1234
1
undefined
2
undefined
3
undefined
4
```

**Explanation:**

- First `.then()` receives the resolved orderId
- Subsequent `.then()` callbacks still execute
- But they receive `undefined` since nothing was returned
- **All callbacks execute** - they just don't have data

> [!warning] Data Resolution A promise can resolve with data **only once**. That's why only the first `.then()` receives the actual data.

---

## Error Handling Patterns

### Pattern 1: Catch at the End

```javascript
api
  .createOrder(cart)
  .then((orderId) => {
    return api.proceedToPayment(orderId);
  })
  .then((paymentInfo) => {
    return api.showOrderSummary();
  })
  .catch((err) => {
    // Catches any error from the entire chain
    console.log(err.message);
  });
```

> [!tip] Single Catch One `.catch()` at the end handles all errors from the chain above it.

### Pattern 2: Catch in the Middle

```javascript
const cart = ["shoes"];

api
  .createOrder(cart)
  .then((orderId) => {
    console.log("OrderId -", orderId);
    return orderId;
  })
  .catch((err) => {
    // Catches errors from createOrder only
    console.log(err.message);
    return err.message;  // ✅ Chain continues
  })
  .then((orderId) => {
    // Continues even after catch
    console.log("orderId in Payment -", orderId);
    return api.proceedToPayment(orderId);
  })
  .then((paymentInfo) => {
    console.log(paymentInfo);
    return api.showOrderSummary();
  })
  .catch((err) => {
    // Catches errors from payment/summary operations
    console.log(err.message);
  });
```

**Key Behaviors:**

1. `.catch()` handles errors from promises **above** it
2. After `.catch()`, the chain **continues** with subsequent `.then()`
3. You can return values from `.catch()` to pass data forward
4. Multiple `.catch()` blocks can handle different sections

---

## Returning New Promises in Chain

### Restarting Promise Flow

```javascript
api
  .createOrder(cart)
  .then((orderId) => {
    // ✅ Return a new promise
    return new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve(`Processed: ${orderId}`);
      }, 2000);
    });
  })
  .then((processed) => {
    console.log(processed);  // "Processed: abc1234"
    // This new promise can also be resolved or rejected
  })
  .catch((err) => {
    // Will catch if the new promise rejects
    console.log(err);
  });
```

> [!info] Fresh Promise Returning a new promise in `.then()` or `.catch()` works exactly like starting a new promise execution from the initial stage.

---

## Best Practices

### ✅ Do's

```javascript
// 1. Return promises for chaining
api.createOrder(cart)
  .then(orderId => api.proceedToPayment(orderId))
  .then(payment => api.showSummary());

// 2. Return values when needed in next step
.then(orderId => {
  console.log(orderId);
  return orderId;  // Next then needs this
})

// 3. Use catch for error handling
.catch(err => console.log(err.message));

// 4. Keep chains flat (avoid nesting)
.then(data => api.nextOperation(data))
.then(result => api.finalOperation(result));
```

### ❌ Don'ts

```javascript
// 1. Don't nest promises (defeats the purpose)
.then(orderId => {
  api.proceedToPayment(orderId)
    .then(payment => {  // ❌ Nested!
      // ...
    });
});

// 2. Don't forget to return promises
.then(orderId => {
  api.proceedToPayment(orderId);  // ❌ Missing return
})

// 3. Don't ignore error handling
api.createOrder(cart)
  .then(...)
  .then(...);  // ❌ No catch block
```

---

## Summary

### Key Concepts

|Concept|Description|
|---|---|
|**Vertical Growth**|Code flows top-to-bottom, not right-to-left|
|**Sequential Execution**|Each `.then()` waits for previous promise to resolve|
|**Error Propagation**|Errors bubble up to nearest `.catch()`|
|**Return Values**|Primitives passed directly, promises unwrapped|
|**Optional Returns**|Chain continues even without return (receives `undefined`)|
|**Single Resolution**|Promise resolves once, subsequent `.then()` get `undefined` if no return|

### Flow Rules

> [!success] Promise Chain Rules
> 
> 1. **Resolved Promise** → All `.then()` callbacks execute in sequence
> 2. **Rejected Promise** → First `.catch()` executes, then chain continues
> 3. **Return Primitive** → Next `.then()` receives value directly
> 4. **Return Promise** → Next `.then()` receives resolved value
> 5. **No Return** → Next `.then()` receives `undefined`, but still executes
> 6. **New Promise** → Chain behaves like starting fresh from that point

---

## Next topic: [[Implementing Promises]]