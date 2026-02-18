## 📚 The Big Three: Array Methods

> [!abstract] Higher-Order Functions `map()`, `filter()`, and `reduce()` are the three most powerful array methods in JavaScript. They enable functional programming patterns and are the foundation of data transformation.

|Method|Purpose|Returns|Mutates Original?|
|---|---|---|---|
|`map()`|Transform each element|New array (same length)|❌ No|
|`filter()`|Select elements|New array (≤ length)|❌ No|
|`reduce()`|Accumulate to single value|Any value|❌ No|

---

## 🗺️ map() - Transform Elements

> [!info] Definition **`map()`** creates a new array by transforming each element using a callback function.
> 
> **Syntax:** `array.map((element, index, array) => { /* return transformed value */ })`

### Example 1: Double Numbers

```javascript
const arr = [5, 1, 3, 2, 6];

const double = arr.map((x) => x * 2);
console.log(double);
// Output: [10, 2, 6, 4, 12]
```

> [!success] What Happened
> 
> - Original: `[5, 1, 3, 2, 6]`
> - Transform: Each element × 2
> - Result: `[10, 2, 6, 4, 12]`
> - Length: Same (5 elements)

---

### Example 2: Convert to Binary

```javascript
const arr = [5, 1, 3, 2, 6];

const binary = arr.map((x) => x.toString(2));
console.log(binary);
// Output: ['101', '1', '11', '10', '110']
```

> [!tip] Transformation Types `map()` can transform to ANY type:
> 
> - Number → Number: `x => x * 2`
> - Number → String: `x => x.toString(2)`
> - Object → String: `obj => obj.name`
> - Any → Any: Complete flexibility!

---

### map() Characteristics

|Feature|Description|
|---|---|
|**Output length**|Always same as input|
|**Return value**|Required in callback|
|**Use case**|1-to-1 transformations|
|**Original array**|Unchanged|

---

## 🔍 filter() - Select Elements

> [!info] Definition **`filter()`** creates a new array with elements that pass a test (predicate function).
> 
> **Syntax:** `array.filter((element, index, array) => { /* return true/false */ })`

### Example: Get Even Numbers

```javascript
const arr = [5, 1, 3, 2, 6];

const evenNumbers = arr.filter((x) => x % 2 === 0);
console.log(evenNumbers);
// Output: [2, 6]
```

> [!success] What Happened
> 
> - Original: `[5, 1, 3, 2, 6]`
> - Test: `x % 2 === 0` (is even?)
> - Results:
>     - 5 → false ❌
>     - 1 → false ❌
>     - 3 → false ❌
>     - 2 → true ✅
>     - 6 → true ✅
> - Result: `[2, 6]`

---

### filter() Characteristics

|Feature|Description|
|---|---|
|**Output length**|≤ input length (can be 0)|
|**Callback return**|Boolean (true/false)|
|**Use case**|Selecting/filtering data|
|**Original array**|Unchanged|

---

## 📉 reduce() - Accumulate to Single Value

> [!info] Definition **`reduce()`** executes a reducer function on each element, resulting in a single output value.
> 
> **Syntax:** `array.reduce((accumulator, current, index, array) => { /* return new accumulator */ }, initialValue)`

### Example 1: Sum of Array

```javascript
const arr = [5, 1, 3, 2, 6];

const sum = arr.reduce((acc, curr) => {
  acc = acc + curr;
  return acc;
}, 0);

console.log(sum);
// Output: 17
```

> [!success] Step-by-Step Execution
> 
> |Iteration|acc|curr|Operation|New acc|
> |---|---|---|---|---|
> |Initial|0|-|-|0|
> |1|0|5|0 + 5|5|
> |2|5|1|5 + 1|6|
> |3|6|3|6 + 3|9|
> |4|9|2|9 + 2|11|
> |5|11|6|11 + 6|**17**|

---

### Example 2: Find Maximum

```javascript
const arr = [5, 1, 3, 2, 6];

const maxNumber = arr.reduce((max, curr) => {
  if (curr > max) {
    max = curr;
  }
  return max;
}, Number.MIN_VALUE);

console.log(maxNumber);
// Output: 6
```

> [!tip] Initial Value Matters
> 
> - `Number.MIN_VALUE` ensures any number will be larger
> - Could also use `arr[0]` or `-Infinity`
> - Or start with `0` if you know values are positive

**Execution:**

|Iteration|max|curr|Operation|New max|
|---|---|---|---|---|
|Initial|-Infinity|-|-|-Infinity|
|1|-Infinity|5|5 > -Infinity|5|
|2|5|1|1 > 5? No|5|
|3|5|3|3 > 5? No|5|
|4|5|2|2 > 5? No|5|
|5|5|6|6 > 5? Yes|**6**|

---

### reduce() Characteristics

