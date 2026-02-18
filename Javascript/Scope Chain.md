# JavaScript - Scope Chain

#javascript #scope-chain #lexical-scope #execution-context #fundamentals

## Overview

> [!important] What is Scope Chain? The **Scope Chain** is the mechanism JavaScript uses to resolve variable references. When a variable is accessed, JavaScript searches through a chain of scopes from the current scope outward until it finds the variable or reaches the global scope.

---

## Core Concept: Lexical Scope

**Lexical Scope** means that the scope of a variable is determined by **where it is written in the code**, not where it is executed.

> [!note] Key Understanding Functions carry their lexical environment (scope) with them, even when executed elsewhere. This creates a chain of references to outer scopes.

---

## Example: Understanding Scope Chain

```javascript
function a() {
  var b = 10;
  c();
  function c() {
    console.log(b);
  }
}

a();
```

### Output

```
10
```

---

## Execution Context Analysis

### Step 1: Global Execution Context

```
Global Execution Context
├── a: function
└── this: Window/Global
```

### Step 2: Function 'a' Execution Context

When `a()` is called:

```
Function 'a' Execution Context
├── b: 10
├── c: function
├── this: Window/Global
└── Lexical Environment: points to Global scope
```

### Step 3: Function 'c' Execution Context

When `c()` is called inside `a()`:

```
Function 'c' Execution Context
├── (no local variables)
├── this: Window/Global
└── Lexical Environment: points to function 'a' scope
```

---

## The Scope Chain Visualization

```
┌─────────────────────────────────────┐
│   Global Scope                      │
│   ├── a: function                   │
│   └── this: Window                  │
│        ↑                             │
│        │ references                  │
│        │                             │
│   ┌────┴──────────────────────────┐ │
│   │  Function 'a' Scope           │ │
│   │  ├── b: 10                    │ │
│   │  ├── c: function              │ │
│   │  └── this: Window             │ │
│   │       ↑                        │ │
│   │       │ references             │ │
│   │       │                        │ │
│   │  ┌────┴────────────────────┐  │ │
│   │  │ Function 'c' Scope      │  │ │
│   │  │ ├── (no local vars)     │  │ │
│   │  │ └── this: Window        │  │ │
│   │  │                          │  │ │
│   │  │ Looks for 'b':          │  │ │
│   │  │ 1. Local scope? ❌      │  │ │
│   │  │ 2. Parent scope? ✅     │  │ │
│   │  │    Found b = 10!        │  │ │
│   │  └─────────────────────────┘  │ │
│   └──────────────────────────────┘ │
└─────────────────────────────────────┘
```

---

## How Variable Resolution Works

When `console.log(b)` is executed inside function `c`:

### Step-by-Step Search Process

1. **Look in local scope (function 'c')**
    
    - Is `b` defined in function `c`? ❌ No
2. **Look in parent scope (function 'a')**
    
    - Is `b` defined in function `a`? ✅ Yes! `b = 10`
    - Use this value ✓
3. **If not found, continue to Global scope**
    
    - (Not needed in this case)
4. **If still not found**
    
    - `ReferenceError: b is not defined`

> [!tip] Search Direction The search always goes **outward** (inner → outer), never inward or sideways.

---

## The Scope Chain in Detail

### What Gets Stored?

Each execution context stores:

1. **Local variables** - Variables declared in that scope
2. **Function declarations** - Functions defined in that scope
3. **Reference to outer environment** - Link to parent scope

### The Chain Structure

```
c's scope → a's scope → Global scope → null
```

This chain is established at **function creation time** (lexically), not at execution time.

---

## Multiple Nested Functions Example

```javascript
function outer() {
  var x = 10;
  
  function middle() {
    var y = 20;
    
    function inner() {
      var z = 30;
      console.log(x, y, z); // Can access all three!
    }
    
    inner();
  }
  
  middle();
}

outer();
```

### Scope Chain Visualization

```
inner's scope (z: 30)
    ↓ references
middle's scope (y: 20)
    ↓ references
outer's scope (x: 10)
    ↓ references
Global scope
```

### Output

```
10 20 30
```

> [!note] Key Point `inner()` can access:
> 
> - Its own variables (`z`)
> - Parent's variables (`y`)
> - Grandparent's variables (`x`)
> - Global variables

---

## Lexical Environment

### What is Lexical Environment?

A **Lexical Environment** consists of:

1. **Environment Record** - Stores local variables and functions
2. **Reference to Outer Environment** - Link to parent scope

```
Lexical Environment = {
  Environment Record: { /* local variables */ },
  Outer Environment Reference: <parent scope>
}
```

