# JavaScript Hoisting

#javascript #hoisting #execution-context #fundamentals

## Overview

> [!important] What is Hoisting? **Hoisting** is the phenomenon/process in JavaScript by which we can access variables and functions **before initializing them** without getting errors.

This behavior is a direct result of how the [[Execution Context]] works, specifically the **Memory Allocation Phase**.

---

## Understanding Hoisting Through Execution Context

### Example 1: Basic Hoisting

```javascript
console.log(x);
console.log(getName());

var x = 5;

function getName() {
  console.log("Namaste JS");
}
```

#### Memory Allocation Phase (Before Code Execution)

|Identifier|Value|
|---|---|
|`x`|`undefined`|
|`getName`|`{...}` (function reference)|

#### Code Execution Phase (Line by Line)

**Line 1:** `console.log(x)`

- Output: `undefined` ✓
- Why? `x` was already allocated memory with value `undefined`

**Line 2:** `console.log(getName())`

- Output: `"Namaste JS"` ✓
- Why? `getName` already has the complete function reference

**Line 4:** `var x = 5`

- Now `x` is assigned the value `5`

> [!note] Key Insight Variables declared with `var` are hoisted with value `undefined`, while function declarations are hoisted with their complete definition.

---

## Hoisting with Different Function Types

### Example 2: Arrow Functions vs Function Expressions vs Function Declarations

```javascript
console.log(getName1());
console.log(getName2());
console.log(getName3());

var getName1 = () => {
  console.log("Namaste JS 1");
};

var getName2 = function () {
  console.log("Namaste JS 2");
};

function getName3() {
  console.log("Namaste JS 3");
}
```

### Memory Allocation Phase

|Identifier|Value|Reason|
|---|---|---|
|`getName1`|`undefined`|Arrow function stored in variable|
|`getName2`|`undefined`|Function expression stored in variable|
|`getName3`|`{...}`|Function declaration|

### Code Execution Results

#### Case 1: Arrow Function

```javascript
console.log(getName1()); // ❌ TypeError: getName1 is not a function
```

**Why?** `getName1` is `undefined`, not a function (yet)

#### Case 2: Function Expression

```javascript
console.log(getName2()); // ❌ TypeError: getName2 is not a function
```

**Why?** `getName2` is `undefined`, not a function (yet)

#### Case 3: Function Declaration

```javascript
console.log(getName3()); // ✅ Output: "Namaste JS 3"
```

**Why?** `getName3` already has the complete function reference

> [!warning] Critical Difference Arrow functions and function expressions behave like **variables** during hoisting, while function declarations behave like **functions**.

---

## Hoisting Behavior Summary

### Variables (`var`)

```javascript
console.log(myVar); // undefined (no error!)
var myVar = 10;
console.log(myVar); // 10
```

**Hoisted as:** `undefined`

### Function Declarations

```javascript
greet(); // "Hello!" (works!)

function greet() {
  console.log("Hello!");
}
```

**Hoisted as:** Complete function reference

### Function Expressions

```javascript
greet(); // ❌ TypeError: greet is not a function

var greet = function() {
  console.log("Hello!");
};
```

**Hoisted as:** `undefined` (variable hoisting)

### Arrow Functions

```javascript
greet(); // ❌ TypeError: greet is not a function

var greet = () => {
  console.log("Hello!");
};
```

**Hoisted as:** `undefined` (variable hoisting)

---

## Comparison Table

|Type|Declaration|Hoisted?|Hoisted Value|Can Call Before Declaration?|
|---|---|---|---|---|
|**var variable**|`var x = 5`|✅ Yes|`undefined`|No (not a function)|
|**Function Declaration**|`function foo() {}`|✅ Yes|Full function|✅ Yes|
|**Function Expression**|`var foo = function() {}`|✅ Yes (as var)|`undefined`|❌ No|
|**Arrow Function**|`var foo = () => {}`|✅ Yes (as var)|`undefined`|❌ No|
|**let/const**|`let x = 5`|🟡 Sort of*|TDZ|❌ No|

*`let` and `const` are technically hoisted but placed in the **Temporal Dead Zone (TDZ)**

---

## Visual Representation

### Function Declaration Hoisting

```
Memory Phase:
┌──────────────────────────┐
│ greet: function() {...}  │ ← Full function available
└──────────────────────────┘
         ↓
Code Execution:
greet(); ← ✅ Works!
```

### Function Expression Hoisting

```
Memory Phase:
┌──────────────────────────┐
│ greet: undefined         │ ← Only undefined available
└──────────────────────────┘
         ↓
Code Execution:
greet(); ← ❌ TypeError!
         ↓
greet = function() {...}; ← Now it's a function
```

---

## Real-World Implications

> [!tip] Best Practice While hoisting allows you to use functions before declaration, it's better to:
> 
> - Declare variables before using them
> - Use function declarations if you need hoisting
> - Prefer `const` and `let` over `var` (they have better scoping)

```javascript
// ❌ Confusing (relies on hoisting)
console.log(value);
var value = 10;

// ✅ Clear and readable
var value = 10;
console.log(value);
```

---

## Key Takeaways

- [x] Hoisting happens during the **Memory Allocation Phase** of execution context
- [x] `var` variables are hoisted with value `undefined`
- [x] Function declarations are hoisted with their complete definition
- [x] Function expressions and arrow functions behave like variables (hoisted as `undefined`)
- [x] You can call function declarations before they appear in code
- [x] You **cannot** call function expressions/arrow functions before declaration

---

## Common Pitfalls

### Pitfall 1: Assuming All Functions Hoist the Same Way

```javascript
// This works ✅
regularFunc();
function regularFunc() {}

// This doesn't work ❌
arrowFunc();
const arrowFunc = () => {};
```

### Pitfall 2: Relying on Variable Hoisting

```javascript
console.log(x); // undefined (not an error, but confusing!)
var x = 5;
```

---
## Next topic: [[Function Internal Working]]