|Feature|Description|
|---|---|
|**Output**|Single value (can be any type)|
|**Accumulator**|Carries state through iterations|
|**Initial value**|Optional but recommended|
|**Flexibility**|Most powerful of the three|

---

## 🎯 Real-World Examples

### Working with Objects

```javascript
const users = [
  { firstName: "Tarush", lastName: "Chandra", age: 23 },
  { firstName: "John", lastName: "Doe", age: 29 },
  { firstName: "Jane", lastName: "Doe", age: 23 },
  { firstName: "Elon", lastName: "Musk", age: 53 },
];
```

---

### Example 1: Get Full Names with map()

```javascript
const fullNames = users.map((user) => `${user.firstName} ${user.lastName}`);
console.log(fullNames);
// Output: ['Tarush Chandra', 'John Doe', 'Jane Doe', 'Elon Musk']
```

> [!success] Why map()?
> 
> - ✅ 1-to-1 transformation (4 users → 4 names)
> - ✅ Same length in/out
> - ✅ Perfect use case for `map()`

---

### Example 2: Get Full Names with reduce()

```javascript
const fullNames = users.reduce((acc, curr) => {
  acc.push(`${curr.firstName} ${curr.lastName}`);
  return acc;
}, []);

console.log(fullNames);
// Output: ['Tarush Chandra', 'John Doe', 'Jane Doe', 'Elon Musk']
```

> [!note] Why This Works **`reduce()` can do ANYTHING `map()` can do!**
> 
> - Start with empty array `[]`
> - Push transformed values
> - Return array
> 
> **But:** `map()` is clearer for this use case

---

### Example 3: Count Users by Age (Map Version)

```javascript
const numberOfUsers = users.reduce((map, user) => {
  if (!map.has(user.age)) {
    map.set(user.age, 1);
  } else {
    map.set(user.age, map.get(user.age) + 1);
  }
  return map;
}, new Map());

console.log(numberOfUsers);
// Output: Map(3) { 23 => 2, 29 => 1, 53 => 1 }
```

> [!success] Using Map for Grouping **Benefits of Map:**
> 
> - ✅ Better performance for lookups
> - ✅ Keys can be any type
> - ✅ Built-in size property
> - ✅ Maintains insertion order

**Step-by-Step:**

```
Initial: Map {}

Iteration 1 (Tarush, age 23):
  → Has 23? No
  → Set 23 -> 1
  → Map { 23 => 1 }

Iteration 2 (John, age 29):
  → Has 29? No
  → Set 29 -> 1
  → Map { 23 => 1, 29 => 1 }

Iteration 3 (Jane, age 23):
  → Has 23? Yes (value: 1)
  → Set 23 -> 2
  → Map { 23 => 2, 29 => 1 }

Iteration 4 (Elon, age 53):
  → Has 53? No
  → Set 53 -> 1
  → Map { 23 => 2, 29 => 1, 53 => 1 }
```

---

### Example 4: Count Users by Age (Object Version)

```javascript
const numberOfUsers = users.reduce((acc, curr) => {
  if (!acc[curr.age]) {
    acc[curr.age] = 1;
  } else {
    acc[curr.age] = acc[curr.age] + 1;
  }
  return acc;
}, {});

console.log(numberOfUsers);
// Output: { '23': 2, '29': 1, '53': 1 }
```

> [!tip] Object vs Map
> 
> |Feature|Object|Map|
> |---|---|---|
> |**Syntax**|`obj[key]`|`map.get(key)`|
> |**Check exists**|`obj[key]`|`map.has(key)`|

| **Set value** | `obj[key] = val` | `map.set(key, val)` |

> | **Keys** | Strings/Symbols | Any type | | **Performance** | Good | Better | | **Iteration** | `Object.keys()` | `map.forEach()` |

---

### Example 5: Method Chaining

```javascript
const usersLessThan30 = users
  .filter((user) => user.age < 30)
  .map((user) => user.firstName);

console.log(usersLessThan30);
// Output: ['Tarush', 'John', 'Jane']
```

> [!success] The Power of Chaining **Step-by-step:**
> 
> **Step 1: filter()** (Select users < 30)
> 
> ```
> [
>   { firstName: "Tarush", lastName: "Chandra", age: 23 },
>   { firstName: "John", lastName: "Doe", age: 29 },
>   { firstName: "Jane", lastName: "Doe", age: 23 }
> ]
> ```
> 
> **Step 2: map()** (Extract first names)
> 
> ```
> ['Tarush', 'John', 'Jane']
> ```

**Benefits:**

- ✅ Readable (reads like English)
- ✅ Composable (can add more methods)
- ✅ No intermediate variables
- ✅ Functional programming style

---

## 🔧 Polyfills: Building from Scratch

