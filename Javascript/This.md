# The 'this' Keyword in JavaScript

## 📚 What is `this`?

> [!abstract] Definition The `this` keyword in JavaScript refers to the **context** in which a function is executed. Its value depends on **how** and **where** a function is called.

### Context Types

> [!info] Three Main Contexts The value of `this` depends on the context in which it appears:
> 
> 1. **Function Context** - Inside functions
> 2. **Class Context** - Inside classes
> 3. **Global Context** - Outside any function/class

---

## 🎯 Core Rules for `this`

> [!important] The Golden Rule **For a given function, `this` points to the object that is responsible for invoking that function.**
> 
> In Hindi: _"`this` points to that object jiske context mein woh function invoke hua."_

### Strict vs Non-Strict Mode

|Mode|`this` Behavior|
|---|---|
|**Non-Strict**|Always refers to an **object**|
|**Strict**|Can be a **value** (including `undefined`)|

---

## 🌍 Global Context

### Example: `this` in Global Scope

```javascript
console.log(this); // Window (browser) or global (Node.js)
```

> [!success] Global Context
> 
> - In **browser**: `this` → `window` object
> - In **Node.js**: `this` → `global` object
> - At the top level, `this` refers to the global object

---

## 🔧 Function Context

### Basic Function Examples

```javascript
"use strict";

const fn1 = function () {
  console.log(this);
};

const fn2 = () => console.log(this);

fn1(); // undefined (strict mode)
fn2(); // Window (arrow function takes from global)
```

> [!warning] Strict Mode Impact **In Strict Mode:**
> 
> - Regular function: `this` = `undefined`
> - Arrow function: `this` = lexical context (global)
> 
> **In Non-Strict Mode:**
> 
> - Regular function: `this` = `window`
> - Arrow function: `this` = lexical context (global)

---

## 🎨 Object Method Context

### Example 1: Regular Functions vs Arrow Functions

```javascript
let obj = {
  name: "Outer Object",
  getThis1: function () {
    console.log(this);
  },
  getThis2: () => console.log(this),
  innerObj: {
    name: "Inner Object",
    getThis3: function () {
      console.log(this);
    },
    getThis4: () => console.log(this),
  },
};

obj.getThis1();           // obj (the outer object)
obj.getThis2();           // Window (arrow function)
obj.innerObj.getThis3();  // innerObj
obj.innerObj.getThis4();  // Window (arrow function)
```

> [!important] Key Insights **Regular Functions (`function()`):**
> 
> - ✅ `this` = Object that called the method
> - ✅ `obj.getThis1()` → `this` is `obj`
> - ✅ `obj.innerObj.getThis3()` → `this` is `innerObj`
> 
> **Arrow Functions (`() =>`):**
> 
> - ❌ Don't have their own `this`
> - ❌ Inherit `this` from lexical scope
> - ❌ `obj.getThis2()` → `this` is `Window` (from global scope)

---

### Example 2: `this` in Object Literal

```javascript
let obj1 = {
  a: this,
};

console.log(obj1.a); // Window
```

> [!note] Why Window?
> 
> - Object is created in **global context**
> - `this` refers to global object at creation time
> - `obj1.a` stores reference to `Window`

---

## 🔗 Prototype Chain and `this`

### Example: Inherited Methods

```javascript
const obj1 = {
  name: "obj1",
  getThis: function getThis() {
    return this;
  },
};

const obj2 = {
  name: "obj2",
  getThis: function getThis() {
    return this;
  },
};

console.log(obj1.getThis()); // { name: 'obj1', getThis: [Function] }
console.log(obj2.getThis()); // { name: 'obj2', getThis: [Function] }
```

### Inheritance with `__proto__`

```javascript
const obj3 = {
  name: "obj3",
};
obj3.__proto__ = obj1;

console.log(obj3.getThis()); // { name: 'obj3' }
```

