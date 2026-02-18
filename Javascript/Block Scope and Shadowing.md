#javascript #block-scope #shadowing #var-let-const

---

## Core Concepts:

### Block

- Anything written inside a block `{ }`, will be considered as **one statement**.
- We use blocks where we want to put **multiple lines of code** where JS expects only one statement

**Example:**

```javascript
// JS expects one statement after if
if (condition) 
  console.log("Only one statement allowed here");

// Use block to execute multiple statements
if (condition) {
  console.log("Statement 1");
  console.log("Statement 2");
  console.log("Statement 3");
}
```

> [!tip] Block Purpose Blocks group multiple statements into one, allowing you to write multiple lines where JavaScript expects only one statement.

---

### Scope

- **Scope** is basically just a **boundary** where we can expect any variable to have its influence upon different parts of the code like some other variables and functions if present in the same scope.

**Simple Definition:** Scope = Where a variable can be accessed from

```
┌──────────────────────────────────┐
│   Global Scope                   │
│   (Accessible everywhere)        │
│                                  │
│   ┌──────────────────────────┐  │
│   │  Function Scope          │  │
│   │  (Accessible in function)│  │
│   │                          │  │
│   │   ┌──────────────────┐   │  │
│   │   │  Block Scope     │   │  │
│   │   │  (Only in block) │   │  │
│   │   └──────────────────┘   │  │
│   └──────────────────────────┘  │
└──────────────────────────────────┘
```

---

## Variables and Block Scope

Variables created through different keywords (var, let and const) have **different impact** on the block scope:

### var Variables

- Any var variable will **always append to the global object**. (whether declared in the global or block scope)

### let and const Variables

- Any let or const variable will append to the **script object**. (if declared in the global scope)
- If the let or const variable is declared inside a block, then it will append to **that particular block** and those variables will be **deleted from memory** when JS engine done with the execution of that particular block. **(most important!)**

> [!tip] let/const variables helps with the **efficient memory management** rather var variables which append themselves to global object.

**Visual Representation:**

```javascript
{
  var a = 10;    // → Global Object (window)
  let b = 20;    // → Block Scope (this block only)
  const c = 30;  // → Block Scope (this block only)
}
// After block executes:
// a still in memory ⚠️
// b deleted from memory ✅
// c deleted from memory ✅
```

---

## Why Use let and const Over var?

It's a **good practice** to use let and const over var:

### 1. More Strict Than var

- They enforce better coding practices
- Catch errors early (TDZ, re-declaration errors)

### 2. Maintain Separate Space

- They maintain a **separate space** than global object which is a good thing because global object should be meant for having fundamental browser related things like event listener functions and stuff like that.
- So let and const variables **maintain consistency overall**

### 3. Better Memory Management

**If we use let and const variables in a block:**

- then those variables will **only be present for the time being** when that particular block is executed
- After that block is executed, those variables will be **deleted from the memory**.

**If we use var variables in a block:**

- then var variables will be **appended to the global object** and won't be removed from the global object upon block execution is successfully completed
- which will unnecessarily create **memory leaks**.
- Since now we are done with our block execution and we don't need those variables now, but still those variables will be present in the global object which will **consume memory or resources** which we could have used for different purposes rather than just storing unnecessary variables.

**Memory Timeline Comparison:**

```
let/const in block:
├─ Block starts → Variable created in block scope
├─ Block executes → Variable used
└─ Block ends → Variable deleted ✅ Memory freed!

var in block:
├─ Block starts → Variable created in global scope
├─ Block executes → Variable used
└─ Block ends → Variable STILL in global scope ⚠️
    └─ Stays in memory until page closes!
```

---

## Code Examples

### Example 1: Basic Block Scope

```javascript
let b = 100;
{
  var a = 10;
  let b = 20;
  const c = 30;
  console.log(a); // 10
  console.log(b); // 20
  console.log(c); // 30
}
console.log(b); // 100
```

**Scope Breakdown:**

```
1. Block Scope - (b = 20, c = 30)
2. Script Scope - (b = 100)
3. Global Scope - (a = 10)
```

**What happens:**

- Inside block: `b` refers to block-scoped `b = 20`
- Outside block: `b` refers to script-scoped `b = 100`
- `a` is in global scope (accessible everywhere)
- `c` only exists inside the block