> [!abstract] What is a Polyfill? A **polyfill** is a piece of code that implements a feature on web browsers that don't support it natively.
> 
> Building polyfills helps understand how methods work internally!

---

### Polyfill 1: map()

```javascript
const arr = [1, 2, 3];

Array.prototype.myMap = function (cb) {
  let output = [];
  for (let i = 0; i < this.length; i++) {
    output.push(cb(this[i]));
  }
  return output;
};

const output = arr.myMap((x) => x * 2);
console.log(output);
// Output: [2, 4, 6]
```

> [!info] How It Works **Key Components:**
> 
> 1. **`Array.prototype.myMap`** - Adds method to all arrays
> 2. **`this`** - Refers to the array calling the method
> 3. **`cb`** - Callback function parameter
> 4. **Loop** - Iterate through array
> 5. **`cb(this[i])`** - Transform each element
> 6. **`output.push()`** - Collect results
> 7. **Return new array** - Don't modify original

**Step-by-step for `[1, 2, 3].myMap(x => x * 2)`:**

```
Initialize: output = []

i = 0:
  → this[0] = 1
  → cb(1) = 1 * 2 = 2
  → output.push(2)
  → output = [2]

i = 1:
  → this[1] = 2
  → cb(2) = 2 * 2 = 4
  → output.push(4)
  → output = [2, 4]

i = 2:
  → this[2] = 3
  → cb(3) = 3 * 2 = 6
  → output.push(6)
  → output = [2, 4, 6]

Return: [2, 4, 6]
```

---

### Polyfill 2: filter()

```javascript
const arr = [12, 23, 32, 84, 59, 43];

Array.prototype.myFilter = function (cb) {
  let output = [];
  for (let i = 0; i < this.length; i++) {
    if (cb(this[i])) {
      output.push(this[i]);
    }
  }
  return output;
};

const output = arr.myFilter((x) => x > 50);
console.log(output);
// Output: [84, 59]
```

> [!info] How It Works **Key Components:**
> 
> 1. **`Array.prototype.myFilter`** - Adds method to all arrays
> 2. **`cb(this[i])`** - Test each element (returns boolean)
> 3. **`if` condition** - Only push if test passes
> 4. **Output length** - Can be less than input

**Step-by-step for `arr.myFilter(x => x > 50)`:**

```
Initialize: output = []

i = 0: this[0] = 12
  → cb(12) = 12 > 50 = false ❌
  → Don't push
  → output = []

i = 1: this[1] = 23
  → cb(23) = 23 > 50 = false ❌
  → Don't push
  → output = []

i = 2: this[2] = 32
  → cb(32) = 32 > 50 = false ❌
  → Don't push
  → output = []

i = 3: this[3] = 84
  → cb(84) = 84 > 50 = true ✅
  → Push 84
  → output = [84]

i = 4: this[4] = 59
  → cb(59) = 59 > 50 = true ✅
  → Push 59
  → output = [84, 59]

i = 5: this[5] = 43
  → cb(43) = 43 > 50 = false ❌
  → Don't push
  → output = [84, 59]

Return: [84, 59]
```

---

### Polyfill 3: reduce()

```javascript
const arr = [1, 2, 3, 4, 5];

Array.prototype.myReduce = function (cb, initialValue) {
  let acc = initialValue;
  for (let i = 0; i < this.length; i++) {
    acc = acc !== undefined ? cb(acc, this[i]) : this[i];
  }
  return acc;
};

const output = arr.myReduce((acc, curr) => {
  acc = acc + curr;
  return acc;
}, 0);

console.log(output);
// Output: 15
```

> [!info] How It Works **Key Components:**
> 
> 1. **`initialValue`** - Starting accumulator value
> 2. **`acc !== undefined`** - Check if accumulator is set
> 3. **`cb(acc, this[i])`** - Combine accumulator with current
> 4. **Update `acc`** - Carry state through iterations
> 5. **Return final `acc`** - The reduced value

**Step-by-step for `arr.myReduce((acc, curr) => acc + curr, 0)`:**

```
Initialize: acc = 0 (initialValue)

i = 0:
  → acc = 0 (defined)
  → acc = cb(0, 1) = 0 + 1 = 1

i = 1:
  → acc = 1
  → acc = cb(1, 2) = 1 + 2 = 3

i = 2:
  → acc = 3
  → acc = cb(3, 3) = 3 + 3 = 6

i = 3:
  → acc = 6
  → acc = cb(6, 4) = 6 + 4 = 10

i = 4:
  → acc = 10
  → acc = cb(10, 5) = 10 + 5 = 15

Return: 15
```

> [!warning] Edge Case Handling
> 
> ```javascript
> acc = acc !== undefined ? cb(acc, this[i]) : this[i];
> ```
> 
> **What this does:**
> 
> - If `acc` is `undefined` (no initial value), use first element
> - Otherwise, call callback with accumulator and current element
> 
> **Example without initial value:**
> 
> ```javascript
> [1, 2, 3].myReduce((acc, curr) => acc + curr);
> // acc starts as 1 (first element), not undefined
> ```

