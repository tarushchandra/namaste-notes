# JavaScript Execution Context

#javascript #execution-context #fundamentals

## Overview

Everything in JavaScript executes inside a **Global Execution Context (GEC)**. This includes all functions, variables, and code statements.

## Two Phases of Execution

The Global Execution Context operates in two distinct phases:

1. **Memory Allocation Phase** - Allocates memory for variables and functions
2. **Code Execution Phase** - Executes code line by line (thread of execution)

---

## Example Code

```javascript
var n = 2;

function square(num) {
  var ans = num * num;
  return ans;
}

var square2 = square(n);
var square4 = square(4);

console.log(square2);
console.log(square4);
```

---

## Step-by-Step Execution

### Phase 1: Memory Allocation

Before any code runs, JS Engine allocates memory:

|Identifier|Initial Value|
|---|---|
|`n`|`undefined`|
|`square2`|`undefined`|
|`square4`|`undefined`|
|`square`|`{...}` (function reference)|

> [!note] Key Point
> 
> - Variables declared with `var` are initialized as `undefined`
> - Functions are stored with their complete reference
> - These are attached to the global/window object

### Phase 2: Code Execution (Line by Line)

#### Step 1: Variable Assignment

```javascript
n = 2  // n now holds the value 2
```

#### Step 2: First Function Call - `square(n)`

**New Execution Context Created** ⚡

##### Memory Allocation Phase

|Identifier|Initial Value|
|---|---|
|`num`|`undefined`|
|`ans`|`undefined`|

##### Code Execution Phase

```
num = 2
ans = num * num = 4
return 4
```

**Result:** `square2 = 4`

> [!success] Execution Context Removed After the function returns, its execution context is popped from the call stack

#### Step 3: Second Function Call - `square(4)`

Same process repeats:

- New execution context created
- Memory allocated for `num` and `ans`
- Execution: `num = 4`, `ans = 16`
- Returns `16`

**Result:** `square4 = 16`

#### Step 4: Console Output

```javascript
console.log(square2); // Output: 4
console.log(square4); // Output: 16
```

---

## Call Stack Visualization

```
┌─────────────────────┐
│  square(4)          │  ← Created, executed, removed
├─────────────────────┤
│  square(n)          │  ← Created, executed, removed
├─────────────────────┤
│  Global EC          │  ← Created at start, removed at end
└─────────────────────┘
```

---

## Key Takeaways

- [x] Every JavaScript program creates a Global Execution Context
- [x] Each function call creates its own Execution Context
- [x] Execution happens in two phases: Memory → Execution
- [x] Variables get `undefined` initially, functions get full reference
- [x] Call stack manages execution contexts (LIFO - Last In, First Out)

---
## Next Topic: [[Hoisting]]


