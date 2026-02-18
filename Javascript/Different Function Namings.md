## 📚 Overview of Function Types

JavaScript has several ways to define functions:

- Function Statement / Function Declaration
- Function Expression
- Anonymous Function
- Named Function Expression

Each has unique characteristics, especially regarding hoisting and scope.

---

## 1️⃣ Function Statement (Declaration)

```javascript
function a() {
  console.log("a called");
}

a(); // Works!
```

> [!info] Characteristics
> 
> - **Name:** Function has an identifier (`a`)
> - **Hoisting:** ✅ Fully hoisted (definition + body)
> - **Scope:** Stored in global scope (or function scope if nested)
> - **Callable:** Can be called before declaration in code

**Hoisting Behavior:**

```javascript
a(); // ✅ Works! Logs: "a called"

function a() {
  console.log("a called");
}
```

> [!note] Function Statement is also known as **Function Declaration.**
---

## 2️⃣ Function Expression

```javascript
var b = function () {
  console.log("b called");
};

b(); // Works!
```

> [!info] Characteristics
> 
> - **Name:** Function is anonymous (no identifier)
> - **Hoisting:** ⚠️ Variable hoisted, but initialized as `undefined`
> - **Assignment:** Function assigned to variable during execution
> - **Callable:** Can only be called after assignment

**Hoisting Behavior:**

```javascript
b(); // ❌ TypeError: b is not a function

var b = function () {
  console.log("b called");
};
```

> [!warning] Why TypeError?
> 
> - `var b` is hoisted and initialized to `undefined`
> - Until line 3 executes, `b` is `undefined`, not a function
> - Treated like any other variable assignment

---

## 🔄 Function Statement vs Function Expression

> [!abstract] Key Difference: Hoisting

| Aspect                      | Function Statement       | Function Expression                |
| --------------------------- | ------------------------ | ---------------------------------- |
| **Syntax**                  | `function a() {}`        | `var b = function() {}`            |
| **Hoisting**                | ✅ Fully hoisted          | ⚠️ Variable hoisted as `undefined` |
| **Memory Phase**            | Complete function stored | Variable is `undefined`            |
| **Call Before Declaration** | ✅ Yes                    | ❌ No (TypeError)                   |
| **Use Case**                | Top-level functions      | Conditional/dynamic functions      |

### Execution Context Breakdown:

**Memory Allocation Phase:**

```javascript
// Function Statement
a: function a() { ... }  // ✅ Full function available

// Function Expression  
b: undefined  // ⚠️ Just undefined, not the function yet
```

**Code Execution Phase:**

```javascript
// Function Statement - Already available
a(); // ✅ Works

// Function Expression - Assignment happens here
var b = function() { ... }; // Now b points to the function
b(); // ✅ Now it works
```

---

## 3️⃣ Function Declaration

> [!note] Terminology Note **Function Declaration = Function Statement**
> 
> These terms are used interchangeably in JavaScript:
> 
> - "Function statement"
> - "Function declaration"
> 
> They refer to the same concept.

---

## 4️⃣ Anonymous Functions

```javascript
function() {
  console.log("anonymous");
}
```

> [!warning] Important Rules **Cannot be used as standalone statements!**
> 
> ❌ **This causes a Syntax Error:**
> 
> ```javascript
> function() {}
> // SyntaxError: Function statements require a function name
> ```
> 
> ✅ **Must be used as values:**
> 
> ```javascript
> // Assigned to variable
> var fn = function() {};
> 
> // Passed as argument
> setTimeout(function() {}, 1000);
> 
> // IIFE (Immediately Invoked)
> (function() {})();
> ```

> [!info] Definition **Anonymous Functions:**
> 
> - Functions that have **no identity** (no name)
> - Can be used as **values** assigned to variables
> - Function statements without a name
> - Only valid when used as expressions, not statements

**Common Use Cases:**

1. 🔹 Callbacks: `array.map(function(item) { })`
2. 🔹 Event handlers: `button.onclick = function() { }`
3. 🔹 IIFE: `(function() { })();`
4. 🔹 Function expressions: `var fn = function() { };`

---

## 5️⃣ Named Function Expression

```javascript
var b = function xyz() {
  console.log("b called");
};

b(); // ✅ Works! Logs: "b called"
xyz(); // ❌ ReferenceError: xyz is not defined
```

> [!important] Scope Rules **The function name (`xyz`) is NOT in global scope!**
> 
> - Function `xyz` only exists **inside** its own scope
> - Must be called using the variable name (`b`) from outside
> - The function name is primarily for **recursion** and **debugging**

### ❌ Cannot Call by Function Name Externally

```javascript
var b = function xyz() {
  console.log("b called");
};

xyz(); // ❌ ReferenceError: xyz is not defined
```

### ✅ Can Access Inside Function Scope

```javascript
var b = function xyz() {
  console.log(xyz); // ✅ Logs: [Function: xyz]
  
  // Useful for recursion
  if (condition) {
    xyz(); // Can call itself
  }
};

b(); // Call using variable name
```

> [!tip] When to Use Named Function Expressions **Benefits:**
> 
> 1. 🔄 **Recursion** - Function can call itself by name
> 2. 🐛 **Debugging** - Stack traces show the function name
> 3. 📖 **Readability** - Makes code intent clearer
> 
> **Example - Recursion:**
> 
> ```javascript
> var factorial = function fact(n) {
>   if (n <= 1) return 1;
>   return n * fact(n - 1); // Can call itself
> };
> ```

---

## 🗂️ Function Scope Storage Locations

> [!abstract] Where Functions Are Stored

### Based on Declaration Type:

