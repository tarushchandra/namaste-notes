# JavaScript Callbacks

## Overview

Callbacks are functions passed as arguments to other functions, which are then invoked to complete some kind of action. They enable asynchronous programming in JavaScript.

---

## Basic Callback Example

### API Chain with Callbacks

```javascript
let api = {
  createOrder: function (cb) {
    console.log("order created");
    cb();
  },
  proceedToPayment: function (cb) {
    console.log("payment created");
    cb();
  },
  showOrderSummary: function (cb) {
    console.log("order summary shown");
    cb();
  },
  updateWallet: function () {
    console.log("wallet updated");
  },
};

api.createOrder(function () {
  api.proceedToPayment(function () {
    api.showOrderSummary(function () {
      api.updateWallet();
    });
  });
});
```

This demonstrates **callback chaining** for sequential operations.

---

## Asynchronous Callbacks Example

### Pizza Making Flow 🍕

```javascript
function getCheese(cb) {
  const cheese = "🧀";
  console.log("got the cheese -", cheese);
  cb(cheese);
}

function makeDough(cheese, cb) {
  setTimeout(() => {
    const dough = `${cheese} -> 🥟`;
    console.log("dough prepared -", dough);
    cb(dough);
  }, 2000);
}

function bakePizza(dough, cb) {
  setTimeout(() => {
    const pizza = `${dough} -> 🍕`;
    console.log("pizza baked :) -", pizza);
    cb(pizza);
  }, 2000);
}

function deliverToCustomer(pizza) {
  setTimeout(() => {
    const delivery = `${pizza} -> 🧒`;
    console.log("pizza delivered -", delivery);
  }, 2000);
}

// Execution with nested callbacks
getCheese((cheese) => {
  makeDough(cheese, (dough) => {
    bakePizza(dough, (pizza) => {
      deliverToCustomer(pizza);
    });
  });
});
```

**Output Timeline:**

- 0s: `got the cheese - 🧀`
- 2s: `dough prepared - 🧀 -> 🥟`
- 4s: `pizza baked :) - 🧀 -> 🥟 -> 🍕`
- 6s: `pizza delivered - 🧀 -> 🥟 -> 🍕 -> 🧒`

---

## Advantages of Callbacks

✅ **Enables Asynchronous Programming**

- Callbacks are the foundation of async operations in JavaScript
- Allow non-blocking code execution
- Essential for handling I/O operations, timers, events, etc.

---

## Disadvantages of Callbacks

### 1. Callback Hell (Pyramid of Doom)

> [!danger] Callback Hell Code grows **horizontally** instead of **vertically**, creating a pyramid structure that's hard to read and maintain.

```javascript
// Callback Hell Example
doSomething((result1) => {
  doSomethingElse(result1, (result2) => {
    doAnotherThing(result2, (result3) => {
      doFinalThing(result3, (result4) => {
        // ... keeps nesting deeper
      });
    });
  });
});
```

**Problems:**

- Poor readability
- Difficult to maintain
- Hard to debug
- Difficult to handle errors

### 2. Inversion of Control

> [!warning] Loss of Control You lose control over your own callback function by trusting it to an external invoker function.

**Key Issues:**

#### Trust Problems

```javascript
// We blindly trust the invoker function
api.createOrder(function myCallback() {
  // Critical payment logic
  processPayment();
});

// But we don't know:
// - Will it call myCallback at all?
// - Will it call myCallback multiple times?
// - When will it call myCallback?
// - Where will it call myCallback from?
```

#### Reliability Concerns

|Risk|Description|Impact|
|---|---|---|
|**No execution**|Callback might never be called|Feature doesn't work|
|**Multiple execution**|Callback called more than once|Duplicate charges, data corruption|
|**External execution**|Callback invoked outside codebase|Security risks, maintainability issues|
|**No confirmation**|No guarantee of proper execution|Unpredictable behavior|

#### Critical Use Cases

> [!danger] Not Suitable for Critical Operations Callbacks are **not feasible** for important operations like:
> 
> - Payment processing
> - Financial transactions
> - Security-sensitive operations
> - Database modifications

**Why?** Because you're giving control of critical code execution to a third-party function without any guarantees.

---

## Real-World Problems

### Example: Payment System Issue

```javascript
// RISKY: Payment callback
paymentAPI.processPayment(function onPaymentSuccess() {
  deductFromWallet();
  sendConfirmation();
  updateInventory();
});

// What if processPayment calls onPaymentSuccess:
// ❌ Never (customer charged but no order)
// ❌ Twice (customer charged double)
// ❌ On a server somewhere (security risk)
```

### Maintainability Concerns

```javascript
// Callback could be invoked anywhere
someLibrary.doSomething(myCallback);

// Questions that can't be answered:
// - Where is myCallback being called from?
// - Can we track its execution?
// - Can we modify its behavior?
// - Is it being called in our codebase or externally?
```

---

## Solution: Promises & Async/Await

To overcome callback limitations, modern JavaScript uses:

- **[[Promises]]** - Better control and error handling
- **[[Async Await]]** - Cleaner syntax for async operations
- **Error Handling in Async Code** - Proper try-catch mechanisms

---

## Summary

|Aspect|Callbacks|Modern Alternative|
|---|---|---|
|**Syntax**|Nested functions|Promise chains / async-await|
|**Readability**|Poor (pyramid)|Good (linear)|
|**Error Handling**|Difficult|Built-in (.catch, try-catch)|
|**Control**|Inverted|Retained|
|**Maintainability**|Low|High|

> [!tip] Key Takeaway While callbacks enable async programming, they suffer from callback hell and inversion of control. For production code, especially critical operations, prefer Promises or async/await.

---

## Next topic: [[Promises]]