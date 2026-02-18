## 📞 What are Callback Functions?

> [!info] Definition A **callback function** is a function passed as an argument to another function, which is then invoked inside the outer function to complete some kind of routine or action.

### Basic Callback Example

```javascript
setTimeout(function () {
  console.log("timer");
}, 5000);

function x(cb) {
  console.log("x called");
  cb();
}

x(function () {
  console.log("callback called");
});
```

**Output:**

```
x called
callback called
timer (after 5 seconds)
```

> [!note] How It Works
> 
> - `setTimeout` accepts a callback function
> - Function `x` accepts a callback (`cb`) and invokes it
> - The callback is executed inside the receiving function
> - Enables asynchronous and reusable code patterns

---

## 🎯 Event Listeners with Closures

### Complete Example

```javascript
const button = document.getElementById("btn");

function attachEventListener() {
  let count = 0;
  button.addEventListener("click", function xyz() {
    console.log("Button Clicked -", ++count);
  });
}

attachEventListener();
```

**Output (on button clicks):**

```
Button Clicked - 1
Button Clicked - 2
Button Clicked - 3
...
```

> [!success] Closure Formation **When `attachEventListener()` executes:**
> 
> 1. 🔗 The callback function `xyz` forms a **closure** with `attachEventListener`
> 2. 💾 The closure "remembers" the `count` variable
> 3. ⏳ Even after `attachEventListener()` completes, `count` persists
> 4. 🔄 Each click increments the same `count` (state preservation)
> 
> **Why This Works:**
> 
> - `count` is in the lexical scope of the callback
> - The callback maintains reference to `count` via closure
> - The event listener keeps the callback alive
> - Result: State persists across multiple clicks

---

## 🔍 Debugging Event Listeners

> [!tip] DevTools Inspection **Where to Find Event Listeners:**
> 
> Callback functions registered with event listeners are shown in a **special space** in DevTools:
> 
> 1. Open **DevTools** (F12)
> 2. Go to **Elements** tab
> 3. Select the element with the listener
> 4. Look for **Event Listeners** panel (right sidebar)
> 5. Expand to see registered events and their handlers
> 
> **What You Can See:**
> 
> - 📋 Event type (click, keydown, etc.)
> - 📂 Handler function name
> - 📍 Source file and line number
> - 🗑️ Option to remove listener

### DevTools View Example:

```
Event Listeners
└─ click
   └─ function xyz()
      • handler: function xyz() { console.log(...) }
      • useCapture: false
      • passive: false
      • once: false
      • origin: script.js:5
```

---

## ⚡ Advantages of Callback Functions

> [!abstract] Key Benefits

### 1️⃣ Asynchronous Operations

> [!success] Foundation of Async JS **Async operations in JavaScript are ONLY possible because of callback functions!**

**Examples:**

```javascript
// Timers
setTimeout(() => console.log("Delayed"), 1000);

// HTTP Requests
fetch('/api/data')
  .then(response => response.json())
  .then(data => console.log(data));

// File Reading (Node.js)
fs.readFile('file.txt', (err, data) => {
  if (err) throw err;
  console.log(data);
});

// Event Handling
button.addEventListener('click', () => {
  console.log('Clicked!');
});
```

**Why Callbacks Enable Async:**

- 🚫 JavaScript is **single-threaded**
- ⏸️ Can't block execution waiting for operations
- 📞 Callbacks allow code to run **later** when operation completes
- 🔄 Main thread continues executing other code

### 2️⃣ Code Reusability

```javascript
function processData(data, callback) {
  const processed = data.map(x => x * 2);
  callback(processed);
}

// Reuse with different callbacks
processData([1, 2, 3], (result) => console.log(result));
processData([4, 5, 6], (result) => saveToDatabase(result));
```

### 3️⃣ Separation of Concerns

```javascript
// Higher-order function handles "when"
function retry(operation, times, callback) {
  operation((err, result) => {
    if (err && times > 0) {
      retry(operation, times - 1, callback);
    } else {
      callback(err, result);
    }
  });
}

// Caller provides "what"
retry(apiCall, 3, (err, data) => {
  console.log(data);
});
```

---

## 🗑️ Memory Management & Event Listeners

> [!warning] Critical: Remove Event Listeners! **Always remove event listeners when you're done with them!**

### Why This Matters:

#### The Problem: Memory Leaks

```javascript
function attachEventListener() {
  let count = 0;
  const hugeArray = new Array(1000000).fill('data'); // Large data!
  
  button.addEventListener("click", function xyz() {
    console.log("Button Clicked -", ++count);
    console.log(hugeArray[0]); // References huge array
  });
}

attachEventListener();
// ⚠️ hugeArray is kept in memory even if never used again!
```

> [!danger] Memory Leak Consequences **What Happens Without Cleanup:**
> 
> - 💾 **Memory leaks** - Unused variables remain in memory
> - 🐌 **Performance degradation** - Browser becomes slow
> - ❄️ **Browser freeze** - Severe cases can freeze the UI
> - 📈 **Growing memory usage** - Accumulates over time
> - 🔥 **Tab crashes** - Eventually crashes the tab

### Closure Formation in Event Listeners

> [!info] Double Closure **The callback function forms closures with TWO functions:**
> 
> 1. 🎯 **`addEventListener`** - The Web API function
>     - Remembers the callback reference
>     - Keeps the listener alive until removed
> 2. 🏠 **Our created function** (`attachEventListener`)
>     - Remembers variables in lexical scope
>     - Preserves state (`count`, `hugeArray`, etc.)
> 
> **Result:** Both closures must be cleaned up to free memory!