|Declaration Method|Storage Location|Variable Type|
|---|---|---|
|**Function Statement**|🌍 Global Scope|-|
|**Function Expression (`var`)**|🌍 Global Scope|`var`|
|**Function Expression (`let`/`const`)**|📜 Script Scope|`let`/`const`|

### Detailed Breakdown:

#### 1. Function Statement → Global Scope

```javascript
function myFunc() {}
// Stored in: Global Scope
// Accessible: window.myFunc (in browsers)
```

#### 2. Function Expression with `var` → Global Scope

```javascript
var myFunc = function() {};
// Stored in: Global Scope
// Accessible: window.myFunc (in browsers)
```

#### 3. Function Expression with `let`/`const` → Script Scope

```javascript
let myFunc = function() {};
const myFunc2 = function() {};
// Stored in: Script Scope (separate from global)
// NOT accessible via: window.myFunc
```

> [!info] Script Scope vs Global Scope **Script Scope:**
> 
> - Separate memory space from global scope
> - Created for `let` and `const` declarations at top level
> - Not attached to `window` object
> - Still accessible throughout the script
> - Better for avoiding global namespace pollution

---

## 🌟 First-Class Functions

> [!success] Definition **First-Class Functions** (aka **First-Class Citizens**)
> 
> The ability of functions to
> 
> 1. ✅ be used as a value and store it in a variable.
> 2. ✅ pass a function as an argument to another functions.
> 3. ✅ return a function from within a function.


### 1️⃣ Functions as Values (Stored in Variables)

```javascript
// Assign function to variable
const greet = function(name) {
  return `Hello, ${name}!`;
};

// Store in array
const operations = [
  function(a, b) { return a + b; },
  function(a, b) { return a - b; }
];

// Store in object
const calculator = {
  add: function(a, b) { return a + b; },
  subtract: function(a, b) { return a - b; }
};
```

### 2️⃣ Functions as Arguments (Higher-Order Functions)

```javascript
// Function accepts another function as parameter
function execute(fn, value) {
  return fn(value);
}

function double(x) {
  return x * 2;
}

execute(double, 5); // 10

// Common examples
[1, 2, 3].map(function(x) { return x * 2; });
setTimeout(function() { console.log("Hello"); }, 1000);
```

### 3️⃣ Functions Returning Functions

```javascript
// Function returns another function
function multiplier(factor) {
  return function(number) {
    return number * factor;
  };
}

const double = multiplier(2);
const triple = multiplier(3);

double(5);  // 10
triple(5);  // 15
```


---

## 🎯 Practical Examples of First-Class Functions

### Example 1: Callback Pattern

```javascript
function processData(data, callback) {
  const processed = data.toUpperCase();
  callback(processed);
}

processData("hello", function(result) {
  console.log(result); // "HELLO"
});
```

### Example 2: Function Factory

```javascript
function createGreeter(greeting) {
  return function(name) {
    return `${greeting}, ${name}!`;
  };
}

const sayHello = createGreeter("Hello");
const sayHi = createGreeter("Hi");

sayHello("Alice"); // "Hello, Alice!"
sayHi("Bob");      // "Hi, Bob!"
```

### Example 3: Function Composition

```javascript
function compose(f, g) {
  return function(x) {
    return f(g(x));
  };
}

const double = x => x * 2;
const addOne = x => x + 1;

const doubleThenAddOne = compose(addOne, double);
doubleThenAddOne(5); // 11 (5 * 2 = 10, 10 + 1 = 11)
```

---

## 📊 Quick Reference Table

|Feature|Function Statement|Function Expression|Named Function Expression|
|---|---|---|---|
|**Syntax**|`function a() {}`|`var b = function() {}`|`var b = function xyz() {}`|
|**Hoisting**|✅ Full|⚠️ Variable only|⚠️ Variable only|
|**Name in Scope**|✅ Yes|❌ No (anonymous)|⚠️ Only internal|
|**Call Before Declaration**|✅ Yes|❌ No|❌ No|
|**Recursion Support**|✅ By name|❌ No name|✅ Internal name|
|**Stack Trace Name**|✅ Named|❌ Anonymous|✅ Named|

---

## 💡 Best Practices

> [!tip] When to Use Each Type

### Use Function Statements When:

- ✅ Defining utility functions at top level
- ✅ Need hoisting behavior
- ✅ Function is a core part of module API

### Use Function Expressions When:

- ✅ Conditionally defining functions
- ✅ Creating closures
- ✅ Passing functions as callbacks
- ✅ Need to control hoisting

### Use Named Function Expressions When:

- ✅ Need recursion without global name
- ✅ Want better debugging/stack traces
- ✅ Self-referencing required

### Use Anonymous Functions When:

- ✅ One-time use callbacks
- ✅ Short, simple operations
- ✅ Context makes purpose obvious

---

## 🎓 Key Takeaways

> [!abstract] Summary
> 
> ### Function Types:
> 
> - 📝 **Statement** = Fully hoisted, global scope
> - 🔄 **Expression** = Variable hoisting only
> - 🏷️ **Named Expression** = Internal name for recursion
> - ❓ **Anonymous** = Must be used as values
> 
> ### First-Class Functions Enable:
> 
> - 💾 Storage in variables and data structures
> - 📤 Passing as arguments (callbacks)
> - 📥 Returning from functions (factories)
> - 🔗 Powerful patterns (composition, currying, HOF)
> 
> ### Scope Storage:
> 
> - `function` declarations → Global scope
> - `var` expressions → Global scope
> - `let`/`const` expressions → Script scope

---

## Next topic: [[Callback Functions]]