## ⏱️ Closures and setTimeout

### 🔹 Basic setTimeout with Closure

```javascript
function x() {
  var i = 1;
  setTimeout(function () {
    console.log(i);
  }, 3000);
}
x(); // Logs: 1 (after 3 seconds)
```

> [!info] How It Works
> 
> - The callback function forms a closure with variable `i`
> - After 3 seconds, the callback "remembers" the value of `i`
> - Closure maintains the reference to `i` even after `x()` completes

---

## ⚠️ The Classic setTimeout Loop Problem

### ❌ Problem: Using `var` in Loop

```javascript
function x() {
  for (var i = 1; i <= 5; i++) {
    setTimeout(function () {
      console.log(i);
    }, i * 1000);
  }
}
x();

// Output: 6, 6, 6, 6, 6 (at 1s, 2s, 3s, 4s, 5s intervals)
```

> [!warning] Why This Happens **Problem:** All callbacks reference the **same** `i` variable!
> 
> **Execution Flow:**
> 
> 1. Loop runs immediately, scheduling 5 setTimeout calls
> 2. `var i` is **function-scoped** (shared across all iterations)
> 3. Loop completes, `i` becomes `6`
> 4. When callbacks execute, they all access the final value: `6`
> 
> **Key Issue:** `var` has **function scope**, not block scope

---

## ✅ Solution 1: Using `let` (Block Scope)

```javascript
function y() {
  for (let i = 1; i <= 5; i++) {
    setTimeout(function () {
      console.log(i);
    }, i * 1000);
  }
}
y();

// Output: 1, 2, 3, 4, 5 (at 1s, 2s, 3s, 4s, 5s intervals)
```

> [!success] Why This Works **Solution:** `let` creates a **new binding** for each loop iteration!
> 
> **How `let` Fixes It:**
> 
> - `let` is **block-scoped** (each iteration gets its own `i`)
> - Each setTimeout callback forms a closure with its own unique `i`
> - 5 different `i` variables exist (1, 2, 3, 4, 5)
> 
> |Iteration|Variable Created|Callback References|
> |---|---|---|
> |1|`let i = 1`|First callback → `i = 1`|
> |2|`let i = 2`|Second callback → `i = 2`|
> |3|`let i = 3`|Third callback → `i = 3`|
> |4|`let i = 4`|Fourth callback → `i = 4`|
> |5|`let i = 5`|Fifth callback → `i = 5`|

---

## ✅ Solution 2: Using IIFE (Closure Pattern)

```javascript
function z() {
  for (var i = 1; i <= 5; i++) {
    close(i);
    function close(i) {
      setTimeout(function () {
        console.log(i);
      }, i * 1000);
    }
  }
}
z();

// Output: 1, 2, 3, 4, 5 (at 1s, 2s, 3s, 4s, 5s intervals)
```

> [!tip] Closure Chain Explanation **The callback function forms a closure with:**
> 
> 1. **`setTimeout`** - Remembers the delay time
> 2. **`close(i)`** - Remembers the **parameter** `i` (not the loop variable!)
> 
> **How It Works:**
> 
> - Each call to `close(i)` creates a **new execution context**
> - The parameter `i` in `close(i)` is a **different variable** than loop's `i`
> - This creates 5 separate closures, each capturing a unique value
> 
> **Alternative IIFE Syntax:**
> 
> ```javascript
> for (var i = 1; i <= 5; i++) {
>   (function(x) {
>     setTimeout(function () {
>       console.log(x);
>     }, x * 1000);
>   })(i);
> }
> ```

---

## ✅ Solution 3: Passing Arguments to setTimeout

```javascript
function printI(i) {
  console.log(i);
}

function x() {
  for (var i = 1; i <= 5; i++) {
    setTimeout(printI, i * 1000, i);
  }
}
x();

// Output: 1, 2, 3, 4, 5 (at 1s, 2s, 3s, 4s, 5s intervals)
```

> [!success] setTimeout Parameter Passing **Syntax:** `setTimeout(callback, delay, arg1, arg2, ...)`
> 
> **How This Works:**
> 
> - `setTimeout` accepts **additional arguments** after the delay
> - These arguments are passed to the callback when it executes
> - Each `setTimeout` call "remembers" its own `i` value
> 
> **Closure Relationships:** `printI` forms a closure with `setTimeout`, which remembers:
> 
> 1. ⏱️ Time after which callback needs to be executed
> 2. 📦 Value of `i` passed on every `setTimeout` call (used by `printI`)

---

## 🔒 Data Hiding & Encapsulation Patterns

> [!abstract] Three Methods of Encapsulation Encapsulation = **Data Hiding** - Protecting internal state from external access
> 
> We'll explore 3 approaches:
> 
> - Method 1: Traditional (Constructor Functions)
> - Method 2: Modern (ES6 Classes with Closures)
> - Method 3: Best Practice (Private Fields)

---

### Method 1️⃣: Traditional Constructor Function

```javascript
function Counter() {
  var count = 0; // Private variable via closure
  
  this.incrementCounter = function () {
    count++;
    console.log(count);
  };
  
  this.decrementCounter = function () {
    count--;
    console.log(count);
  };
}

var counter1 = new Counter();
counter1.incrementCounter(); // 1
counter1.incrementCounter(); // 2
counter1.decrementCounter(); // 1
```

