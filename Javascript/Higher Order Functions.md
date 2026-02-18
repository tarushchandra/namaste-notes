## 📚 Definition

> [!abstract] What is a Higher-Order Function? A **Higher-Order Function (HOF)** is a function that either:
> 
> 1. **Takes one or more functions as arguments**, OR
> 2. **Returns a function as its result**, OR
> 3. **Both**
> 
> This is possible because JavaScript treats functions as **first-class citizens**.

---

## 🎯 Problem: Code Duplication

### ❌ Approach 1: Repetitive Code (Bad)

```javascript
let radii = [3, 1, 2, 4];

function calculateArea(radius) {
  return Math.PI * radius * radius;
}

function calculateDiameter(radius) {
  return 2 * radius;
}

// Problem: Repeating the same pattern!
let areas = [];
radii.map((radius) => areas.push(calculateArea(radius)));
console.log(areas);
// Output: [28.27, 3.14, 12.57, 50.27]

let diameters = [];
radii.map((radius) => diameters.push(calculateDiameter(radius)));
console.log(diameters);
// Output: [6, 2, 4, 8]
```

> [!warning] Issues with This Approach **Problems:**
> 
> - 🔄 **Code duplication** - Same mapping pattern repeated
> - 🐛 **Error-prone** - Easy to make mistakes (note: second map pushed to wrong array!)
> - 📝 **Verbose** - Too much boilerplate code
> - 🔧 **Hard to maintain** - Changes need to be made in multiple places
> - 💾 **Unnecessary variables** - Creating arrays manually

**What's Wrong:**

```javascript
// Typo in original code - pushed to 'areas' instead of 'diameters'!
radii.map((radius) => areas.push(calculateDiameter(radius)));
//                     ^^^^^ Should be 'diameters'
```

---

## 🔄 Evolution: Better Approaches

### ⚠️ Approach 2: Function Factory Pattern (Better, but Overkill)

```javascript
let radii = [3, 1, 2, 4];

function calculateCircleMetrics(radius) {
  return {
    calculateArea: () => Math.PI * radius * radius,
    calculateDiameter: () => 2 * radius,
  };
}

let areas = [];
radii.map((radius) => 
  areas.push(calculateCircleMetrics(radius).calculateArea())
);
console.log(areas);
// Output: [28.27, 3.14, 12.57, 50.27]
```

> [!note] Analysis **Improvements:**
> 
> - ✅ Encapsulates multiple calculations
> - ✅ Uses closures to remember radius
> 
> **Still Has Issues:**
> 
> - ❌ Still manually creating arrays
> - ❌ Overly complex for simple calculations
> - ❌ Creates unnecessary objects
> - ❌ Not leveraging map's return value

---

### ✅ Approach 3: Higher-Order Function (Best!)

```javascript
let radii = [3, 1, 2, 4];

function calculateCircleMetrics(radii, logic) {
  return radii.map((radius) => logic(radius));
}

// Calculate areas
console.log(
  calculateCircleMetrics(radii, (radius) => Math.PI * radius * radius)
);
// Output: [28.27, 3.14, 12.57, 50.27]

// Calculate diameters
console.log(
  calculateCircleMetrics(radii, (radius) => 2 * radius)
);
// Output: [6, 2, 4, 8]
```

> [!success] Why This is Best **Advantages:**
> 
> - ✅ **No code duplication** - Single reusable function
> - ✅ **Flexible** - Pass any calculation logic
> - ✅ **Concise** - Minimal code
> - ✅ **Functional** - Pure function approach
> - ✅ **Composable** - Easy to extend
> - ✅ **DRY Principle** - Don't Repeat Yourself

---

## 🔍 Breaking Down the Higher-Order Function

### Anatomy of the Solution

```javascript
function calculateCircleMetrics(radii, logic) {
  //                            ^^^^^  ^^^^^
  //                            Data   Function (HOF parameter)
  
  return radii.map((radius) => logic(radius));
  //           ^^^              ^^^^^
  //           Built-in HOF     Callback function
}
```

> [!info] Key Components
> 
> 1. **`radii`** - The data (array of numbers)
> 2. **`logic`** - The function parameter (makes this a HOF)
> 3. **`map()`** - Built-in HOF that applies logic to each element
> 4. **`logic(radius)`** - Callback execution for each element

---

## 🎯 How It Works: Step-by-Step

### Example: Calculating Areas

```javascript
calculateCircleMetrics(radii, (radius) => Math.PI * radius * radius)
```

**Execution Flow:**