> [!success] Important Point **Even though `getThis` is inherited from `obj1`:**
> 
> - 🎯 `this` still refers to `obj3` (the caller)
> - ✅ Not where the function is defined
> - ✅ But where (or by whom) it's called
> 
> **Rule:** `this` points to the object responsible for invoking the function, not the object where the function is defined.

---

## ⚙️ Strict Mode Differences

### Example: Primitive Values

```javascript
function getThisStrict() {
  "use strict";
  return this;
}

function getThis() {
  return this;
}

Number.prototype.getThisStrict = getThisStrict;
Number.prototype.getThis = getThis;

const num = 5;

console.log(num.getThisStrict());      // 5 (number)
console.log(typeof num.getThisStrict()); // "number"

console.log(num.getThis());            // Number {5} (wrapped)
console.log(typeof num.getThis());     // "object"
```

> [!important] Strict Mode with Primitives **Strict Mode:**
> 
> - ✅ `this` can be a primitive value
> - ✅ No automatic wrapping
> - ✅ `num.getThisStrict()` → `5` (number)
> 
> **Non-Strict Mode:**
> 
> - ⚠️ Primitives are **auto-wrapped** in objects
> - ⚠️ `num.getThis()` → `Number {5}` (object)

### Function Without Context

```javascript
function getThisStrict() {
  "use strict";
  return this;
}

function getThis() {
  return this;
}

console.log(getThisStrict()); // undefined
console.log(getThis());       // Window
```

> [!warning] No Context Rule **If a function is called without any context (no object):**
> 
> - **Strict Mode:** `this` = `undefined`
> - **Non-Strict Mode:** `this` = `Window` (this substitution)

---

## 📞 Callback Functions

### Example 1: Array Methods

```javascript
function logThisStrict() {
  "use strict";
  console.log(this);
}

function logThis() {
  console.log(this);
}

const arr = [1, 2, 3];

arr.forEach(logThisStrict); // undefined, undefined, undefined
arr.forEach(logThis);       // Window, Window, Window
```

> [!note] Callback Behavior **Callback functions generally don't attach to any object:**
> 
> - ❌ No automatic `this` binding
> - ⚠️ Strict/non-strict mode rules apply
> - ✅ Unless explicitly provided context

### Example 2: Providing Context to Callbacks

```javascript
let obj = {
  name: "obj",
};

function logThis() {
  console.log(this);
}

arr.forEach(logThis, obj); // obj, obj, obj
```

> [!success] `thisArg` Parameter **Many array methods accept a second parameter (`thisArg`):**
> 
> - `forEach(callback, thisArg)`
> - `map(callback, thisArg)`
> - `filter(callback, thisArg)`
> 
> This sets the `this` value for the callback!

### Example 3: Using `bind()`

```javascript
let obj = {
  name: "obj",
};

function x(cb) {
  console.log("x called");
  cb.bind(obj)(); // Binds obj as 'this'
  cb();           // No binding
}

x(function () {
  console.log("cb called -", this);
});
// Output:
// x called
// cb called - obj
// cb called - Window (or undefined in strict)
```

> [!tip] bind() Method **`bind()` creates a new function with `this` bound:**
> 
> - `cb.bind(obj)()` → Executes with `this` = `obj`
> - `cb()` → Executes with `this` = `Window` (or `undefined`)

---

## ➡️ Arrow Functions

> [!abstract] Arrow Function Rule **Arrow functions DON'T have their own `this` binding.**
> 
> They **inherit** `this` from their **enclosing lexical context** (where they're defined, not where they're called).

### Example 1: Global Arrow Function

```javascript
const fn = () => console.log(this);
fn(); // Window
```

> [!info] Why Window?
> 
> - Arrow function defined in global scope
> - Lexical context = global
> - `this` = `Window`

---

### Example 2: Arrow Function in Object Method

```javascript
const obj = {
  name: "obj",
  logThis1: () => console.log(this),
  logThis2: function () {
    const fn = () => console.log(this);
    fn();
  },
};

obj.logThis1(); // Window (lexical = global)
obj.logThis2(); // obj (lexical = logThis2)
```

