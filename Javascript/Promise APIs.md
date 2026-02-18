# JavaScript Promise APIs

## Overview

JavaScript provides four main Promise APIs that handle multiple promises simultaneously: `Promise.all()`, `Promise.allSettled()`, `Promise.race()`, and `Promise.any()`. Each has different behavior for handling promise resolution and rejection.

---

## Iterables in JavaScript

> [!info] What Are Iterables? These Promise APIs accept an **iterable** of promises. Iterables are objects that can be iterated over.

### Common Iterables

|Type|Example|Can Use with Promise APIs?|
|---|---|---|
|**Array**|`[p1, p2, p3]`|✅ Yes|
|**String**|`"hello"`|✅ Yes (not common for promises)|
|**Set**|`new Set([p1, p2])`|✅ Yes|
|**Map**|`new Map()`|✅ Yes|
|**Arguments**|`arguments` (non-arrow functions)|✅ Yes|
|**Rest Parameters**|`...args`|✅ Yes|

```javascript
// Most common usage
Promise.all([p1, p2, p3])

// Also valid
Promise.all(new Set([p1, p2, p3]))
```

> [!tip] Return Value All these APIs **return a promise** that can be chained with `.then()` and `.catch()`.

---

## Promise.all()

### Description

> [!warning] All Must Succeed Waits for **all** promises to resolve. If **any** promise rejects, the entire operation fails immediately.

### Behavior

- ✅ **Success**: All promises resolve → Returns array of all resolved values
- ❌ **Failure**: Any promise rejects → Immediately rejects with that error

### Syntax

```javascript
Promise.all(iterable)
  .then(results => { /* array of all values */ })
  .catch(error => { /* first error encountered */ });
```

### Example 1: All Promises Resolve

```javascript
const p1 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("p1 resolves"), 3000);
});

const p2 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("p2 resolves"), 1000);
});

const p3 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("p3 resolves"), 2000);
});

Promise.all([p1, p2, p3])
  .then((res) => console.log(res))
  .catch((err) => console.error(err));
```

**Output (after 3 seconds):**

```javascript
["p1 resolves", "p2 resolves", "p3 resolves"]
```

**Timeline:**

```
T=0s:    All promises start
T=1s:    p2 resolves
T=2s:    p3 resolves
T=3s:    p1 resolves → Promise.all resolves
```

> [!tip] Waits for Slowest `Promise.all()` resolves only when the **slowest promise** completes (3 seconds in this case).

### Example 2: One Promise Rejects

```javascript
const p1 = new Promise((resolve, reject) => {
  setTimeout(() => reject("p1 rejects"), 3000);
});

const p2 = new Promise((resolve, reject) => {
  setTimeout(() => reject("p2 rejects"), 1000);
});

const p3 = new Promise((resolve, reject) => {
  setTimeout(() => reject("p3 rejects"), 2000);
});

Promise.all([p1, p2, p3])
  .then((res) => console.log(res))
  .catch((err) => console.error(err));
```

**Output (after 1 second):**

```javascript
"p2 rejects"
```

**Timeline:**

```
T=0s:    All promises start
T=1s:    p2 rejects → Promise.all IMMEDIATELY rejects
T=2s:    p3 rejects (ignored)
T=3s:    p1 rejects (ignored)
```

> [!danger] Fail Fast As soon as **one** promise rejects, `Promise.all()` rejects immediately. It doesn't wait for other promises.

### Use Cases

✅ **Good for:**

- Loading multiple resources where all are required
- Parallel API calls where all data is needed
- Multiple database queries that must all succeed

❌ **Not good for:**

- When you need partial results even if some fail
- When you want to know which specific promises failed

```javascript
// Good use case: Loading user profile
async function loadUserProfile(userId) {
  const [user, posts, followers] = await Promise.all([
    fetchUser(userId),
    fetchPosts(userId),
    fetchFollowers(userId)
  ]);
  
  return { user, posts, followers };
}
```

---

## Promise.allSettled()

### Description

> [!success] Always Resolves Waits for **all** promises to settle (either fulfilled or rejected). Never rejects - always resolves with status information.

### Behavior

- ✅ **Always Resolves**: Returns array of objects with status and value/reason
- 📊 **Status Object**: `{ status: "fulfilled", value: ... }` or `{ status: "rejected", reason: ... }`

### Syntax

```javascript
Promise.allSettled(iterable)
  .then(results => {
    // results is array of objects
    results.forEach(result => {
      if (result.status === "fulfilled") {
        console.log(result.value);
      } else {
        console.log(result.reason);
      }
    });
  });
```

