# JavaScript References - Deep Dive

> 📖 **Reference:** [JavaScript References by Dave Ceddia](https://daveceddia.com/javascript-references/)

## 📚 Table of Contents

- [[#What are References?]]
- [[#Reading & Writing Values]]
- [[#References in Different Data Types]]
- [[#Modifying Non-Primitive Types]]
- [[#Pure vs Impure Functions]]
- [[#Benefits of Pure Functions]]
- [[#Common Pure & Impure Functions]]
- [[#References in Real World]]

---

## What are References?

> 💡 **Key Insight:** References are everywhere in JavaScript but they're invisible!

### The Box Metaphor 📦

**What We're Taught:**

```
Variable = Box that stores value
```

**Reality:**

```
Variable = Pointer to a box (memory address)
Box (Memory Address) = Contains the actual value
```

### Understanding Variables & Memory

```mermaid
graph LR
    A[Variable: num] -->|Points to| B[Memory: 0x1234]
    B -->|Contains| C[Value: 42]
```

**Key Points:**

- 🎯 Variables don't store values, they **point** to memory addresses
- 📍 Memory addresses contain the actual values
- 🔗 Variables are just **references** (or pointers in C/C++)
- 📦 Once a value is stored at a memory address, **it cannot be changed**

### Variable Hoisting Example

```javascript
var A;
console.log(A); // undefined

// What happens in memory:
// A → [undefined] (default value at memory address)
```

**Process:**

1. Variable `A` is declared
2. Memory address is allocated
3. Default value `undefined` is stored
4. Variable `A` points to this memory address

### The Significance of Variables

> ⚠️ **Critical Concept:** Variables alone have no significance - they're just a medium to reach memory addresses!

**What Variables Actually Do:**

- ✅ Provide a way to reach specific memory addresses
- ✅ Enable reading/retrieving stored data
- ✅ Act as human-readable labels for memory locations
- ❌ Don't actually "store" anything themselves

---

## Reading & Writing Values

### Reading a Value from a Variable

**Definition:** Using a variable to retrieve data from the memory address it points to.

```javascript
let num = 42;
console.log(num); // Reading the value

// Memory view:
// num → [42]
// Reading: Follow pointer → Access memory → Get 42
```

### Writing a Value to a Variable

**Process Breakdown:**

```javascript
var A;        // Step 1
A = 5;        // Step 2
```

#### Step 1: Declaration

```
Line: var A;
Memory: Create address with default value

A → [undefined]
```

#### Step 2: Assignment

```
Line: A = 5;
Actions:
1. Create NEW memory address
2. Store 5 in new address
3. Point A to new address

BEFORE: A → [undefined]
AFTER:  A → [5]
        [undefined] ← (garbage collected)
```

### The Critical Rule 🚨

> ⚠️ **Important:** Values are NEVER replaced in memory addresses. New addresses are created instead!

```javascript
let x = 10;
// Memory: x → [10] at address 0x1000

x = 20;
// Memory: x → [20] at address 0x2000
//         [10] at address 0x1000 ← (marked for garbage collection)
```

### Garbage Collection Process

```mermaid
graph TD
    A[Variable Assignment] -->|Creates| B[New Memory Address]
    B -->|Variable Points| C[New Address]
    C -->|Old Address| D[No References]
    D -->|Triggers| E[Garbage Collector]
    E -->|Frees| F[Memory Cleanup]
```

**Example:**

```javascript
let value = "hello";
// value → ["hello"] at 0x1000

value = "world";
// value → ["world"] at 0x2000
// [hello] at 0x1000 ← No longer referenced

// Garbage Collector:
// 1. Scans for unreferenced memory
// 2. Finds 0x1000 (no variable points to it)
// 3. Deletes memory address
// 4. Frees resources
```

### Universal Principle

> 💡 **Key Point:** Reading/Writing works **identically** for ALL data types!

**Applies to:**

- ✅ **Primitives:** number, boolean, string, undefined, null, symbol
- ✅ **Non-Primitives:** object, array, Map, Set, Function

```javascript
// Array example
let arr1 = [1, 2, 3];
let arr2 = arr1;

// Memory:
// arr1 → [1, 2, 3] ← arr2
// Both point to SAME memory address!
```

---

## References in Different Data Types

### The Core Truth

> 🎯 **Referencing works EXACTLY THE SAME for primitives and non-primitives!**

**The ONLY difference:**

- **Primitives:** Immutable (cannot change the value itself)
- **Non-Primitives:** Mutable (can change internal data)

---

## Primitive Data Types (Immutable) 🔒

### Example: String Assignment

```javascript
let test = "hello";
fn(test);

function fn(word) {
  word = "world";
}
```

### Execution Context Analysis

#### Step 1: Global Context

```
test → ["hello"] at 0x1000
```

#### Step 2: Function Call (Memory Allocation)

```
Global Context:    test → ["hello"] at 0x1000
Function Context:  word → ["hello"] at 0x1000 (same!)
```

**Memory View:**

```
test → ["hello"] ← word
       0x1000
```

#### Step 3: Function Execution

```javascript
word = "world"; // Inside function
```

**What Happens:**

1. New memory address created: 0x2000
2. "world" stored at 0x2000
3. `word` now points to 0x2000

**Memory View:**

```
Global:   test → ["hello"] at 0x1000
Function: word → ["world"] at 0x2000
```

#### Step 4: Function Completes

```
1. Function context popped from call stack
2. Variable 'word' cleaned up
3. Memory at 0x2000 garbage collected
4. Only 'test' remains in global context

Final: test → ["hello"]
```

### Key Insight: Separate Execution Contexts

```mermaid
graph TD
    A[Global Context] -->|Contains| B[test variable]
    C[Function Context] -->|Contains| D[word variable]
    B -->|Points to| E["hello" at 0x1000]
    D -->|Initially points to| E
    D -->|After assignment| F["world" at 0x2000]
    
    style C fill:#f9f,stroke:#333
    style F fill:#ff9,stroke:#333
```

---

## Non-Primitive Data Types (Mutable) 🔓

### Example 1: Object Reassignment

```javascript
let test = {name: "hello"};
fn(test);

function fn(word) {
  word = {name: "world"};
}
```

### Execution Breakdown

#### Initial State

```javascript
test → [{name: "hello"}] at 0x1000
```

#### Function Call

```javascript
// Both variables point to SAME object
test → [{name: "hello"}] ← word
       0x1000
```

#### Inside Function

```javascript
word = {name: "world"}; // Creates NEW object!
```

**Memory Changes:**

```
test → {name: "hello"} at 0x1000
word → {name: "world"} at 0x2000

Note: Two DIFFERENT objects at DIFFERENT addresses!
```

#### After Function Execution

```javascript
// Function context cleaned
// word variable removed
// Memory at 0x2000 garbage collected

Final: test → {name: "hello"}
```

### The Critical Difference

```javascript
// These are DIFFERENT objects
let obj1 = {name: "hello"}; // at 0x1000
let obj2 = {name: "hello"}; // at 0x2000

console.log(obj1 === obj2); // false (different addresses!)
```

---

## The Fundamental Rule 📜

> ⚠️ **CRITICAL:** Once a value is stored at a memory address, it **CANNOT be changed**!

**This applies to:**

- ✅ Primitive types (numbers, strings)
- ✅ Non-primitive types (objects, arrays)

### The Key Difference

#### Primitives: Fundamental Values

```javascript
let num = 5;
// num → [5] (fundamental value, cannot be changed)

// To "change" it:
num = 10;
// num → [10] (NEW memory address, not changed!)
```

#### Non-Primitives: Wrappers

```javascript
let obj = {count: 5};
// obj → [{count: 5}] (wrapper containing data)

// Can change CONTENTS of wrapper:
obj.count = 10;
// obj → [{count: 10}] (wrapper at SAME address)
//        └─ count → [10] (property at NEW address)
```

### Visualization

```mermaid
graph TD
    A[Primitive Variable] -->|Points to| B[Memory Address]
    B -->|Contains| C[Fundamental Value]
    C -.->|Cannot Change| C
    
    D[Object Variable] -->|Points to| E[Memory Address]
    E -->|Contains| F[Wrapper/Object]
    F -->|Contains| G[Properties]
    G -->|Point to| H[Values at Other Addresses]
    H -.->|Can Update References| I[New Addresses]
    
    style C fill:#f99
    style F fill:#9f9
```

---

## Modifying Non-Primitive Content

### Example: Object Property Update

```javascript
let book = {
  title: "Tiny Habits",
  author: "BJ Fogg",
  isCheckedOut: false
};

book.isCheckedOut = true;
```

### Reference Structure

```javascript
// Initial state
book → [
  {
    title → ["Tiny Habits"] at 0x2001
    author → ["BJ Fogg"] at 0x2002
    isCheckedOut → [false] at 0x2003
  }
] at 0x1000
```

### Step-by-Step Update Process

#### Step 1: Create New Value

```
New memory address: 0x3000
Store: true
```

#### Step 2: Access Through Variable

```javascript
book.isCheckedOut
// 1. Use 'book' to reach object at 0x1000
// 2. Access 'isCheckedOut' property
// 3. Find it currently points to 0x2003
```

#### Step 3: Update Reference

```
isCheckedOut: [false] at 0x2003  ← Old reference broken
isCheckedOut: [true] at 0x3000   ← New reference created
```

#### Step 4: Garbage Collection

```
Memory at 0x2003 (false) no longer referenced
→ Garbage collector cleans it up
```

### Final State

```javascript
book → [
  {
    title → ["Tiny Habits"] at 0x2001
    author → ["BJ Fogg"] at 0x2002
    isCheckedOut → [true] at 0x3000  // Changed!
  }
] at 0x1000
```

### Key Insight

> 💡 **Everything works through references!** Properties are variables that point to memory addresses.

---

## Example 2: Mutating Object Through Function

```javascript
let test = {name: "hello"};
fn(test);

function fn(word) {
  word.name = "world";
}
```

### Execution Flow

#### Initial

```
test → [{name: "hello"}] at 0x1000
        └─ name → ["hello"] at 0x2000
```

#### Function Call

```
test → [{name: "hello"}] ← word
       0x1000
Both point to SAME object!
```

#### Inside Function

```javascript
word.name = "world";
```

**What Happens:**

1. Access object through `word` variable
2. Access `name` property
3. Create new memory address with "world"
4. Update `name` reference

```
Object at 0x1000:
  name: ["hello"] at 0x2000  ← Old (to be GC'd)
  name: ["world"] at 0x3000  ← New
```

#### After Function

```
// word variable cleaned up
// But object was mutated!

test → [{name: "world"}] at 0x1000
        └─ name → ["world"] at 0x3000
```

### The Power of Shared References

```mermaid
graph LR
    A[test variable] -->|Points to| B[Object at 0x1000]
    C[word variable] -->|Points to| B
    B -->|Contains| D[name property]
    D -->|Can be changed by| E[Either variable!]
```

---

## Example 3: Object Identity

```javascript
let a = 5;
let b = 5;
let c = {};
let d = {};
```

### Memory Layout

```javascript
// Primitives: Same value → Same address
a → [5] ← b
    0x1000

// Objects: Always different addresses
c → [{}] at 0x2000
d → [{}] at 0x3000
```

### Why Objects are Different

```javascript
console.log(a === b);  // true  (same memory address)
console.log(c === d);  // false (different addresses)
```

**Reason:**

- **Primitives:** Same fundamental value = Same memory location
- **Objects:** Each is a unique container that CAN hold different data
    - Even if empty now, they're independent containers
    - Each has potential to hold different data
    - Therefore, unique memory addresses

### Visualization

```
Primitives:
a → [5] ← b     // Shared address (immutable value)

Objects:
c → [{}]        // Unique address (mutable container)
d → [{}]        // Unique address (mutable container)
    ↓
Can diverge:
c → [{x: 1}]
d → [{y: 2}]
```

---

## Pure vs Impure Functions

> 📖 **Reference:** [Pure vs Impure Functions](https://dev.to/sanspanic/pure-vs-impure-functions-50aj)

### Rules for Pure Functions

A function is **pure** if it follows both rules:

#### Rule 1: Predictability 🎯

**Same inputs → Same outputs (always!)**

```javascript
// ✅ Pure - Predictable
function add(a, b) {
  return a + b;
}

add(2, 3); // 5
add(2, 3); // 5 (always the same!)
```

#### Rule 2: No Side Effects 🚫

**Must NOT perform operations unrelated to computing output:**

|Side Effect|Description|
|---|---|
|🌍 Modifying global variables|Changing state outside function scope|
|📝 Modifying parameters|Mutating input arguments|
|🌐 HTTP requests|API calls, network operations|
|🎨 DOM manipulation|Changing HTML/CSS|
|📁 File operations|Reading/writing files|
|🖨️ Console logging|Even `console.log()` is a side effect!|
|💾 Database operations|Reading/writing to DB|
|🎲 Random numbers|Using `Math.random()`|
|⏰ Current time|Using `Date.now()`|

### Pure Functions Chain Rule

> ⚠️ **Critical:** Pure functions should only call other pure functions!

**Purity is Transitive:**

```javascript
// ✅ Pure function calling pure function
function double(x) {
  return multiply(x, 2); // multiply must also be pure!
}

function multiply(a, b) {
  return a * b; // Pure!
}
```

```javascript
// ❌ Pure function calling impure function = Whole chain becomes impure!
function processUser(user) {
  const validated = validateUser(user); // Pure
  saveToDatabase(validated);            // Impure! (side effect)
  return validated;
}
// The entire function is now IMPURE
```

### Example: Breaking the Chain

```mermaid
graph LR
    A[Client] -->|Request| B[Pure Function]
    B -->|Calls| C[Pure Function]
    C -->|Calls| D[Impure Function]
    D -->|Side Effect| E[Mutates Server State]
    
    style D fill:#f99
    style E fill:#f66
```

**Problem:**

- Client thinks it's calling a pure function
- Deep in the chain, impure function triggers side effects
- Server state gets mutated unexpectedly
- System becomes unpredictable

---

## Benefits of Pure Functions

### 1. Easy to Test ✅

```javascript
// Pure function - Simple to test
function calculateTotal(price, tax) {
  return price + (price * tax);
}

// Test
expect(calculateTotal(100, 0.1)).toBe(110); // Always passes!
```

```javascript
// Impure function - Hard to test
function calculateTotal(price) {
  const tax = fetchTaxRate(); // External call!
  return price + (price * tax);
}

// Test requires mocking, setup, etc.
```

### 2. Easier to Reason About 🧠

```javascript
// Pure - Obvious what it does
function getDiscount(price, percentage) {
  return price * (percentage / 100);
}

// Impure - What else does it do?
function getDiscount(price, percentage) {
  logPricing(price);              // Logs to server
  updateAnalytics(percentage);     // Tracks usage
  return price * (percentage / 100);
}
```

**Cognitive Load:**

- Pure: Only think about inputs → output
- Impure: Think about all side effects across the app

### 3. Memoization Possible ⚡

**What is Memoization?** Caching function results for given inputs.

```javascript
// Memoized pure function
const memoizedAdd = memoize((a, b) => {
  console.log('Computing...');
  return a + b;
});

memoizedAdd(2, 3); // "Computing..." → 5
memoizedAdd(2, 3); // (uses cache) → 5  ⚡
memoizedAdd(2, 3); // (uses cache) → 5  ⚡
```

**Why it works:**

- Pure function: Same inputs = Same output
- Can safely cache results
- Massive performance gains for expensive operations

**Cannot memoize impure functions:**

```javascript
// Cannot memoize - might return different results
function getCurrentPrice(productId) {
  return fetchPriceFromAPI(productId); // Different every time!
}
```

### 4. Foundation of Functional Programming 📚

Pure functions enable:

- Function composition
- Parallel execution (no shared state)
- Lazy evaluation
- Time-travel debugging (Redux)

### 5. Required by Popular Libraries

|Library|Requirement|
|---|---|
|**React**|Components should be pure functions|
|**Redux**|Reducers must be pure functions|
|**RxJS**|Operators expect pure functions|
|**Ramda**|Functional library built on pure functions|

---

## Common Pure & Impure Functions

### ❌ Impure Functions (Avoid in Redux/React)

|Function|Why Impure|Alternative|
|---|---|---|
|`Math.random()`|Different output each call|Pass random value as parameter|
|`Date.now()`|Current time changes|Pass timestamp as parameter|
|`arr.splice()`|Mutates original array|Use `slice()`|
|`arr.push()`|Mutates original array|Use `concat()` or spread `[...arr, item]`|
|`arr.sort()`|Mutates original array|Copy first: `[...arr].sort()`|
|`arr.reverse()`|Mutates original array|Copy first: `[...arr].reverse()`|
|`console.log()`|I/O side effect|Remove in production or use logger|

### ✅ Pure Functions (Safe to Use)

|Function|Why Pure|Use Case|
|---|---|---|
|`arr.map()`|Returns new array|Transform data|
|`arr.filter()`|Returns new array|Filter data|
|`arr.reduce()`|Returns new value|Aggregate data|
|`arr.forEach()`|Iterates without mutation|Apply function to each|
|`arr.every()`|Returns boolean|Check all elements|
|`arr.some()`|Returns boolean|Check any element|
|`arr.concat()`|Returns new array|Merge arrays|
|`arr.slice()`|Returns new array|Extract portion|
|`Math.floor()`|Deterministic|Round down|
|`Math.ceil()`|Deterministic|Round up|
|`str.toLowerCase()`|Returns new string|Transform text|
|`str.toUpperCase()`|Returns new string|Transform text|
|`... (spread)`|Creates copy|Clone arrays/objects|

### Impure Examples

```javascript
// ❌ Mutates array
const numbers = [3, 1, 2];
numbers.sort(); // numbers is now [1, 2, 3]

// ✅ Pure alternative
const numbers = [3, 1, 2];
const sorted = [...numbers].sort(); // numbers unchanged
```

```javascript
// ❌ Different output each time
function generateId() {
  return Math.random().toString(36);
}

// ✅ Pure alternative
function generateId(seed) {
  return hash(seed).toString(36);
}
```

### Pure Examples

```javascript
// ✅ Pure transformation
const numbers = [1, 2, 3];
const doubled = numbers.map(n => n * 2);
// numbers: [1, 2, 3] (unchanged)
// doubled: [2, 4, 6] (new array)

// ✅ Pure filtering
const numbers = [1, 2, 3, 4];
const evens = numbers.filter(n => n % 2 === 0);
// numbers: [1, 2, 3, 4] (unchanged)
// evens: [2, 4] (new array)

// ✅ Pure reduction
const numbers = [1, 2, 3, 4];
const sum = numbers.reduce((acc, n) => acc + n, 0);
// numbers: [1, 2, 3, 4] (unchanged)
// sum: 10 (new value)
```

---

## References in Real World

> 📖 **Reference:** [JavaScript References by Dave Ceddia](https://daveceddia.com/javascript-references/)

### Key Scenarios

#### 1. Passing Objects to Functions

```javascript
function updateUser(user) {
  // user points to same object as caller
  user.name = "New Name"; // Mutates original!
}

const myUser = { name: "John" };
updateUser(myUser);
console.log(myUser.name); // "New Name" - Changed!
```

#### 2. Array Mutations

```javascript
const original = [1, 2, 3];
const reference = original;

reference.push(4);
console.log(original); // [1, 2, 3, 4] - Modified!
```

#### 3. React State Updates

```javascript
// ❌ BAD - Mutates state
this.state.user.name = "Jane";
this.setState({ user: this.state.user }); // Same reference!

// ✅ GOOD - New reference
this.setState({
  user: {
    ...this.state.user,
    name: "Jane"
  }
});
```

#### 4. Redux Reducers

```javascript
// ❌ BAD - Mutates state
function reducer(state, action) {
  state.count += 1; // Mutation!
  return state;     // Same reference!
}

// ✅ GOOD - New object
function reducer(state, action) {
  return {
    ...state,
    count: state.count + 1
  };
}
```

---

## 🎯 Key Takeaways

### Core Concepts

- 📍 Variables are **pointers** to memory addresses, not containers
- 💾 Values at memory addresses are **immutable** (cannot change)
- 🔄 Updates create **new memory addresses**
- 🗑️ Garbage collector cleans **unreferenced memory**

### Data Types

- 🔒 **Primitives:** Immutable fundamental values
- 🔓 **Non-Primitives:** Mutable containers with properties
- 🎯 **Both** use references identically
- 📦 **Objects** are always at unique memory addresses

### Pure Functions

- ✅ Predictable: Same input → Same output
- ✅ No side effects: Don't modify external state
- ✅ Transitive: Pure functions call pure functions
- ⚡ Benefits: Testable, memoizable, reasonabl e

### Best Practices

- 📝 Never mutate function parameters
- 🎨 Use pure functions in React components
- 🔄 Use pure functions in Redux reducers
- 🛠️ Prefer `map`, `filter`, `reduce` over `push`, `splice`
- 📋 Use spread operator `...` for copies

---

## 📚 Further Reading

### Essential Resources

- [JavaScript References by Dave Ceddia](https://daveceddia.com/javascript-references/)
- [Pure vs Impure Functions](https://dev.to/sanspanic/pure-vs-impure-functions-50aj)
- [MDN: Memory Management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management)
