# JavaScript Promise Implementation (Polyfill)

## Overview

A complete implementation of JavaScript Promises from scratch, including all core methods and static utilities. This polyfill demonstrates how promises work internally.

---

## Complete Promise Implementation

### Promise States

```javascript
const STATE = {
  PENDING: "pending",
  FULFILLED: "fulfilled",
  REJECTED: "rejected",
};
```

### MyPromise Class

```javascript
class MyPromise {
  #state = STATE.PENDING;
  #result = undefined;
  #thenCallbacks = [];
  #catchCallbacks = [];

  constructor(cb) {
    try {
      cb(this.#resolve.bind(this), this.#reject.bind(this));
    } catch (err) {
      this.#reject(err);
    }
  }

  then(onFulfilled, onRejected) {
    return new MyPromise((resolve, reject) => {
      const thenCallback = (result) => {
        if (onFulfilled === undefined) {
          resolve(result);
          return;
        }

        try {
          resolve(onFulfilled(result));
        } catch (err) {
          reject(err);
        }
      };

      const catchCallback = (reason) => {
        if (onRejected === undefined) {
          reject(reason);
          return;
        }

        try {
          resolve(onRejected(reason));
        } catch (err) {
          reject(err);
        }
      };

      if (this.#state === STATE.FULFILLED)
        queueMicrotask(() => thenCallback(this.#result));
      else if (this.#state === STATE.REJECTED)
        queueMicrotask(() => catchCallback(this.#result));
      else {
        this.#thenCallbacks.push(() => {
          queueMicrotask(() => thenCallback(this.#result));
        });
        this.#catchCallbacks.push(() => {
          queueMicrotask(() => catchCallback(this.#result));
        });
      }
    });
  }

  catch(onRejected) {
    return this.then(undefined, onRejected);
  }

  finally(callback) {
    return this.then(
      (result) => {
        callback();
        return result;
      },
      (reason) => {
        callback();
        return reason;
      }
    );
  }

  #resolve(value) {
    if (this.#state !== STATE.PENDING) return;

    if (value instanceof MyPromise) {
      value.then(this.#resolve.bind(this), this.#reject.bind(this));
      return;
    }

    this.#state = STATE.FULFILLED;
    this.#result = value;
    this.#executeCallbacks();
  }

  #reject(reason) {
    if (this.#state !== STATE.PENDING) return;

    if (reason instanceof MyPromise) {
      reason.then(this.#resolve.bind(this), this.#reject.bind(this));
      return;
    }

    if (this.#catchCallbacks.length === 0) throw new Error(reason);

    this.#state = STATE.REJECTED;
    this.#result = reason;
    this.#executeCallbacks();
  }

  #executeCallbacks() {
    if (this.#state === STATE.FULFILLED)
      this.#thenCallbacks.forEach((callback) => callback());
    if (this.#state === STATE.REJECTED)
      this.#catchCallbacks.forEach((callback) => callback());
    this.#thenCallbacks = [];
    this.#catchCallbacks = [];
  }

  // Static Methods
  static resolve(value) {
    return new MyPromise((resolve, reject) => {
      resolve(value);
    });
  }

  static reject(value) {
    return new MyPromise((resolve, reject) => {
      reject(value);
    });
  }

  static all(promises) {
    const results = [];
    let resolvedPromises = 0;

    return new MyPromise((resolve, reject) => {
      promises.forEach((promise, index) => {
        promise
          .then((res) => {
            resolvedPromises++;
            results[index] = res;
            if (resolvedPromises === promises.length) resolve(results);
          })
          .catch((err) => {
            reject(err);
          });
      });
    });
  }

  static allSettled(promises) {
    const results = [];
    let settledPromises = 0;

    return new MyPromise((resolve, reject) => {
      promises.forEach((promise, index) => {
        promise
          .then((res) => {
            results[index] = { status: STATE.FULFILLED, value: res };
          })
          .catch((err) => {
            results[index] = { status: STATE.REJECTED, reason: err };
          })
          .finally(() => {
            settledPromises++;
            if (settledPromises === promises.length) resolve(results);
          });
      });
    });
  }

  static race(promises) {
    return new MyPromise((resolve, reject) => {
      promises.forEach((promise) => {
        promise
          .then((res) => {
            resolve(res);
          })
          .catch((err) => {
            reject(err);
          });
      });
    });
  }

  static any(promises) {
    const reasons = [];
    let rejectedPromises = 0;

    return new MyPromise((resolve, reject) => {
      promises.forEach((promise, index) => {
        promise
          .then((res) => {
            resolve(res);
          })
          .catch((err) => {
            rejectedPromises++;
            reasons[index] = err;
            if (rejectedPromises === promises.length)
              reject(new AggregateError(reasons, "All promises were rejected"));
          });
      });
    });
  }
}
```