### Example 1: Mixed Results

```javascript
const p1 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("p1 resolves"), 3000);
});

const p2 = new Promise((resolve, reject) => {
  setTimeout(() => reject("p2 rejects"), 1000);
});

const p3 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("p3 resolves"), 2000);
});

Promise.allSettled([p1, p2, p3])
  .then((res) => console.log(res))
  .catch((err) => console.error(err));
```

**Output (after 3 seconds):**

```javascript
[
  { status: "fulfilled", value: "p1 resolves" },
  { status: "rejected", reason: "p2 rejects" },
  { status: "fulfilled", value: "p3 resolves" }
]
```

**Timeline:**

```
T=0s:    All promises start
T=1s:    p2 rejects (recorded)
T=2s:    p3 resolves (recorded)
T=3s:    p1 resolves → Promise.allSettled resolves with all results
```

> [!tip] Full Report `Promise.allSettled()` waits for **all** promises and returns a complete report of each one's status.

### Example 2: All Promises Reject

```javascript
const p1 = new Promise((resolve, reject) => {
  setTimeout(() => reject("p1 rejects"), 3000);
});

const p2 = new Promise((resolve, reject) => {
  setTimeout(() => reject("p2 rejects"), 1000);
});

const p3 = new Promise((resolve, reject) => {
  setTimeout(() => reject("p3 rejects"), 2000);
});

Promise.allSettled([p1, p2, p3])
  .then((res) => console.log(res))
  .catch((err) => console.error(err));
```

**Output (after 3 seconds):**

```javascript
[
  { status: "rejected", reason: "p1 rejects" },
  { status: "rejected", reason: "p2 rejects" },
  { status: "rejected", reason: "p3 rejects" }
]
```

> [!success] Never Fails Even if **all** promises reject, `Promise.allSettled()` still resolves (never goes to `.catch()`).

### Use Cases

✅ **Good for:**

- When you need results from all promises regardless of success/failure
- Generating reports about multiple operations
- Batch operations where partial success is acceptable
- Logging and monitoring

```javascript
// Good use case: Batch upload with reporting
async function uploadFiles(files) {
  const uploadPromises = files.map(file => uploadFile(file));
  const results = await Promise.allSettled(uploadPromises);
  
  const successful = results.filter(r => r.status === "fulfilled");
  const failed = results.filter(r => r.status === "rejected");
  
  console.log(`${successful.length} uploaded, ${failed.length} failed`);
  return { successful, failed };
}
```

---

## Promise.race()

### Description

> [!warning] First to Finish Wins Returns the result of the **first** promise to settle (either fulfilled or rejected). Doesn't wait for others.

### Behavior

- 🏁 **First Settlement**: Resolves/rejects with the first settled promise
- ⚡ **Fast Fail or Win**: If first promise rejects, entire operation rejects
- 🚫 **Ignores Rest**: Other promises are ignored after first settles

### Syntax

```javascript
Promise.race(iterable)
  .then(result => { /* value from first resolved promise */ })
  .catch(error => { /* error from first rejected promise */ });
```

### Example 1: First Promise Resolves

```javascript
const p1 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("p1 resolves"), 3000);
});

const p2 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("p2 resolves"), 1000);
});

const p3 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("p3 resolves"), 2000);
});

Promise.race([p1, p2, p3])
  .then((res) => console.log(res))
  .catch((err) => console.error(err));
```

**Output (after 1 second):**

```javascript
"p2 resolves"
```

**Timeline:**

```
T=0s:    All promises start
T=1s:    p2 resolves → Promise.race resolves immediately
T=2s:    p3 resolves (ignored)
T=3s:    p1 resolves (ignored)
```

### Example 2: First Promise Rejects

```javascript
const p1 = new Promise((resolve, reject) => {
  setTimeout(() => reject("p1 rejects"), 3000);
});

const p2 = new Promise((resolve, reject) => {
  setTimeout(() => reject("p2 rejects"), 1000);
});

const p3 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("p3 resolves"), 2000);
});

Promise.race([p1, p2, p3])
  .then((res) => console.log(res))
  .catch((err) => console.error(err));
```

**Output (after 1 second):**

```javascript
"p2 rejects"
```

> [!danger] Race Condition If the fastest promise rejects, the entire operation fails - even if slower promises would have succeeded.

### Use Cases

✅ **Good for:**

- Implementing timeouts for slow operations
- Choosing fastest data source
- Early exit on first available result

