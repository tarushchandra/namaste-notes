# JavaScript - The 'this' Keyword

#javascript #this-keyword #scope #execution-context #fundamentals

## Overview

> [!important] What is 'this'? The **`this`** keyword refers to the object that is executing the current function. It tells us **in which object's scope** a function is being called.

---

## Three Ways to Understand 'this'

### Definition 1: Execution Scope

**`this`** tells us in which **object scope** a function is called.

### Definition 2: Object Property

**`this`** refers to the object that **appends the function to its scope** (as a property) when it is executed.

### Definition 3: Nearest Scope

**`this`** attaches itself to the **nearest object scope** where the particular function is being executed.

---

## Example 1: Global Scope

```javascript
var x = 1;
a();
b();
console.log(x);

function a() {
  var x = 10;
  console.log(x);
}

function b() {
  var x = 100;
  console.log(x);
}
```

![[Screenshot from 2023-09-16 13-08-39.png]]

### Execution Context Analysis

```
Global Execution Context
├── x: 1
├── a: function
├── b: function
└── this: Window/Global Object

Function 'a' Execution Context
├── x: 10
└── this: Window/Global Object

Function 'b' Execution Context
├── x: 100
└── this: Window/Global Object
```

### Output

```
10    // from a()
100   // from b()
1     // from global
```

> [!note] Key Point Functions `a` and `b` are called in the **global space**, so `this` points to the **Window/Global Object**.

**Value of `this`:**

- In `a()`: `this` → Window/Global Object
- In `b()`: `this` → Window/Global Object
- In global: `this` → Window/Global Object

---

## Example 2: Object Method Call

```javascript
function b() {
  var x = 100;
  console.log(x);
}

var obj3 = {
  b: b,
};

obj3.b();
```

### What Happens?

1. Function `b` is defined in global scope
2. `obj3` has a property `b` that references the function `b`
3. When `obj3.b()` is called, the function executes in **obj3's scope**

### Execution Context Analysis

```
Global Execution Context
├── b: function
└── obj3: { b: function }

When obj3.b() is called:
Function 'b' Execution Context
├── x: 100
└── this: obj3  ← Points to obj3!
```

> [!important] Critical Understanding Even though function `b` is defined in global scope, when called as `obj3.b()`, the function executes in **obj3's scope**, so `this` points to **obj3**.

**Value of `this`:**

- `this` → `obj3` (because it's called as a method of obj3)

---

## Example 3: Class Instance

```javascript
class User {
  name;

  constructor(name) {
    this.name = name;
  }

  getName() {
    console.log(this.name); 
  }
}

var userObj = new User("Tarush");
userObj.getName();
```

### Execution Context Analysis

```
Global Execution Context
├── User: class
└── userObj: User instance

When userObj.getName() is called:
getName() Execution Context
└── this: userObj  ← Points to the calling object
```

### Output

```
"Tarush"
```

> [!note] Class Context `this` attaches to the **calling (parent) object**, which is `userObj`.

**Value of `this`:**

- `this` → `userObj`
- `this.name` → `"Tarush"`

---

## Example 4: Arrow Functions vs Regular Functions

```javascript
let obj = {
  getName1: function () {
    console.log("Normal Function called");
    console.log(this); // logs obj
  },
  getName2: () => {
    console.log("Arrow Function called");
    console.log(this); // logs Window/Global
  },
};

obj.getName1();
obj.getName2();
```

### Execution Context Analysis

|Method|Function Type|`this` Points To|Reason|
|---|---|---|---|
|`obj.getName1()`|Regular Function|`obj`|Regular functions have their own `this`|
|`obj.getName2()`|Arrow Function|Window/Global|Arrow functions inherit `this` from parent scope|

### Output

```
"Normal Function called"
[object Object]  // obj

"Arrow Function called"
Window {...}     // Global object
```

> [!warning] Arrow Function Behavior **Arrow functions DO NOT have their own `this`**. They inherit `this` from the surrounding lexical scope (where they were defined).

**Value of `this`:**

- `obj.getName1()`: `this` → `obj` ✅
- `obj.getName2()`: `this` → Window/Global Object ⚠️

---

## Example 5: Nested Objects

```javascript
var obj1 = {
  obj2: {
    getName1: function () {
      console.log("Normal Function called");
      console.log(this);
    },
  },
};

obj1.obj2.getName1();
```

### Execution Context Analysis

```
obj1
└── obj2
    └── getName1: function
        └── this: obj2  ← Points to immediate parent object
```

### Output

```
"Normal Function called"
{ getName1: [Function: getName1] }  // obj2
```

> [!tip] Nested Object Rule `this` points to the **immediate parent object** that calls the method, not the outermost object.

**Value of `this`:**

- `this` → `obj2` (NOT obj1!)
- The function is called as `obj2.getName1()`, so `this` refers to `obj2`

---

## The 'this' Decision Tree

```
Is it an arrow function?
├── YES → Use parent scope's 'this'
└── NO → Continue...
    │
    Is it called with 'new'?
    ├── YES → 'this' = new object
    └── NO → Continue...
        │
        Is it called as object.method()?
        ├── YES → 'this' = that object
        └── NO → 'this' = Window/Global (strict mode: undefined)
```

---

## Summary Table

|Scenario|Code|`this` Points To|
|---|---|---|
|**Global Function**|`function foo() {}` <br> `foo()`|Window/Global|
|**Object Method**|`obj.method()`|`obj`|
|**Nested Object**|`obj1.obj2.method()`|`obj2` (immediate parent)|
|**Arrow Function**|`obj.arrow = () => {}` <br> `obj.arrow()`|Parent lexical scope|
|**Constructor**|`new User()`|New instance|
|**Class Method**|`userObj.method()`|`userObj`|

---

## Key Takeaways

- [x] `this` refers to the object executing the current function
- [x] In global scope, `this` → Window/Global Object
- [x] For object methods, `this` → the calling object
- [x] Arrow functions **do not have their own** `this`
- [x] Arrow functions inherit `this` from parent scope
- [x] In nested objects, `this` → immediate parent object
- [x] `this` is determined by **how the function is called**, not where it's defined

---

## Common Mistakes

### Mistake 1: Assuming Arrow Functions Work Like Regular Functions

```javascript
const obj = {
  value: 42,
  regular: function() {
    console.log(this.value); // 42 ✅
  },
  arrow: () => {
    console.log(this.value); // undefined ❌
  }
};

obj.regular(); // Works!
obj.arrow();   // Doesn't work as expected
```

### Mistake 2: Losing Context

```javascript
const obj = {
  value: 42,
  getValue: function() {
    console.log(this.value);
  }
};

const getValue = obj.getValue;
getValue(); // undefined ❌ (this is now Window/Global)
```

**Solution:** Use `.bind()`, `.call()`, or `.apply()`

```javascript
const getValue = obj.getValue.bind(obj);
getValue(); // 42 ✅
```

---

## Visual Representation

### Regular Function

```
obj.method()
    ↓
  this = obj
```

### Arrow Function

```
obj.arrowMethod()
    ↓
  this = (parent scope's this)
```

### Nested Call

```
obj1.obj2.method()
         ↓
       this = obj2 (immediate parent)
```

---
### Next topic: [[Scope Chain]]