---

## Core Concepts Explained

### 1. Constructor

```javascript
constructor(cb) {
  try {
    cb(this.#resolve.bind(this), this.#reject.bind(this));
  } catch (err) {
    this.#reject(err);
  }
}
```

> [!info] Constructor Behavior
> 
> - Accepts executor function `cb` with `resolve` and `reject` parameters
> - Immediately executes the callback
> - Wraps in try-catch to handle synchronous errors
> - Binds `this` context to resolve/reject methods

### 2. Then Method

The `then()` method is the heart of promise chaining:

```javascript
then(onFulfilled, onRejected) {
  return new MyPromise((resolve, reject) => {
    // Creates callbacks that handle both fulfilled and rejected states
    // Returns a NEW promise for chaining
  });
}
```

**Key Features:**

- Always returns a **new promise** for chaining
- Handles both `onFulfilled` and `onRejected` callbacks
- Uses `queueMicrotask()` for async execution
- Propagates values/errors to next promise in chain

### 3. Resolve Method

```javascript
#resolve(value) {
  if (this.#state !== STATE.PENDING) return;

  if (value instanceof MyPromise) {
    value.then(this.#resolve.bind(this), this.#reject.bind(this));
    return;
  }

  this.#state = STATE.FULFILLED;
  this.#result = value;
  this.#executeCallbacks();
}
```

> [!warning] Important Checks
> 
> 1. **State Guard**: Only resolves if still pending (prevents multiple resolutions)
> 2. **Promise Unwrapping**: If value is a promise, wait for it to settle
> 3. **State Update**: Changes state to fulfilled and stores result
> 4. **Callback Execution**: Runs all registered then callbacks

### 4. Reject Method

```javascript
#reject(reason) {
  if (this.#state !== STATE.PENDING) return;

  if (reason instanceof MyPromise) {
    reason.then(this.#resolve.bind(this), this.#reject.bind(this));
    return;
  }

  if (this.#catchCallbacks.length === 0) throw new Error(reason);

  this.#state = STATE.REJECTED;
  this.#result = reason;
  this.#executeCallbacks();
}
```

> [!danger] Unhandled Rejections If no catch callbacks are registered, throws an error immediately to prevent silent failures.

### 5. Catch Method

```javascript
catch(onRejected) {
  return this.then(undefined, onRejected);
}
```

> [!tip] Syntactic Sugar `catch()` is just syntactic sugar for `then(undefined, onRejected)`. It delegates to the `then()` method.

### 6. Finally Method

```javascript
finally(callback) {
  return this.then(
    (result) => {
      callback();
      return result;
    },
    (reason) => {
      callback();
      return reason;
    }
  );
}
```

> [!info] Finally Behavior
> 
> - Executes callback regardless of promise state
> - Passes through the original result/reason
> - Doesn't receive any arguments
> - Used for cleanup operations

---

## Static Methods

### Promise.resolve()

```javascript
static resolve(value) {
  return new MyPromise((resolve, reject) => {
    resolve(value);
  });
}
```

**Usage:**

```javascript
MyPromise.resolve(42)
  .then(value => console.log(value)); // 42
```

### Promise.reject()

```javascript
static reject(value) {
  return new MyPromise((resolve, reject) => {
    reject(value);
  });
}
```

**Usage:**

```javascript
MyPromise.reject("Error!")
  .catch(err => console.log(err)); // "Error!"
```

### Promise.all()

> [!info] All Promises Must Resolve Waits for **all** promises to resolve. If **any** promise rejects, the entire operation rejects immediately.

```javascript
static all(promises) {
  const results = [];
  let resolvedPromises = 0;

  return new MyPromise((resolve, reject) => {
    promises.forEach((promise, index) => {
      promise
        .then((res) => {
          resolvedPromises++;
          results[index] = res;
          if (resolvedPromises === promises.length) resolve(results);
        })
        .catch((err) => {
          reject(err); // Reject immediately on first error
        });
    });
  });
}
```