> [!note] Key Observation The `let b = 20` inside the block doesn't affect the `let b = 100` outside. They're in different scopes!

---

### Example 2: Variable Shadowing

```javascript
var a = 100;
{
  let a = 10;
  console.log(a); // 10
}
console.log(a); // 100
```

**Scope Breakdown:**

```
1. Block Scope - (a = 10)
2. Global Scope - (a = 100)
```

**Variable Shadowing:**

- `let a` **shadows** `var a` inside this block
- `var a` is stored in **global object**
- `let a` is stored in **this particular block**
- So, they both **don't clash** while storing

**Visual Representation:**

```
Global Scope: var a = 100
       ↓
    { Block Scope: let a = 10 } ← Shadows outer 'a'
       ↓
Global Scope: var a = 100 (unchanged)
```

> [!tip] Shadowing Inner scope variable "shadows" (hides) the outer scope variable with the same name. The outer variable still exists, just temporarily hidden!

---

### Example 3: Illegal Shadowing

```javascript
let a = 100;
{
  var a = 10; // ❌ SyntaxError: Identifier 'a' has already been declared
  console.log(a);
}
console.log(a);
```

**Why This is Illegal:**

**Illegal Shadowing:**

- `var a` tries to shadow `let a`
- `let a` is stored in **script object** (global storage for let and const)
- `var a` is stored in **global object**

**The Problem:**

1. Now, in storing both these variables is **not a problem** because both locations are separate from each other and doesn't interface with each other.
2. Problem is `var a` **crosses the boundary** of its block scope since it is stored in global object, meaning `var a` doesn't get deleted from the memory when its done with block execution.
3. Now the question arises, which (variable a) value should be considered (let or var).
4. Here comes the clash, hence comes an error.

**Why the Error:**

```
Script Scope: let a = 100 (already declared)
       ↓
    { 
      var a = 10 tries to go to Global Scope
      ↓
      But 'a' is already declared in Script Scope!
      ↓
      ❌ Error: Can't redeclare!
    }
```

> [!warning] Illegal Shadowing Rule A `var` variable **cannot shadow** a `let`/`const` variable because `var` leaks out of the block scope and tries to exist in the same space, causing a conflict!

**Valid vs Invalid Shadowing:**

✅ **Valid:**

```javascript
let a = 10;
{
  let a = 20; // ✅ Works! Different scopes
}
```

✅ **Valid:**

```javascript
var a = 10;
{
  let a = 20; // ✅ Works! let is block-scoped
}
```

❌ **Invalid:**

```javascript
let a = 10;
{
  var a = 20; // ❌ Error! var leaks out of block
}
```

---

### Example 4: Shadowing in Function Scope

```javascript
let a = 10;
function x() {
  var a = 20;
  console.log(a); // 20
}
x();
console.log(a); // 10
```

**Scope Breakdown:**

```
1. Local Scope (function x) - (a = 20)
2. Script Scope - (a = 10)
```

**Shadowing also works the same way in function scope**

This function will have its **own execution context** in which the `var a` variable will be **local to this particular function** and it will be **isolated from outer scope**. This way `var a` will not cross its scope boundary (in this case, its function's boundary and doesn't clash with `let a` present in parent scope)

**Why This Works:**

```
Script Scope: let a = 10
       ↓
    function x() {
      Local Scope: var a = 20 ← Contained in function!
    } ← Function boundary prevents leaking
       ↓
Script Scope: let a = 10 (unchanged)
```

> [!important] Function Scope is Different Unlike blocks, functions create a **strong boundary** for `var` variables. They don't leak out of function scope!

---

### Example 5: Nested Block Scopes

```javascript
let a = 10;
{
  let b = 20;
  {
    let c = 30;
  }
}
```

**Scope Breakdown:**

```
1. Block Scope (innermost) - (c = 30)
2. Block Scope (middle) - (b = 20)
3. Script Scope - (a = 10)
```

**Each and every block have its own lexical scope.**

**Visual Hierarchy:**

```
Script Scope: let a = 10
    ↓
  { Block 1: let b = 20
      ↓
    { Block 2: let c = 30
        ↓
        Can access: c, b, a
    }
      ↓
      Can access: b, a (not c!)
  }
    ↓
    Can access: a (not b or c!)
```

**Access Rules:**