> [!important] Two Scenarios **Scenario 1: `obj.logThis1()`**
> 
> - Arrow function defined at **object literal level**
> - Lexical context = **global scope**
> - `this` = `Window`
> 
> **Scenario 2: `obj.logThis2()`**
> 
> - Arrow function defined **inside regular function**
> - Lexical context = `logThis2` function
> - `this` = `obj` (inherited from `logThis2`)

---

### Example 3: Nested Objects

```javascript
const obj1 = {
  name: "parent",
  logThis1: () => console.log(this),
  logThis2: function () {
    const obj2 = {
      name: "child",
      logThis3: () => console.log(this),
    };
    obj2.logThis3();
  },
};

obj1.logThis2(); // obj1
```

> [!success] Lexical Inheritance Chain **Execution Flow:**
> 
> 1. `obj1.logThis2()` called → `this` = `obj1`
> 2. Inside `logThis2`, arrow function `logThis3` defined
> 3. `logThis3` inherits `this` from `logThis2`
> 4. Result: `this` = `obj1`

---

### Example 4: Arrow vs Regular in Nested Objects

```javascript
const obj1 = {
  name: "parent",
  obj2: {
    name: "child",
    logThis2: () => console.log(this),
    logThis3: function () {
      console.log(this);
    },
  },
};

obj1.obj2.logThis2(); // Window (lexical = global)
obj1.obj2.logThis3(); // obj2 (called by obj2)
```

> [!warning] Critical Difference **Arrow Function (`logThis2`):**
> 
> - Defined at object literal level
> - Lexical context = global
> - `this` = `Window`
> 
> **Regular Function (`logThis3`):**
> 
> - Has its own `this` binding
> - Called by `obj2`
> - `this` = `obj2`

---

### Example 5: Arrow Function Inside Regular Function

```javascript
function fn() {
  const arrowFn = () => console.log(this);
  arrowFn();
}

fn(); // Window (in non-strict) or undefined (in strict)
```

> [!note] Lexical Inheritance
> 
> - `arrowFn` inherits `this` from `fn`
> - `fn()` called without context
> - `this` in `fn` = `Window` (non-strict) or `undefined` (strict)
> - `arrowFn` inherits that value

---

## 🎓 Interview Questions

### Question 1: Callback Reference Loss

```javascript
const user = {
  name: "Tarush",
  logThis: function () {
    console.log(this);
  },
};

function x(cb) {
  cb();
}

x(user.logThis); // Window
```

> [!danger] Why Window? **Problem: Context is Lost!**
> 
> 1. `user.logThis` is passed as a **reference** (just the function)
> 2. When `cb()` is called, there's **no object context**
> 3. Regular function without context → `this` = `Window`

**Solution:**

```javascript
x(function () {
  user.logThis(); // user object ✅
});
```

> [!success] Why This Works
> 
> - Inner function calls `user.logThis()`
> - Now `user` is the calling object
> - `this` = `user`

---

### Question 2: setTimeout Context

```javascript
const user = {
  name: "Tarush",
  logThis: function () {
    console.log(this);
  },
};

setTimeout(user.logThis, 1000);
// Output: Window (after 1 second)

setTimeout(function () {
  user.logThis();
}, 2000);
// Output: user object (after 2 seconds)
```

> [!warning] setTimeout and `this` **Case 1: `setTimeout(user.logThis, 1000)`**
> 
> - Only function reference is passed
> - Context is lost
> - `this` = `Window`
> 
> **Case 2: Wrapper function**
> 
> - Function explicitly calls `user.logThis()`
> - Maintains object context
> - `this` = `user`

#### Closure Explanation

> [!info] Memory Management **The wrapper function forms a closure:**
> 
> 1. Callback references `user` object
> 2. Even after GEC pops off call stack
> 3. `user` reference maintained via closure
> 4. Garbage collector can't free `user` memory
> 5. When callback executes, it has access to `user`
> 6. After callback completes and no references remain
> 7. Then garbage collector frees the memory