> [!note] How It Works **Encapsulation via Closures:**
> 
> - `count` is declared with `var` inside the constructor
> - `count` is **not** attached to `this`, so it's inaccessible from outside
> - Methods attached to `this` form closures with `count`
> - Each instance gets its own `count` variable
> 
> **Pros:**
> 
> - ✅ True data privacy
> - ✅ Works in all JavaScript environments
> 
> **Cons:**
> 
> - ❌ Methods are recreated for each instance (memory overhead)
> - ❌ Cannot use prototype methods

---

### Method 2️⃣: ES6 Class with Closures

```javascript
class Counter {
  constructor() {
    var count = 0; // Private via closure
    
    this.incrementCounter = function () {
      count++;
      console.log(count);
    };
    
    this.decrementCounter = function () {
      count--;
      console.log(count);
    };
  }
}

var counter1 = new Counter();
counter1.incrementCounter(); // 1
counter1.incrementCounter(); // 2
counter1.incrementCounter(); // 3
```

> [!info] Modern Syntax, Same Pattern **Characteristics:**
> 
> - ES6 `class` syntax (more familiar to OOP developers)
> - Still uses closures for privacy
> - Same pros and cons as Method 1
> 
> **Key Point:** This is syntactic sugar over the constructor function pattern

---

### Method 3️⃣: ES2022 Private Fields (Best Practice) ⭐

```javascript
class Counter {
  #count; // Private field declaration
  
  constructor() {
    this.#count = 0;
  }
  
  incrementCounter() {
    this.#count++;
    console.log(this.#count);
  }
  
  decrementCounter() {
    this.#count--;
    console.log(this.#count);
  }
}

var counter1 = new Counter();
counter1.incrementCounter(); // 1
counter1.incrementCounter(); // 2
counter1.incrementCounter(); // 3
// counter1.#count; // SyntaxError: Private field '#count' must be declared
```

> [!success] Best Practice - Private Fields **Why This is Best:**
> 
> |Feature|Private Fields|Closure Pattern|
> |---|---|---|
> |**Syntax**|Clean, declarative|Verbose|
> |**Performance**|Methods on prototype|Methods per instance|
> |**Memory**|Efficient|Higher overhead|
> |**Clarity**|`#` prefix = obviously private|Requires understanding closures|
> |**Standards**|ES2022 standard|Traditional pattern|
> |**Type Safety**|Better IDE support|Limited support|
> 
> **Key Features:**
> 
> - 🔐 `#` prefix denotes private fields
> - 🚫 **Cannot** be accessed outside the class (enforced by syntax)
> - ✅ Methods on the prototype (shared across instances)
> - 💪 Native language support (not a workaround)
> - 🎯 Clear intent and better developer experience

---

## 🎯 Advanced Pattern: Argument History Tracker

```javascript
function fn() {
  let prevArgs = [];
  let count = 0;
  
  return function (...args) {
    console.log(`Invocation - ${++count}`);
    console.log(prevArgs);
    prevArgs = args;
    console.log(prevArgs);
  };
}

let printArguments = fn();
printArguments(1, 2, 3);
printArguments(4, 7);
printArguments(8, 3, 11, 34);
```

**Output:**

```
Invocation - 1
[]
[1, 2, 3]

Invocation - 2
[1, 2, 3]
[4, 7]

Invocation - 3
[4, 7]
[8, 3, 11, 34]
```

> [!example] Closure State Management **What's Happening:**
> 
> - `prevArgs` and `count` persist across invocations (closure)
> - Each call "remembers" previous arguments
> - State is completely private and encapsulated
> 
> **Use Cases:**
> 
> - 📊 Function call tracking and analytics
> - 🔄 Comparing current vs previous inputs
> - 📝 Building undo/redo functionality
> - 🎯 Detecting parameter changes over time
> 
> **Key Closure Features Demonstrated:**
> 
> 1. ✅ State persistence (`prevArgs`, `count`)
> 2. ✅ Data privacy (no external access)
> 3. ✅ Multiple pieces of state in one closure
> 4. ✅ Spread operator (`...args`) works seamlessly with closures

---

## 📊 setTimeout Solutions Comparison

|Solution|Approach|Browser Support|Readability|Best For|
|---|---|---|---|---|
|**`let` in loop**|Block scoping|Modern browsers|⭐⭐⭐⭐⭐|New code|
|**IIFE/Named Function**|Function scope|All browsers|⭐⭐⭐|Legacy support|
|**setTimeout args**|Parameter passing|All browsers|⭐⭐⭐⭐|Simple cases|

---

## 🎓 Key Takeaways

> [!abstract] Summary
> 
> ### setTimeout & Closures:
> 
> - ⚠️ `var` in loops creates a shared reference problem
> - ✅ `let` creates block-scoped variables (easiest fix)
> - ✅ IIFE/functions create new scopes (closure pattern)
> - ✅ setTimeout arguments bypass the closure issue
> 
> ### Encapsulation:
> 
> - 🔒 **Constructor functions** - Traditional closure-based privacy
> - 🆕 **ES6 Classes** - Modern syntax, same closure pattern
> - ⭐ **Private fields (`#`)** - Best practice, native privacy
> 
> ### When to Use What:
> 
> - **setTimeout loops** → Always use `let` (simplest)
> - **Data hiding** → Use private fields `#` in modern code
> - **Legacy support** → Use closure patterns with constructor functions

---

## Next topic: [[Different Function Namings]]