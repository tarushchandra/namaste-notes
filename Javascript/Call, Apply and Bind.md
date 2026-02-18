# JavaScript Call, Apply, and Bind

## Overview

These methods allow you to control the `this` context when invoking functions in JavaScript.

---

## Call Method

### Basic Usage

```javascript
let obj = {
  name: "obj",
};

function logThis() {
  console.log(this);
}

logThis();           // logs window/global object
logThis.call(obj);   // logs obj
```

### With Arguments

```javascript
let obj = {
  name: "Tarush",
};

function logThis(age, city) {
  console.log(this, age, city);
}

logThis(23, "Kanpur");           // this = window/global
logThis.call(obj, 23, "Kanpur"); // this = obj
```

**Syntax**: `function.call(thisArg, arg1, arg2, ...)`

---

## Apply Method

### Basic Usage

```javascript
let obj = {
  name: "Tarush",
};

function logThis(age, city) {
  console.log(this, age, city);
}

logThis.apply(obj, [23, "Kanpur"]); // this = obj
```

**Syntax**: `function.apply(thisArg, [argsArray])`

**Key Difference**: Apply takes arguments as an **array**, while Call takes them **individually**.

---

## Bind Method

### Basic Usage

```javascript
let obj = {
  name: "Tarush",
};

function logThis(age, city) {
  console.log(this, age, city);
}

const boundedFn = logThis.bind(obj, 23, "Kanpur");
boundedFn(); // logs: obj, 23, "Kanpur"
```

**Key Difference**: Bind **returns a new function** with the bound context, rather than invoking immediately.

---

## Polyfills

### Call Polyfill

```javascript
let obj = {
  name: "Tarush",
};

function logThis(age, city) {
  console.log(this, age, city);
}

// ❌ BAD APPROACH - modifies Object.prototype
Function.prototype.myCall = function (obj = {}, ...args) {
  Object.prototype.fn = this;
  obj.fn(...args);
  delete Object.prototype.fn;
};

// ✅ GOOD APPROACH - modifies only the target object
Function.prototype.myCall = function (obj = {}, ...args) {
  obj.fn = this;
  const result = obj.fn(...args);
  delete obj.fn;
  return result;
};

logThis.call(obj, 23, "Kanpur");
logThis.myCall(obj, 23, "Kanpur");
```

> [!warning] Important Avoid modifying `Object.prototype` as it makes the function available to all objects in memory, potentially causing unintended bugs. Instead, modify only the target object.

### Apply Polyfill

```javascript
let obj = {
  name: "Tarush",
};

function logThis(age, city) {
  console.log(this, age, city);
}

Function.prototype.myApply = function (obj = {}, args) {
  obj.fn = this;
  const result = obj.fn(...args);
  delete obj.fn;
  return result;
};

logThis.myApply(obj, [23, "Kanpur"]);
```

### Bind Polyfill

```javascript
let obj = {
  name: "Tarush",
};

function logThis(age, city, country) {
  console.log(this, age, city, country);
}

// Approach 1 - Direct implementation
Function.prototype.myBind = function (obj = {}, ...args) {
  obj.fn = this;
  return function () {
    obj.fn(...args);
    delete obj.fn;
  };
};

// Approach 2 - Using call (cleaner)
Function.prototype.myBind = function (obj = {}, ...args1) {
  const fn = this;
  return function (...args2) {
    fn.call(obj, ...args1, ...args2);
  };
};

const boundedFn = logThis.myBind(obj, 23, "Kanpur");
boundedFn("India"); // logs: obj, 23, "Kanpur", "India"
```

> [!tip] Partial Application Bind supports partial application - you can pass some arguments during binding and remaining arguments when calling the bound function.

---

## Key Differences Summary

|Method|Invocation|Arguments|Returns|
|---|---|---|---|
|**Call**|Immediate|Individual|Function result|
|**Apply**|Immediate|Array|Function result|
|**Bind**|Deferred|Individual|New function|

---

## Next topic: [[Callback Hell]]