- Inner blocks can access outer scope variables
- Outer blocks **cannot** access inner scope variables
- Each block creates its own isolated scope

---

### Example 6: Arrow Functions vs Normal Functions

```javascript
// Scope patterns of Arrow Functions and Normal Functions 
// behave exactly the same way
```

**Both Create Block Scope:**

```javascript
// Normal Function
let x = 10;
{
  let x = 20;
  function normal() {
    console.log(x); // 20 (from block scope)
  }
  normal();
}

// Arrow Function
let y = 10;
{
  let y = 20;
  const arrow = () => {
    console.log(y); // 20 (from block scope)
  };
  arrow();
}
```

> [!note] Scope Behavior When it comes to **block scope**, arrow functions and regular functions behave identically. The difference is in how they handle `this`, not scope!

---

## Summary Comparison Tables

### Variable Storage Locations

|Declaration|Global Scope|Block Scope|Function Scope|
|---|---|---|---|
|`var` in global|Global Object|❌ Leaks to global|❌ Leaks to global|
|`var` in function|❌ N/A|❌ Leaks to function|Local Scope ✅|
|`let/const` in global|Script Scope|❌ N/A|❌ N/A|
|`let/const` in block|❌ N/A|Block Scope ✅|❌ N/A|
|`let/const` in function|❌ N/A|❌ N/A|Local Scope ✅|

### Shadowing Rules

|Outer Variable|Inner Variable|Result|Reason|
|---|---|---|---|
|`var`|`let`|✅ Valid|`let` is block-scoped|
|`var`|`const`|✅ Valid|`const` is block-scoped|
|`var`|`var`|✅ Valid|Both in same scope|
|`let`|`let`|✅ Valid|Inner creates new scope|
|`let`|`var`|❌ Illegal|`var` leaks and conflicts|
|`const`|`var`|❌ Illegal|`var` leaks and conflicts|

### Memory Management

|Scenario|var|let/const|
|---|---|---|
|**Block scope**|Leaks to parent|Stays in block|
|**After block ends**|Still in memory ⚠️|Deleted from memory ✅|
|**Memory efficiency**|Poor (holds longer)|Good (freed immediately)|
|**Memory leaks**|Possible ⚠️|Prevented ✅|

---

## Key Takeaways

- [x] Blocks `{ }` group multiple statements into one
- [x] Scope defines where variables can be accessed
- [x] `var` always goes to global/function scope (leaks from blocks)
- [x] `let/const` respect block scope (contained)
- [x] Block-scoped variables are deleted after block execution
- [x] Shadowing: inner variable hides outer variable
- [x] Illegal shadowing: `var` cannot shadow `let/const` in blocks
- [x] Function scope contains `var` variables (doesn't leak)
- [x] Nested blocks create nested scopes (lexical scoping)
- [x] Arrow and normal functions behave the same for scope

---

## Visual Memory Model

```
┌─────────────────────────────────────────┐
│           JavaScript Memory             │
├─────────────────────────────────────────┤
│                                         │
│  Global Object (window)                 │
│  └── var variables (global)             │
│                                         │
│  Script Scope                           │
│  └── let/const variables (global)       │
│                                         │
│  Block Scope (temporary)                │
│  └── let/const variables (block)        │
│      ↓                                  │
│      Deleted after block executes! ✨    │
│                                         │
│  Local Scope (function)                 │
│  └── var/let/const in function          │
│      ↓                                  │
│      Deleted after function executes!   │
│                                         │
└─────────────────────────────────────────┘
```

---

## Best Practices

### ✅ DO

```javascript
// Use let/const in blocks
{
  let temp = processData();
  const result = calculate(temp);
  console.log(result);
} // temp and result freed from memory ✅

// Use appropriate scope
if (condition) {
  const data = fetchData(); // Only exists when needed
  process(data);
}

// Shadow intentionally with let/const
let count = 0;
{
  let count = 10; // Different variable, clear intent
  console.log(count); // 10
}
console.log(count); // 0
```

### ❌ DON'T

```javascript
// Don't use var in blocks (memory leak)
{
  var leakyVariable = "I stay forever!"; // ⚠️
}

// Don't create illegal shadowing
let x = 10;
{
  var x = 20; // ❌ Error!
}

// Don't pollute global scope
var globalPollution = "I'm on window object!"; // ⚠️
```

---
## Next topic: [[Closures]] 