**Usage:**

```javascript
const p1 = new MyPromise((resolve) => setTimeout(() => resolve("p1"), 1000));
const p2 = new MyPromise((resolve) => setTimeout(() => resolve("p2"), 2000));
const p3 = new MyPromise((resolve) => setTimeout(() => resolve("p3"), 3000));

MyPromise.all([p1, p2, p3])
  .then(results => console.log(results)); 
// After 3s: ["p1", "p2", "p3"]
```

### Promise.allSettled()

> [!success] Always Resolves Waits for **all** promises to settle (either fulfilled or rejected). Never rejects - returns status of each promise.

```javascript
static allSettled(promises) {
  const results = [];
  let settledPromises = 0;

  return new MyPromise((resolve, reject) => {
    promises.forEach((promise, index) => {
      promise
        .then((res) => {
          results[index] = { status: STATE.FULFILLED, value: res };
        })
        .catch((err) => {
          results[index] = { status: STATE.REJECTED, reason: err };
        })
        .finally(() => {
          settledPromises++;
          if (settledPromises === promises.length) resolve(results);
        });
    });
  });
}
```

**Usage:**

```javascript
const p1 = MyPromise.resolve("Success");
const p2 = MyPromise.reject("Failed");

MyPromise.allSettled([p1, p2])
  .then(results => console.log(results));
// [
//   { status: "fulfilled", value: "Success" },
//   { status: "rejected", reason: "Failed" }
// ]
```

### Promise.race()

> [!warning] First to Settle Wins Returns the result of the **first** promise to settle (either resolve or reject).

```javascript
static race(promises) {
  return new MyPromise((resolve, reject) => {
    promises.forEach((promise) => {
      promise
        .then((res) => resolve(res))
        .catch((err) => reject(err));
    });
  });
}
```

**Usage:**

```javascript
const slow = new MyPromise((resolve) => setTimeout(() => resolve("slow"), 3000));
const fast = new MyPromise((resolve) => setTimeout(() => resolve("fast"), 1000));

MyPromise.race([slow, fast])
  .then(result => console.log(result)); 
// After 1s: "fast"
```

### Promise.any()

> [!success] First Fulfillment Wins Returns the **first fulfilled** promise. Only rejects if **all** promises reject.

```javascript
static any(promises) {
  const reasons = [];
  let rejectedPromises = 0;

  return new MyPromise((resolve, reject) => {
    promises.forEach((promise, index) => {
      promise
        .then((res) => {
          resolve(res); // Resolve on first success
        })
        .catch((err) => {
          rejectedPromises++;
          reasons[index] = err;
          if (rejectedPromises === promises.length)
            reject(new AggregateError(reasons, "All promises were rejected"));
        });
    });
  });
}
```

**Usage:**

```javascript
const p1 = MyPromise.reject("Error 1");
const p2 = MyPromise.resolve("Success!");
const p3 = MyPromise.reject("Error 2");

MyPromise.any([p1, p2, p3])
  .then(result => console.log(result)); 
// "Success!"
```

---

## Static Methods Comparison

|Method|Resolves When|Rejects When|Return Type|
|---|---|---|---|
|**all()**|All resolve|Any rejects|Array of values|
|**allSettled()**|All settle|Never|Array of status objects|
|**race()**|First settles|First settles (if reject)|Single value|
|**any()**|First resolves|All reject|Single value|

---

## Usage Examples

### Basic Promise Chain

```javascript
const promise = new MyPromise((resolve, reject) => {
  resolve(10);
});

console.log(promise);
// MyPromise { #state: "fulfilled", #result: 10 }

promise
  .then((res1) => {
    console.log("res1 -", res1);  // 10
    return res1 * 2;
  })
  .then((res2) => {
    console.log("res2 -", res2);  // 20
    return res2 + 100;
  })
  .then((res3) => {
    console.log("res3 -", res3);  // 120
  });
```

### Returning Promises from Then

```javascript
promise
  .then((res1) => {
    console.log("res1 -", res1);  // 10
    return res1 * 2;
  })
  .then((res2) => {
    console.log("res2 -", res2);  // 20
    // Return a new promise
    return new MyPromise((resolve) => resolve(res2 + 100));
  })
  .then((res3) => {
    console.log("res3 -", res3);  // 120
  });
```