```javascript
// Good use case: Timeout implementation
function fetchWithTimeout(url, timeout = 5000) {
  const fetchPromise = fetch(url);
  const timeoutPromise = new Promise((_, reject) => 
    setTimeout(() => reject(new Error("Timeout")), timeout)
  );
  
  return Promise.race([fetchPromise, timeoutPromise]);
}

// Good use case: Fastest mirror
async function fetchFromFastestMirror(mirrors) {
  const promises = mirrors.map(url => fetch(url));
  return Promise.race(promises);
}
```

---

## Promise.any()

### Description

> [!success] First Success Wins Returns the **first fulfilled** promise. Ignores rejections unless **all** promises reject.

### Behavior

- ✅ **First Success**: Resolves with first fulfilled promise
- 🔄 **Ignores Failures**: Keeps waiting if promises reject
- ❌ **All Fail**: Only rejects if **all** promises reject (with `AggregateError`)

### Syntax

```javascript
Promise.any(iterable)
  .then(result => { /* value from first resolved promise */ })
  .catch(error => { 
    /* AggregateError if all rejected */
    console.log(error.errors); // Array of all errors
  });
```

### Example 1: First Promise Resolves

```javascript
const p1 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("p1 resolves"), 3000);
});

const p2 = new Promise((resolve, reject) => {
  setTimeout(() => reject("p2 rejects"), 1000);
});

const p3 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("p3 resolves"), 2000);
});

Promise.any([p1, p2, p3])
  .then((res) => console.log(res))
  .catch((err) => console.error(err));
```

**Output (after 2 seconds):**

```javascript
"p3 resolves"
```

**Timeline:**

```
T=0s:    All promises start
T=1s:    p2 rejects (ignored - keep waiting)
T=2s:    p3 resolves → Promise.any resolves
T=3s:    p1 resolves (ignored)
```

> [!tip] Resilient to Failures `Promise.any()` ignores rejections and waits for the first success.

### Example 2: All Promises Reject

```javascript
const p1 = new Promise((resolve, reject) => {
  setTimeout(() => reject("p1 rejects"), 3000);
});

const p2 = new Promise((resolve, reject) => {
  setTimeout(() => reject("p2 rejects"), 1000);
});

const p3 = new Promise((resolve, reject) => {
  setTimeout(() => reject("p3 rejects"), 2000);
});

Promise.any([p1, p2, p3])
  .then((res) => console.log(res))
  .catch((err) => {
    console.error(err);
    console.error(err.errors); // Array of all rejection reasons
  });
```

**Output (after 3 seconds):**

```javascript
AggregateError: All promises were rejected
["p1 rejects", "p2 rejects", "p3 rejects"]
```

**Timeline:**

```
T=0s:    All promises start
T=1s:    p2 rejects (recorded - keep waiting)
T=2s:    p3 rejects (recorded - keep waiting)
T=3s:    p1 rejects → All rejected → Promise.any rejects with AggregateError
```

> [!danger] AggregateError When all promises reject, `Promise.any()` rejects with an `AggregateError` containing all rejection reasons in the `errors` array.

### Use Cases

✅ **Good for:**

- Fallback mechanisms (try multiple sources)
- Redundant services (use first successful response)
- Multiple authentication methods

```javascript
// Good use case: Fallback data sources
async function fetchUserData(userId) {
  return Promise.any([
    fetchFromPrimaryDB(userId),
    fetchFromSecondaryDB(userId),
    fetchFromCache(userId)
  ]);
}

// Good use case: Multiple CDN mirrors
async function loadImage(filename) {
  const cdnUrls = [
    `https://cdn1.example.com/${filename}`,
    `https://cdn2.example.com/${filename}`,
    `https://cdn3.example.com/${filename}`
  ];
  
  return Promise.any(cdnUrls.map(url => fetch(url)));
}
```

---

## Complete Comparison

### Quick Reference Table

|Method|Resolves When|Rejects When|Return Type|Use Case|
|---|---|---|---|---|
|**all()**|All resolve|Any rejects (immediately)|Array of values|All required|
|**allSettled()**|All settle|Never|Array of status objects|Need all results|
|**race()**|First settles|First settles (if reject)|Single value/error|First result needed|
|**any()**|First resolves|All reject|Single value|First success needed|

### Behavior Comparison

```javascript
const fast = Promise.resolve("fast");
const slow = new Promise(r => setTimeout(() => r("slow"), 1000));
const fail = Promise.reject("error");
```

|API|Result|Time|
|---|---|---|
|`Promise.all([fast, slow])`|`["fast", "slow"]`|1s|
|`Promise.all([fast, fail])`|Rejects: `"error"`|Immediate|
|`Promise.allSettled([fast, fail])`|`[{fulfilled}, {rejected}]`|Immediate|
|`Promise.race([fast, slow])`|`"fast"`|Immediate|
|`Promise.race([fail, slow])`|Rejects: `"error"`|Immediate|
|`Promise.any([fail, slow])`|`"slow"`|1s|
|`Promise.any([fail, fast])`|`"fast"`|Immediate|

### Visual Comparison

```mermaid
graph TD
    A[Multiple Promises] --> B{Promise API}
    B -->|all| C[Wait for ALL to resolve<br/>Fail if ANY rejects]
    B -->|allSettled| D[Wait for ALL to settle<br/>Never fails]
    B -->|race| E[Return FIRST settled<br/>Resolve or reject]
    B -->|any| F[Return FIRST resolved<br/>Fail if ALL reject]