```
Step 1: Function called with arguments
├─ radii: [3, 1, 2, 4]
└─ logic: (radius) => Math.PI * radius * radius

Step 2: radii.map() iterates over array
├─ Iteration 1: radius = 3
│   └─ logic(3) → 3.14 * 3 * 3 = 28.27
├─ Iteration 2: radius = 1
│   └─ logic(1) → 3.14 * 1 * 1 = 3.14
├─ Iteration 3: radius = 2
│   └─ logic(2) → 3.14 * 2 * 2 = 12.57
└─ Iteration 4: radius = 4
    └─ logic(4) → 3.14 * 4 * 4 = 50.27

Step 3: map() returns new array
└─ [28.27, 3.14, 12.57, 50.27]
```

---

## 💡 Benefits of Higher-Order Functions

### 1️⃣ Abstraction

> [!tip] Abstract the Common Pattern **Before (Concrete):**
> 
> ```javascript
> // Each calculation hardcoded
> let areas = radii.map(r => Math.PI * r * r);
> let diameters = radii.map(r => 2 * r);
> let circumferences = radii.map(r => 2 * Math.PI * r);
> ```
> 
> **After (Abstract):**
> 
> ```javascript
> // Pattern abstracted, logic injected
> let areas = calculateCircleMetrics(radii, r => Math.PI * r * r);
> let diameters = calculateCircleMetrics(radii, r => 2 * r);
> let circumferences = calculateCircleMetrics(radii, r => 2 * Math.PI * r);
> ```

**Benefits:**

- 🎯 Focus on **what** to compute, not **how**
- 📦 Reusable pattern
- 🧹 Cleaner code organization

---

### 2️⃣ Reusability

```javascript
// Same function, different logic!
const calculateArea = (radius) => Math.PI * radius * radius;
const calculateDiameter = (radius) => 2 * radius;
const calculateCircumference = (radius) => 2 * Math.PI * radius;
const calculateVolume = (radius) => (4/3) * Math.PI * radius ** 3;

// All use the same HOF
let areas = calculateCircleMetrics(radii, calculateArea);
let diameters = calculateCircleMetrics(radii, calculateDiameter);
let circumferences = calculateCircleMetrics(radii, calculateCircumference);
let volumes = calculateCircleMetrics(radii, calculateVolume);
```

> [!success] Single Function, Infinite Possibilities Write the HOF once, use it for ANY calculation!

---

### 3️⃣ Composability

```javascript
// Can be composed with other operations
const radii = [3, 1, 2, 4];

const areas = calculateCircleMetrics(radii, r => Math.PI * r * r)
  .filter(area => area > 10)      // Keep only large areas
  .map(area => area.toFixed(2));  // Format to 2 decimals

console.log(areas);
// Output: ['28.27', '12.57', '50.27']
```

> [!tip] Chaining Operations HOFs work beautifully with functional programming patterns like chaining.

---

### 4️⃣ Testability

```javascript
// Easy to test - pure function
function calculateCircleMetrics(radii, logic) {
  return radii.map((radius) => logic(radius));
}

// Test with different logic functions
const double = (x) => x * 2;
const square = (x) => x * x;

console.log(calculateCircleMetrics([1, 2, 3], double));
// Expected: [2, 4, 6] ✅

console.log(calculateCircleMetrics([1, 2, 3], square));
// Expected: [1, 4, 9] ✅
```

> [!success] Pure Functions
> 
> - No side effects
> - Same input → Same output
> - Easy to test and debug

---

## 🏗️ Common Higher-Order Functions

### Built-in Array HOFs

|Function|Purpose|Takes Function?|Returns Value|
|---|---|---|---|
|`map()`|Transform each element|✅|New array|
|`filter()`|Select elements|✅|New array|
|`reduce()`|Accumulate to single value|✅|Any value|
|`forEach()`|Iterate with side effects|✅|undefined|
|`find()`|Find first match|✅|Element or undefined|
|`findIndex()`|Find first match index|✅|Index or -1|
|`some()`|Test if any match|✅|Boolean|
|`every()`|Test if all match|✅|Boolean|
|`sort()`|Sort elements|✅|Sorted array|

### Examples of Built-in HOFs

```javascript
const numbers = [1, 2, 3, 4, 5];

// map() - Transform
numbers.map(x => x * 2);
// [2, 4, 6, 8, 10]

// filter() - Select
numbers.filter(x => x > 2);
// [3, 4, 5]

// reduce() - Accumulate
numbers.reduce((sum, x) => sum + x, 0);
// 15

// find() - First match
numbers.find(x => x > 3);
// 4

// some() - Any match?
numbers.some(x => x > 4);
// true

// every() - All match?
numbers.every(x => x > 0);
// true
```

---

## 🎨 Real-World Use Cases

### Use Case 1: Data Transformation Pipeline

```javascript
const users = [
  { name: 'Alice', age: 25, active: true },
  { name: 'Bob', age: 30, active: false },
  { name: 'Charlie', age: 35, active: true },
];

// HOF pipeline
const activeUserNames = users
  .filter(user => user.active)           // HOF: filter
  .map(user => user.name)                // HOF: map
  .map(name => name.toUpperCase());      // HOF: map

console.log(activeUserNames);
// ['ALICE', 'CHARLIE']
```