### Error Handling in Chains

```javascript
promise
  .then((res1) => {
    console.log("res1 -", res1);  // 10
    return res1 * 2;
  })
  .then((res2) => {
    console.log("res2 -", res2);  // 20
    return new MyPromise((resolve) => resolve(res2 + 100));
  })
  .then((res3) => {
    console.log("res3 -", res3);  // 120
    throw "error comes here!";
  })
  .catch((err1) => {
    console.log("err1 -", err1);  // "error comes here!"
    return new MyPromise((resolve) => resolve("new promise resolved"));
  })
  .then((res4) => {
    console.log("res4 -", res4);  // "new promise resolved"
  });
```

### E-commerce API Example

```javascript
let api = {
  createOrder: function (cart) {
    return new MyPromise((resolve, reject) => {
      if (cart.length > 0) {
        const orderId = Math.random().toString(36).substring(2, 9);
        resolve(orderId);
      } else {
        reject(new Error("cart is not valid"));
      }
    });
  },
  proceedToPayment: function (orderId) {
    return new MyPromise((resolve, reject) => {
      if (orderId) {
        resolve("Payment Successful");
      } else {
        reject(new Error("Payment failed"));
      }
    });
  },
};

const cart = ["shoes", "laptops"];

api
  .createOrder(cart)
  .then((orderId) => {
    console.log("OrderId -", orderId);
    return api.proceedToPayment(orderId);
  })
  .then((paymentInfo) => {
    console.log("Payment Info -", paymentInfo);
  })
  .catch((err) => {
    console.log("Error -", err.message);
  });
```

---

## Key Implementation Details

### Private Fields

```javascript
#state = STATE.PENDING;
#result = undefined;
#thenCallbacks = [];
#catchCallbacks = [];
```

> [!info] Encapsulation Uses JavaScript private fields (#) to prevent external access and modification.

### Microtask Queue

```javascript
queueMicrotask(() => thenCallback(this.#result));
```

> [!tip] Async Execution Uses `queueMicrotask()` to ensure callbacks execute asynchronously, matching native Promise behavior.

### Callback Storage

```javascript
this.#thenCallbacks.push(() => {
  queueMicrotask(() => thenCallback(this.#result));
});
```

> [!info] Deferred Execution Callbacks are stored when promise is still pending and executed when promise settles.

### State Immutability

```javascript
if (this.#state !== STATE.PENDING) return;
```

> [!warning] Single Settlement Promises can only transition from pending to fulfilled/rejected **once**. Subsequent calls are ignored.

---

## How It Works: Step-by-Step

### Example Execution Flow

```javascript
const promise = new MyPromise((resolve, reject) => {
  setTimeout(() => resolve(100), 1000);
});

promise
  .then(value => value * 2)
  .then(value => console.log(value));
```

**Timeline:**

1. **T=0ms**: Promise created, state = `PENDING`
2. **T=0ms**: First `.then()` called, callback stored in `#thenCallbacks`
3. **T=0ms**: Second `.then()` called, callback stored in next promise's callbacks
4. **T=1000ms**: `setTimeout` fires, calls `resolve(100)`
5. **T=1000ms**: State changes to `FULFILLED`, result = 100
6. **T=1000ms**: `#executeCallbacks()` runs all stored callbacks
7. **T=1000ms+**: First callback executes in microtask queue (returns 200)
8. **T=1000ms+**: Second callback executes in microtask queue (logs 200)

---

## Summary

### Core Features Implemented

✅ **Constructor** with executor function ✅ **then()** method with chaining ✅ **catch()** method for error handling ✅ **finally()** method for cleanup ✅ **resolve()** and **reject()** private methods ✅ **Promise.resolve()** static method ✅ **Promise.reject()** static method ✅ **Promise.all()** - wait for all ✅ **Promise.allSettled()** - wait for all to settle ✅ **Promise.race()** - first to settle ✅ **Promise.any()** - first to fulfill

### Key Principles

|Principle|Implementation|
|---|---|
|**Immutable State**|Can only settle once|
|**Async Execution**|Uses microtask queue|
|**Chaining**|Each `then()` returns new promise|
|**Error Propagation**|Errors bubble to nearest catch|
|**Value Unwrapping**|Promises returned from `then()` are unwrapped|

---

## Next topic: [[Async Await]]