### Example Breakdown

```javascript
function a() {
  var b = 10;  // ← Stored in 'a's Environment Record
  c();
  function c() {
    console.log(b);  // ← Found via Outer Environment Reference
  }
}
```

**Function 'c' Lexical Environment:**

```javascript
{
  Environment Record: {
    // No local variables
  },
  Outer: <reference to function 'a' Lexical Environment>
}
```

**Function 'a' Lexical Environment:**

```javascript
{
  Environment Record: {
    b: 10,
    c: function
  },
  Outer: <reference to Global Lexical Environment>
}
```

---

## Scope Chain vs Call Stack

|Aspect|Scope Chain|Call Stack|
|---|---|---|
|**Purpose**|Variable resolution|Function execution tracking|
|**Determined by**|Where code is written (lexical)|Where code is called (runtime)|
|**Structure**|Linked list of scopes|Stack (LIFO)|
|**Changes**|Static (set at creation)|Dynamic (changes at runtime)|

### Important Distinction

```javascript
var global = "Global";

function outer() {
  var outerVar = "Outer";
  
  function inner() {
    console.log(outerVar); // Uses scope chain
    console.log(global);   // Uses scope chain
  }
  
  return inner;
}

var fn = outer(); // outer() executed and popped from call stack
fn(); // inner() uses scope chain (outer's scope still accessible!)
```

> [!important] Critical Understanding Even though `outer()` has finished executing and is removed from the call stack, `inner()` can still access `outerVar` through the scope chain!

This is the foundation of **[[Closures]]**.

---

## Variable Shadowing

When inner and outer scopes have variables with the same name:

```javascript
var x = 100;

function a() {
  var x = 10; // Shadows global x
  
  function c() {
    var x = 1; // Shadows both outer x's
    console.log(x); // 1
  }
  
  c();
  console.log(x); // 10
}

a();
console.log(x); // 100
```

### Output

```
1
10
100
```

> [!warning] Shadowing Rule The **nearest** variable in the scope chain is used. Inner variables "shadow" (hide) outer variables with the same name.

---

## Practical Examples

### Example 1: Variable Not Found

```javascript
function a() {
  c();
  function c() {
    console.log(b); // ReferenceError!
  }
}

a();
```

**Scope Chain Search:**

1. Look in `c`'s scope → Not found
2. Look in `a`'s scope → Not found
3. Look in Global scope → Not found
4. **Error:** `ReferenceError: b is not defined`

### Example 2: Accessing Global Variable

```javascript
var globalVar = "I'm global";

function a() {
  function c() {
    console.log(globalVar); // "I'm global"
  }
  c();
}

a();
```

**Scope Chain Search:**

1. Look in `c`'s scope → Not found
2. Look in `a`'s scope → Not found
3. Look in Global scope → Found! ✓

---

## Key Takeaways

- [x] Scope chain is how JavaScript resolves variable references
- [x] Each function has a reference to its outer (parent) scope
- [x] Variable lookup goes from inner scope to outer scope
- [x] Scope is determined **lexically** (where code is written)
- [x] Functions carry their scope with them (closure foundation)
- [x] Inner variables shadow outer variables with the same name
- [x] If variable not found anywhere, `ReferenceError` is thrown

---

## The Big Picture

```
┌──────────────────────────────────────────┐
│         JavaScript Execution             │
├──────────────────────────────────────────┤
│                                          │
│  1. Create Execution Context             │
│     ├── Memory Allocation Phase          │
│     └── Code Execution Phase             │
│                                          │
│  2. Establish Scope Chain                │
│     └── Link to outer environments       │
│                                          │
│  3. Resolve Variables                    │
│     └── Search through scope chain       │
│                                          │
└──────────────────────────────────────────┘
```

---

## Common Interview Questions

### Q1: What is the scope chain?

**A:** The scope chain is the mechanism JavaScript uses to resolve variable references by searching through nested scopes from inner to outer.

### Q2: What is lexical scope?

**A:** Lexical scope means scope is determined by where variables and functions are **written** in the code, not where they are executed.

### Q3: How does JavaScript find variables?

**A:** JavaScript looks in the current scope first, then searches up the scope chain through parent scopes until the variable is found or global scope is reached.

---
## Memory Aid

Think of scope chain like **looking for something in nested boxes**:

```
📦 Global Box (outermost)
  └── 📦 Function A Box
      └── 📦 Function C Box (innermost)
          └── 🔍 Looking for variable 'b'
              ├── Check Function C Box? ❌
              ├── Check Function A Box? ✅ Found!
              └── Done!
```
 ---
## Next Topic: [[Let and const]]