---

## ✅ Proper Event Listener Cleanup

### Method 1: Named Function Reference

```javascript
const button = document.getElementById("btn");

function handleClick() {
  console.log("Clicked!");
}

// Add listener
button.addEventListener("click", handleClick);

// Remove listener later
button.removeEventListener("click", handleClick);
```

> [!success] Why This Works
> 
> - Same function reference used for both add and remove
> - Event listener is properly unregistered
> - Garbage collector can clean up memory

### Method 2: Storing Reference for Anonymous Functions

```javascript
const button = document.getElementById("btn");
let clickHandler;

function attachEventListener() {
  let count = 0;
  
  clickHandler = function xyz() {
    console.log("Button Clicked -", ++count);
  };
  
  button.addEventListener("click", clickHandler);
}

function cleanup() {
  button.removeEventListener("click", clickHandler);
  clickHandler = null; // Release reference
}

attachEventListener();
// Later, when done...
cleanup();
```

### Method 3: `once` Option (Modern)

```javascript
button.addEventListener("click", function() {
  console.log("Only fires once!");
}, { once: true });

// Automatically removes itself after first execution!
```

### Method 4: AbortController (Modern, Recommended)

```javascript
const controller = new AbortController();

button.addEventListener("click", function() {
  console.log("Clicked!");
}, { signal: controller.signal });

// Remove listener(s) later
controller.abort(); // Removes ALL listeners with this signal!
```

> [!tip] Best Practice with AbortController **Advantages:**
> 
> - 🎯 Remove multiple listeners at once
> - 🧹 Cleaner code (no need to store references)
> - 🔒 Works with any event type
> - ✅ Modern and recommended approach

---

## 📊 Memory Impact Comparison

|Scenario|Memory Usage|Risk Level|Action Required|
|---|---|---|---|
|**No Cleanup**|High, accumulates|🔴 High|Always clean up|
|**With Cleanup**|Low, released|🟢 None|Good practice|
|**Short-lived page**|Medium|🟡 Low|Optional|
|**Long-lived SPA**|Very High|🔴 Critical|**Mandatory**|

---

## 🎯 Real-World Cleanup Scenarios

### Scenario 1: Component Unmounting (React-like)

```javascript
class Component {
  constructor(elementId) {
    this.button = document.getElementById(elementId);
    this.handleClick = this.handleClick.bind(this);
  }
  
  mount() {
    this.button.addEventListener('click', this.handleClick);
  }
  
  unmount() {
    // Critical: Clean up when component is removed!
    this.button.removeEventListener('click', this.handleClick);
  }
  
  handleClick() {
    console.log('Clicked!');
  }
}

const component = new Component('btn');
component.mount();

// Later, when component is removed from DOM
component.unmount(); // Prevents memory leak
```

### Scenario 2: Modal/Dialog Cleanup

```javascript
function openModal() {
  const modal = document.getElementById('modal');
  const closeBtn = document.getElementById('close-btn');
  
  function closeHandler() {
    modal.style.display = 'none';
    // Clean up when modal closes!
    closeBtn.removeEventListener('click', closeHandler);
  }
  
  closeBtn.addEventListener('click', closeHandler);
  modal.style.display = 'block';
}
```

### Scenario 3: Dynamic Element Creation

```javascript
function createDynamicButton() {
  const button = document.createElement('button');
  let count = 0;
  
  const clickHandler = () => {
    console.log(`Clicked ${++count} times`);
  };
  
  button.addEventListener('click', clickHandler);
  document.body.appendChild(button);
  
  // Return cleanup function
  return () => {
    button.removeEventListener('click', clickHandler);
    button.remove(); // Also remove from DOM
  };
}

const cleanup = createDynamicButton();

// Later, when done with the button
cleanup(); // Prevents memory leak
```

---

## 💡 Best Practices Summary

> [!abstract] Event Listener Best Practices

### ✅ DO:

- 🧹 **Always remove listeners** when done
- 📝 **Store function references** for cleanup
- 🎯 **Use AbortController** for multiple listeners
- ⚡ **Use `once` option** for single-use listeners
- 🔍 **Monitor memory usage** in DevTools
- 📦 **Return cleanup functions** from setup code

### ❌ DON'T:

- 🚫 **Don't forget to clean up** in SPAs
- 🚫 **Don't create anonymous functions** without storing references
- 🚫 **Don't ignore memory leaks** (they accumulate!)
- 🚫 **Don't attach listeners in loops** without cleanup
- 🚫 **Don't reference large objects** unnecessarily in closures

---

## 🎓 Key Takeaways

> [!success] Summary

### Callback Functions:

- 📞 Functions passed as arguments to other functions
- ⚡ **Foundation of async JavaScript**
- 🔄 Enable reusability and separation of concerns
- 🔗 Form closures with parent scope

### Event Listeners:

- 🎯 Use callbacks to handle events
- 💾 Form closures that preserve state
- 🗑️ **Must be cleaned up** to prevent memory leaks
- 🔍 Visible in DevTools → Elements → Event Listeners

### Memory Management:

- ⚠️ Closures in event listeners can cause **memory leaks**
- 🧹 Always `removeEventListener` when done
- 🛡️ Use modern patterns (AbortController, `once`)
- 📊 Monitor memory in long-lived applications (SPAs)

### When to Clean Up:

- 🔴 **Critical** in Single Page Applications (SPAs)
- 🔴 **Critical** for dynamic elements
- 🔴 **Critical** for modal/dialog components
- 🟡 **Optional** for simple static pages
- 🟢 **Automatic** with `once` option

---

## Next topic: [[Async JS]]