---

### Question 3: Calculator Object

```javascript
let calculator = {
  read: function () {
    this.a = parseInt(prompt("a"));
    this.b = parseInt(prompt("b"));
  },
  add: function () {
    return this.a + this.b;
  },
  sub: function () {
    return this.a - this.b;
  },
  mul: function () {
    return this.a * this.b;
  },
  div: function () {
    return this.a / this.b;
  },
};

calculator.read();
console.log(calculator.add());
console.log(calculator.sub());
console.log(calculator.mul());
console.log(calculator.div());
```

> [!success] Method Pattern
> 
> - Each method uses `this` to access/modify object properties
> - `this.a` and `this.b` stored on calculator object
> - All methods can access shared state

---

### Question 4: Method Chaining

```javascript
let calc = {
  total: 0,
  add: function (num) {
    this.total = this.total + num;
    return this; // Returns the object itself!
  },
  subtract: function (num) {
    this.total = this.total - num;
    return this;
  },
  multiply: function (num) {
    this.total = this.total * num;
    return this;
  },
  divide: function (num) {
    this.total = this.total / num;
    return this;
  },
};

const result = calc.add(10).multiply(5).subtract(30).add(10);
console.log(result.total); // 30
```

> [!success] Method Chaining Pattern **How It Works:**
> 
> 1. Each method returns `this` (the object itself)
> 2. Allows calling another method immediately
> 3. Creates fluent API
> 
> **Execution:**
> 
> ```
> calc.add(10)      → total = 10, returns calc
>     .multiply(5)  → total = 50, returns calc
>     .subtract(30) → total = 20, returns calc
>     .add(10)      → total = 30, returns calc
> ```

---

### Question 5: setTimeout Special Behavior

```javascript
"use strict";

function x() {
  console.log(this);
}

x();        // undefined (strict mode)
window.x(); // Window

setTimeout(() => {
  console.log(this);
}, 0); // Window

setTimeout(function () {
  console.log(this);
}, 0); // Window
```

> [!important] setTimeout Rule **setTimeout callbacks are ALWAYS called in the context of `window` object:**
> 
> - ✅ Whether strict mode is on or off
> - ✅ Regardless of how setTimeout is called
> - ✅ This is a special behavior of setTimeout

---

### Question 6: setTimeout in Object Methods

```javascript
let obj = {
  fn1: function () {
    setTimeout(function () {
      console.log("1", this);
    }, 0);
  },

  fn2: function () {
    setTimeout(() => {
      console.log("2", this);
    }, 0);
  },

  fn3: setTimeout(function () {
    console.log("3", this);
  }, 0),

  fn4: setTimeout(() => {
    console.log("4", this);
  }, 0),
};

obj.fn1(); // Window (regular function in setTimeout)
obj.fn2(); // obj (arrow function inherits from fn2)

// fn3 and fn4 execute immediately during object creation:
// "3", Window
// "4", Window
```

> [!warning] Complex Scenarios **Case 1: `obj.fn1()`**
> 
> - Regular function in setTimeout
> - `this` = `Window`
> 
> **Case 2: `obj.fn2()`**
> 
> - Arrow function in setTimeout
> - Inherits `this` from `fn2`
> - `this` = `obj`
> 
> **Case 3 & 4: `fn3` and `fn4`**
> 
> - setTimeout called during **object creation**
> - Executes in **global context**
> - Both log `Window`

---

## 📊 Summary: `this` Rules

### 1. Global Context

```javascript
console.log(this); // Window (browser) or global (Node.js)
```

---

### 2. Function Context (Regular Functions)

|Scenario|Strict Mode|Non-Strict Mode|
|---|---|---|
|No context: `fn()`|`undefined`|`Window`|
|Object method: `obj.fn()`|`obj`|`obj`|
|With `call/apply/bind`|Provided object|Provided object|