```

---

## Detailed Examples with All Four APIs

### Setup

```javascript
const p1 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("p1 resolves"), 3000);
});

const p2 = new Promise((resolve, reject) => {
  setTimeout(() => reject("p2 rejects"), 1000);
});

const p3 = new Promise((resolve, reject) => {
  setTimeout(() => resolve("p3 resolves"), 2000);
});
```

### Promise.all()

```javascript
Promise.all([p1, p2, p3])
  .then((res) => console.log(res))
  .catch((err) => console.error(err));

// Output (after 1s): "p2 rejects"
```

### Promise.allSettled()

```javascript
Promise.allSettled([p1, p2, p3])
  .then((res) => console.log(res))
  .catch((err) => console.error(err));

// Output (after 3s):
// [
//   { status: "fulfilled", value: "p1 resolves" },
//   { status: "rejected", reason: "p2 rejects" },
//   { status: "fulfilled", value: "p3 resolves" }
// ]
```

### Promise.race()

```javascript
Promise.race([p1, p2, p3])
  .then((res) => console.log(res))
  .catch((err) => console.error(err));

// Output (after 1s): "p2 rejects"
```

### Promise.any()

```javascript
Promise.any([p1, p2, p3])
  .then((res) => console.log(res))
  .catch((err) => console.error(err));

// Output (after 2s): "p3 resolves"
```

---

## Decision Tree: Which API to Use?

```mermaid
graph TD
    A[Need multiple promises?] -->|Yes| B{Need all results?}
    A -->|No| Z[Use single promise]
    B -->|Yes| C{Can tolerate failures?}
    B -->|No| D{Need first result?}
    C -->|Yes| E[Promise.allSettled]
    C -->|No| F[Promise.all]
    D -->|Any result| G[Promise.race]
    D -->|Must succeed| H[Promise.any]
```

---

## Best Practices

### ✅ Do's

```javascript
// 1. Handle errors appropriately
Promise.all([p1, p2])
  .then(results => processResults(results))
  .catch(err => handleError(err));

// 2. Use allSettled when you need all results
const results = await Promise.allSettled(promises);
const successful = results.filter(r => r.status === "fulfilled");
const failed = results.filter(r => r.status === "rejected");

// 3. Use Promise.any for fallbacks
const data = await Promise.any([
  fetchFromPrimary(),
  fetchFromSecondary(),
  fetchFromCache()
]);

// 4. Implement timeouts with Promise.race
const result = await Promise.race([
  fetchData(),
  timeout(5000)
]);
```

### ❌ Don'ts

```javascript
// 1. Don't ignore rejection handling
Promise.all([p1, p2]);  // ❌ No catch - unhandled rejection

// 2. Don't use Promise.all when partial results are acceptable
Promise.all([optional1(), optional2()]);  // ❌ Use allSettled

// 3. Don't use Promise.any when all must succeed
Promise.any([critical1(), critical2()]);  // ❌ Use Promise.all

// 4. Don't mix up race and any
Promise.race([backup1(), backup2()]);  // ❌ Use any for fallbacks
```

---

## Summary

### Key Characteristics

|API|Speed|Tolerance|Completeness|
|---|---|---|---|
|**all**|Slowest promise|Zero (fails on first error)|Complete (all values)|
|**allSettled**|Slowest promise|100% (never fails)|Complete (all statuses)|
|**race**|Fastest promise|Zero (first settlement)|Partial (one result)|
|**any**|First success|High (ignores rejections)|Partial (one success)|

### Memory Aid

> [!tip] Remember
> 
> - **all** = All must succeed
> - **allSettled** = All results, always settles
> - **race** = Racing to finish first
> - **any** = Any one success is enough

---

## Next topic: [[Classes]]