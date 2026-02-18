## 📌 Core Concepts

### What is a Closure?

> [!info] Definition: **Functions bundled together with their lexical environment forms a closure.**
> 
> Closures are special types of functions which can return a function from themselves, and the returned function remembers its lexical environment (variables and functions present in its parent scope).

**Key Points:**

- Inner functions first search for variables in their **local scope**
- If not found, they search in their **parent scope** (lexical scope)
- **Lexical Scope = Parent Scope** (use either term, they're the same)

---

## 🔍 Basic Closure Example

```javascript
function x() {
  var a = 7;
  return function y() {
    console.log(a);
  };
}

var z = x();
console.log(z); // [Function: y]
z(); // 7
```

> [!note] Terminology
> 
> - The **inner function** (`y`) is called a **closure**
> - Function `y` **forms a closure** with function `x`

---

## 🧹 Garbage Collection & Closures

```javascript
function x() {
  var a = 7;
  var b = 6; // ✨ Smart garbage collection!
  return function y() {
    console.log(a);
  };
}

var z = x();
z();
```

> [!success] Optimization Function `y` **doesn't form closure** with variable `b`, since it's not used by the closure function. JavaScript engine **smartly garbage collects** unused variables.

---

## 🔗 References vs Values

```javascript
function x() {
  var a = 7;
  a = 100;
  return function y() {
    console.log(a);
  };
}

var z = x();
z(); // 100
```

> [!important] Key Insight
> 
> - The returned function remembers its **lexical environment**
> - It **doesn't remember values**, it remembers the **reference** to that variable
> - Before returning, `a` was `100`, so that value is enclosed within function `y`

---

## ❌ When Closures Don't Form

```javascript
function x() {
  return function y() {
    var a = 7;
    console.log(a);
  };
}

var z = x();
z(); // 7
```

> [!warning] Not a Closure! **Why this is NOT a closure:**
> 
> - When function `z` (function `y`) is invoked, there's nothing bundled with the outer function (`x`)
> - No variables from parent scope to remember
> - Function `y` has its own execution context where `var a` is declared
> - No extra memory usage for enclosing parent scope
> 
> **Rule:** For a closure to form, the outer function must provide something that the inner function uses.

---

## 🔄 Nested Closures (Closure Chain)

```javascript
function z() {
  var a = 10;
  return function x() {
    var b = 7;
    return function y() {
      console.log(a, b);
    };
  };
}

var parent = z(); // parent = function x
var child = parent(); // child = function y
child(); // 10 7
```

### 📊 Execution Context Analysis

|Function Execution|Local Scope|Closure(s)|
|---|---|---|
|**z()**|`a = 10`|None|
|**x()**|`b = 7`|Closure (z): `a = 10`|
|**y()**|None|Closure (x): `b = 7`<br>Closure (z): `a = 10`|

> [!tip] Closure Relationships
> 
> - Function `x` forms a closure with function `z`
> - Function `y` forms a closure with function `x`
> - **Hence**, function `y` forms a closure with function `z`
> 
> **Parent's lexical scope = its own local scope + its parent local scope** (recursive pattern)

### 🔍 Debugging Tip

> [!info] How to Check Closures
> 
> 1. Run the local code execution phase of a function
> 2. Check the **debugger** to see what functions are making closures
> 3. Look for "Closure" scopes in DevTools

---

## ⚠️ Variable Shadowing in Closures

```javascript
function z() {
  var a = 10; // Not accessible in nested functions!
  return function x() {
    console.log(a); // undefined (due to hoisting)
    var a = 7;
    return function y() {
      console.log(a, a); // 7, 7
    };
  };
}

var parent = z();
var child = parent();
child(); // 7, 7
```

> [!warning] Explanation
> 
> - `console.log(a, a)` → `7, 7`
> - `var a = 7` is the most recent variable enclosed within function `y`
> - Function `y` forms a closure with function `x`, **not function `z`**
> - Variable shadowing prevents access to outer `a = 10`

---

## 💾 Practical Example: Memoization

```javascript
const memoizeOne = (fn) => {
  const map = new Map();

  return (...args) => {
    const key = args.reduce((acc, curr, index) => {
      if (index === 0) return (acc = curr);
      return (acc = acc + "+" + curr);
    }, "");

    if (map.has(key)) {
      console.log("cache hit");
      return { result: map.get(key), map };
    }

    console.log("cache miss");
    const result = fn(...args);
    map.set(key, result);

    return { result, map };
  };
};

const add = (...args) => args.reduce((acc, curr) => (acc = acc + curr), 0);
const memoizeAdd = memoizeOne(add);

console.log(memoizeAdd(1, 2, 3)); // cache miss → { result: 6 }
console.log(memoizeAdd(4, 5));    // cache miss → { result: 9 }
console.log(memoizeAdd(1, 2, 3)); // cache hit → { result: 6 }
```

> [!success] How Closures Enable Memoization
> 
> - The returned function "remembers" the `map` variable
> - `map` persists across multiple function calls
> - Enables caching without global variables

---

## 🎯 Common Use Cases of Closures

> [!example] Real-World Applications

### 1️⃣ Module Design Patterns

**Private variables and encapsulation**

```javascript
const CounterModule = () => {
  let count = 0; // Private variable
  return {
    increment: () => ++count,
    decrement: () => --count,
    getCount: () => count
  };
};
```

### 2️⃣ Currying

**Function chaining**

```javascript
const multiply = (a) => (b) => (c) => a * b * c;
multiply(2)(3)(4); // 24
```

### 3️⃣ Once Function

**Preventing re-execution**

```javascript
const once = (fn) => {
  let executed = false;
  return (...args) => {
    if (!executed) {
      executed = true;
      return fn(...args);
    }
  };
};
```

### 4️⃣ Memoization

**Caching results** (see example above)

### 5️⃣ Maintaining State in Async Code

**Preserving values across async operations**

```javascript
const fetchData = (url) => {
  const timestamp = Date.now();
  return fetch(url).then(data => {
    console.log(`Fetched at ${timestamp}`);
    return data;
  });
};
```

### 6️⃣ setTimeout Fixes

**Handling loop variable issues**

```javascript
for (var i = 1; i <= 5; i++) {
  ((index) => {
    setTimeout(() => console.log(index), index * 1000);
  })(i);
}
```

### 7️⃣ Iterators

**Maintaining iteration state**

```javascript
const createIterator = (array) => {
  let index = 0;
  return {
    next: () => ({
      value: array[index++],
      done: index > array.length
    })
  };
};
```

---

## 📚 Summary

> [!abstract] Key Takeaways
> 
> - ✅ Closures = Functions + Lexical Environment
> - ✅ Inner functions remember **references**, not values
> - ✅ Closures enable data privacy and state persistence
> - ✅ JavaScript optimizes memory by garbage collecting unused variables
> - ✅ Closures form chains in nested function structures
> - ✅ Essential for patterns like modules, currying, memoization, and async state management

---

## Next topic: [[Closure Applications]]