---

### 3. Arrow Functions

```javascript
// Always inherit from lexical scope
const fn = () => console.log(this);
// 'this' is inherited, not determined by how it's called
```

---

### 4. Special Cases

|Scenario|`this` Value|
|---|---|
|`setTimeout` callbacks|Always `Window`|
|Event handlers|Element that fired event|
|`new` constructor|New instance|
|Strict mode primitives|Primitive value (not wrapped)|

---

## 🎯 Key Concepts from Akshay's Lecture

### 1. Global Space

```javascript
console.log(this); // globalObject (window/global)
```

---

### 2. Inside a Function (Global Space)

> [!important] This Substitution **Strict Mode:**
> 
> - `this` = `undefined`
> 
> **Non-Strict Mode:**
> 
> - `this` = `Window` (this substitution happens)
> - If `this` is `undefined` or `null`, it's replaced with global object

---

### 3. `this` Depends on the Caller

```javascript
window.x(); // this = Window
obj.x();    // this = obj
```

---

### 4. Method vs Function

> [!note] Terminology **Method:**
> 
> - Function declared as a property of an object
> - `obj.method()`
> 
> **Function:**
> 
> - Standalone function declaration
> - `function fn() {}`
> 
> Both are functions, just addressed differently based on context!

---

### 5. call, apply, bind

> [!tip] Sharing Methods **These methods allow:**
> 
> - Sharing a method among different objects
> - Calling a function in a different context
> - Making it appear the function belongs to another object

```javascript
function greet() {
  console.log(`Hello, ${this.name}`);
}

const user1 = { name: 'Alice' };
const user2 = { name: 'Bob' };

greet.call(user1);  // "Hello, Alice"
greet.call(user2);  // "Hello, Bob"
```

---

### 6. Arrow Functions

> [!abstract] No `this` Binding **Arrow functions:**
> 
> - ❌ Don't have their own `this`
> - ✅ Borrow `this` from enclosing lexical context
> - ✅ Value determined at **definition time**, not call time

```javascript
"use strict";

const obj1 = {
  a: 10,
  x: () => {
    console.log(this);
  },
};
obj1.x(); // Window (not obj1!)
```

```javascript
const obj2 = {
  a: 20,
  x: function () {
    const y = () => {
      console.log(this);
    };
    y();
  },
};
obj2.x(); // obj2 (inherited from x)
```

---

### 7. Nested Functions

```javascript
const obj3 = {
  a: 30,
  x: function () {
    console.log(this);  // obj3
    function y() {
      console.log(this); // Window (non-strict) or undefined (strict)
    }
    y();
  },
};
obj3.x();
```

> [!warning] Regular Functions Don't Inherit **Unlike arrow functions:**
> 
> - Regular function `y` has its own `this` binding
> - Called without context → `this` = `Window` or `undefined`
> - Does NOT inherit from outer function

---

## 🎓 Key Takeaways

> [!abstract] Summary

### Core Principles:

- 🎯 **`this` = calling object** (for regular functions)
- ➡️ **Arrow functions inherit** `this` lexically
- 🔄 **Context can be changed** with `call`, `apply`, `bind`
- ⚠️ **Strict mode matters** for standalone functions

### Common Pitfalls:

- ❌ Passing method references loses context
- ❌ Arrow functions as object methods → wrong `this`
- ❌ `setTimeout` always uses `Window` context
- ❌ Nested regular functions don't inherit `this`

### Best Practices:

- ✅ Use arrow functions for callbacks (inherit `this`)
- ✅ Use regular functions for object methods
- ✅ Use `bind()` when passing method references
- ✅ Be aware of strict mode implications

### Remember:

> **"`this` is not about WHERE a function is defined,** **but HOW and by WHOM it is called."**
> 
> Except for arrow functions, which inherit `this` from their lexical scope!

---

## Next topic: [[Call, Apply and Bind]]