---

## 📊 When to Use Which Method?

### Decision Tree

```
Need to transform data?
├─ Yes → 1-to-1 transformation?
│        ├─ Yes → Use map() ✅
│        └─ No → Need to aggregate?
│                 └─ Yes → Use reduce() ✅
└─ No → Need to select subset?
         ├─ Yes → Use filter() ✅
         └─ No → Need custom logic?
                  └─ Use reduce() ✅
```

### Use Case Table

|Use Case|Best Method|Example|
|---|---|---|
|Transform each element|`map()`|Double numbers|
|Select matching elements|`filter()`|Get even numbers|
|Sum/aggregate values|`reduce()`|Calculate total|
|Find max/min|`reduce()`|Find largest|
|Group by property|`reduce()`|Count by age|
|Flatten array|`reduce()`|Nested → flat|
|Build object from array|`reduce()`|Array → object|
|Multiple operations|Chain|filter + map|

---

## 🎯 Method Comparison

|Feature|map()|filter()|reduce()|
|---|---|---|---|
|**Output length**|= input|≤ input|N/A (single value)|
|**Output type**|Array|Array|Any|
|**Callback params**|(item, i, arr)|(item, i, arr)|(acc, item, i, arr)|
|**Return required**|✅ Transformed value|✅ Boolean|✅ New accumulator|
|**Initial value**|❌ No|❌ No|⚠️ Optional but recommended|
|**Use case**|Transform|Select|Accumulate|
|**Complexity**|Simple|Simple|Most flexible|

---

## 💡 Advanced Patterns

### Pattern 1: Chaining Multiple Operations

```javascript
const result = users
  .filter(user => user.age < 30)          // Select
  .map(user => user.firstName)            // Transform
  .map(name => name.toUpperCase())        // Transform again
  .filter(name => name.startsWith('J'));  // Select again

// ['JOHN', 'JANE']
```

---

### Pattern 2: reduce() Can Replace map() and filter()

```javascript
// Instead of:
const result = arr.filter(x => x > 2).map(x => x * 2);

// You can use reduce():
const result = arr.reduce((acc, curr) => {
  if (curr > 2) {
    acc.push(curr * 2);
  }
  return acc;
}, []);
```

> [!tip] When to Use reduce() for Everything **Pros:**
> 
> - ✅ Single pass through array (performance)
> - ✅ Can combine multiple operations
> 
> **Cons:**
> 
> - ❌ Less readable
> - ❌ Harder to maintain
> 
> **Recommendation:** Use `filter()` and `map()` for clarity unless performance is critical.

---

### Pattern 3: Flattening Arrays

```javascript
const nested = [[1, 2], [3, 4], [5]];

const flat = nested.reduce((acc, curr) => {
  return acc.concat(curr);
}, []);

console.log(flat);
// [1, 2, 3, 4, 5]
```

---

### Pattern 4: Grouping Data

```javascript
const users = [
  { name: 'Alice', role: 'admin' },
  { name: 'Bob', role: 'user' },
  { name: 'Charlie', role: 'admin' }
];

const grouped = users.reduce((acc, user) => {
  if (!acc[user.role]) {
    acc[user.role] = [];
  }
  acc[user.role].push(user.name);
  return acc;
}, {});

console.log(grouped);
// { admin: ['Alice', 'Charlie'], user: ['Bob'] }
```

---

## 🎓 Key Takeaways

> [!abstract] Summary

### The Three Methods:

- 🗺️ **map()** - Transform each element (1-to-1)
- 🔍 **filter()** - Select elements that pass a test
- 📉 **reduce()** - Accumulate to a single value

### Key Characteristics:

- ✅ All return **new values** (don't mutate original)
- ✅ All are **Higher-Order Functions** (take callbacks)
- ✅ All enable **functional programming** patterns
- ✅ All can be **chained** together

### When to Use:

- **map()** → Need same-length output with transformed values
- **filter()** → Need subset of elements
- **reduce()** → Need single aggregated value or complex transformations

### Polyfills Teach Us:

- 🔧 How methods work internally
- 🧠 `this` context in array methods
- 🔄 Iteration and accumulation patterns
- 📦 Building on `Array.prototype`

### Best Practices:

- ✅ Use `map()` for transformations
- ✅ Use `filter()` for selections
- ✅ Use `reduce()` for aggregations
- ✅ Chain methods for readability
- ✅ Always return values in callbacks
- ✅ Provide initial values in `reduce()`

### Remember:

> **These three methods are the foundation of functional JavaScript.**
> 
> Master them, and you'll write cleaner, more maintainable code!

---

## Next topic: [[This]]