---

### Use Case 2: Custom HOF for API Calls

```javascript
function fetchWithRetry(url, maxRetries = 3) {
  // Returns a function (HOF)
  return async function(onSuccess, onError) {
    let attempts = 0;
    
    while (attempts < maxRetries) {
      try {
        const response = await fetch(url);
        const data = await response.json();
        onSuccess(data);  // Execute callback on success
        return;
      } catch (error) {
        attempts++;
        if (attempts >= maxRetries) {
          onError(error);  // Execute callback on error
        }
      }
    }
  };
}

// Usage
const getUser = fetchWithRetry('/api/user');

getUser(
  (data) => console.log('Success:', data),
  (error) => console.error('Failed:', error)
);
```

---

### Use Case 3: Event Handler Factory

```javascript
function createEventHandler(eventType) {
  // Returns a function (HOF)
  return function(element, callback) {
    element.addEventListener(eventType, (event) => {
      callback(event);
    });
  };
}

// Create specialized handlers
const onClick = createEventHandler('click');
const onHover = createEventHandler('mouseenter');
const onKeyPress = createEventHandler('keydown');

// Usage
const button = document.getElementById('myButton');

onClick(button, (e) => {
  console.log('Button clicked!');
});

onHover(button, (e) => {
  console.log('Mouse entered!');
});
```

---

### Use Case 4: Memoization (Performance Optimization)

```javascript
function memoize(fn) {
  const cache = new Map();
  
  // Returns a function (HOF)
  return function(...args) {
    const key = JSON.stringify(args);
    
    if (cache.has(key)) {
      console.log('Cache hit!');
      return cache.get(key);
    }
    
    console.log('Computing...');
    const result = fn(...args);  // Execute passed function
    cache.set(key, result);
    return result;
  };
}

// Usage
const expensiveCalculation = (n) => {
  // Simulate expensive operation
  let result = 0;
  for (let i = 0; i < n * 1000000; i++) {
    result += i;
  }
  return result;
};

const memoizedCalc = memoize(expensiveCalculation);

console.log(memoizedCalc(5));  // Computing... (slow)
console.log(memoizedCalc(5));  // Cache hit! (fast)
```

---

## 📊 Comparison: Imperative vs Functional

### Imperative Approach (How)

```javascript
const radii = [3, 1, 2, 4];
const areas = [];

// Focus on HOW to do it
for (let i = 0; i < radii.length; i++) {
  const radius = radii[i];
  const area = Math.PI * radius * radius;
  areas.push(area);
}

console.log(areas);
```

> [!warning] Imperative Issues
> 
> - ❌ Manual loop control
> - ❌ Mutable state (areas array modified)
> - ❌ More verbose
> - ❌ Focus on implementation details

### Functional Approach (What)

```javascript
const radii = [3, 1, 2, 4];

// Focus on WHAT to do
const areas = calculateCircleMetrics(
  radii, 
  (radius) => Math.PI * radius * radius
);

console.log(areas);
```

> [!success] Functional Benefits
> 
> - ✅ Declarative (says WHAT, not HOW)
> - ✅ Immutable (no state changes)
> - ✅ Concise and readable
> - ✅ Focus on business logic

---

## 🎓 Key Takeaways

> [!abstract] Summary

### What are Higher-Order Functions?

- 🎯 Functions that **take functions as parameters**
- 🎯 Functions that **return functions**
- 🎯 Enable **functional programming** patterns

### Why Use Higher-Order Functions?

- 🔄 **Eliminate code duplication**
- 🎨 **Abstract common patterns**
- ♻️ **Increase reusability**
- 🧩 **Enable composition**
- ✅ **Improve testability**
- 📖 **More readable code**

### Common HOFs in JavaScript:

- 📋 `map()` - Transform elements
- 🔍 `filter()` - Select elements
- 📉 `reduce()` - Accumulate values
- 🔄 `forEach()` - Iterate with side effects
- 🎯 `find()` / `findIndex()` - Locate elements
- ✅ `some()` / `every()` - Test conditions

### Real-World Applications:

- 📊 Data transformation pipelines
- 🔄 Event handlers
- 💾 Memoization
- 🌐 API utilities
- 🎨 UI component factories
- 🔧 Configuration builders

### Best Practices:

- ✅ Use HOFs to eliminate duplication
- ✅ Keep functions pure (no side effects)
- ✅ Make functions reusable and composable
- ✅ Prefer declarative over imperative
- ✅ Chain operations for clarity

### Remember:

> **Higher-Order Functions are the foundation of functional programming in JavaScript.**
> 
> They enable you to write more expressive, reusable, and maintainable code by treating functions as data.

---

## Next topic: [[Prototypal Inheritance]]