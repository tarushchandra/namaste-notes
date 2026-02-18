# JavaScript Runtime Environment & JS Engine

## 🏗️ JavaScript Runtime Environment

> [!abstract] Definition **JavaScript Runtime Environment** provides all the necessary tools and resources required to execute JavaScript code.

### Core Components

```mermaid
graph TB
    A[JavaScript Runtime Environment] --> B[JS Engine ❤️]
    A --> C[APIs Library]
    A --> D[Event Loop]
    A --> E[Callback Queue]
    A --> F[Microtask Queue]
    
    style B fill:#ff6b6b
```

|Component|Purpose|
|---|---|
|**JS Engine** ❤️|Core interpreter/compiler (Heart of runtime)|
|**APIs Library**|Platform-specific functions (Web APIs, Node APIs)|
|**Event Loop**|Manages async operations|
|**Callback Queue**|Holds setTimeout, DOM event callbacks|
|**Microtask Queue**|Holds Promise callbacks|

> [!success] Key Point The **JS Engine** is the **heart** of the JavaScript runtime environment. All other components support and enable the engine to execute code effectively.

---

## 🌍 Different Runtime Implementations

> [!info] Platform Diversity Different projects have their **own implementations** of the JavaScript runtime environment, each optimized for their specific use case.

### Major JavaScript Runtimes

#### 1️⃣ Browser Runtimes

**Chrome (V8 Engine)**

```
Chrome JS Runtime:
├── JS Engine: V8
├── APIs: Web APIs (DOM, fetch, setTimeout, localStorage)
├── Event Loop: Browser-specific implementation
├── Callback Queue: Browser implementation
└── Microtask Queue: Browser implementation
```

**Firefox (SpiderMonkey Engine)**

```
Firefox JS Runtime:
├── JS Engine: SpiderMonkey
├── APIs: Web APIs (similar but different implementation)
├── Event Loop: Firefox-specific implementation
├── Callback Queue: Firefox implementation
└── Microtask Queue: Firefox implementation
```

**Safari (JavaScriptCore Engine)**

```
Safari JS Runtime:
├── JS Engine: JavaScriptCore (Nitro)
├── APIs: Web APIs (WebKit implementation)
├── Event Loop: Safari-specific implementation
├── Callback Queue: Safari implementation
└── Microtask Queue: Safari implementation
```

#### 2️⃣ Server-Side Runtime: Node.js

```
Node.js Runtime:
├── JS Engine: V8 (from Chrome)
├── APIs: Node APIs (fs, http, path, crypto, Buffer)
├── Event Loop: libuv implementation
├── Callback Queue: Node.js implementation
└── Microtask Queue: Node.js implementation
```

> [!tip] Node.js Architecture **How Node.js Works:**
> 
> - Takes **Google's V8 engine** (same as Chrome)
> - Adds its **own set of APIs** (file system, networking, etc.)
> - Uses **libuv** for event loop and async I/O
> - Becomes a complete **server-side** JS runtime environment

---

## 🔄 Same Engine, Different Implementation

> [!important] Critical Understanding **The ONLY thing common between Chrome and Node.js is the JS Engine (V8).**
> 
> Everything else has different implementations!

### Comparison Table

|Component|Chrome (Browser)|Node.js (Server)|
|---|---|---|
|**JS Engine**|✅ V8|✅ V8 (Same!)|
|**APIs**|❌ Web APIs|❌ Node APIs|
|**Event Loop**|❌ Browser implementation|❌ libuv implementation|
|**Callback Queue**|❌ Browser implementation|❌ Node.js implementation|
|**Microtask Queue**|❌ Browser implementation|❌ Node.js implementation|

---

## 🎯 Platform-Specific Implementations

### Example: `setTimeout`

> [!example] Different Implementations

#### In Chrome (Browser):

```javascript
// Chrome's setTimeout
setTimeout(() => {
  console.log("Browser implementation");
}, 1000);

// Implementation details:
// - Uses browser's timer mechanism
// - Optimized for UI responsiveness
// - Minimum delay: ~4ms (clamped)
// - Integrated with browser rendering
```

**Chrome Implementation Features:**

- 🎨 Integrated with rendering pipeline
- ⚡ Optimized for web page performance
- 🖱️ Coordinated with user interactions
- 📱 Battery-aware on mobile devices

#### In Node.js (Server):

```javascript
// Node.js's setTimeout
setTimeout(() => {
  console.log("Node.js implementation");
}, 1000);

// Implementation details:
// - Uses libuv's timer mechanism
// - Optimized for server operations
// - No rendering considerations
// - Different internal data structures
```

**Node.js Implementation Features:**

- 🚀 Optimized for server throughput
- 📊 Different scheduling algorithms
- 💻 No GUI/rendering concerns
- 🔧 Designed for long-running processes

---

### Example: `console`

> [!example] Console Implementations Differ

#### Browser Console:

```javascript
console.log("Hello"); // Outputs to DevTools Console

// Browser features:
// - Rich formatting (colors, styles)
// - Object inspection with expandable trees
// - Source code links
// - Stack traces with clickable links
// - Performance timing
```

#### Node.js Console:

```javascript
console.log("Hello"); // Outputs to terminal/stdout

// Node.js features:
// - Plain text output (unless using libraries)
// - stdout/stderr streams
// - Different formatting
// - Terminal-optimized
// - Can redirect to files/logs
```

---

## 🎨 API Differences: Browser vs Node.js

### Browser-Only APIs (Web APIs)

```javascript
// These DON'T exist in Node.js:
window                    // ❌ No window object
document                  // ❌ No DOM
localStorage              // ❌ No browser storage
fetch()                   // ⚠️ Available in Node 18+, but different
alert()                   // ❌ No alerts
navigator                 // ❌ No browser info
XMLHttpRequest            // ❌ Legacy HTTP
WebSocket                 // ⚠️ Different implementation
```

### Node.js-Only APIs

```javascript
// These DON'T exist in browsers:
require()                 // ❌ No CommonJS (browsers use ES modules)
process                   // ❌ No process object
fs                        // ❌ No file system access
http                      // ❌ No server creation
path                      // ❌ No path manipulation
Buffer                    // ❌ No Buffer class
__dirname                 // ❌ No directory name
__filename                // ❌ No file name
child_process             // ❌ No process spawning
```

### Shared APIs (Different Implementation)

```javascript
// Available in both, but work differently:
setTimeout()              // ⚠️ Different timers
setInterval()             // ⚠️ Different scheduling
console                   // ⚠️ Different output
Promise                   // ✅ Same (part of JS spec)
async/await               // ✅ Same (part of JS spec)
```

---

## ⚙️ Why Different Implementations?

> [!tip] Performance & Optimization

### Browser Optimization Goals:

1. 🎨 **Rendering Performance**
    - Coordinate with paint cycles
    - Avoid blocking UI thread
    - Smooth animations (60fps)
2. 👤 **User Experience**
    - Responsive to interactions
    - Battery efficiency (mobile)
    - Memory constraints
3. 🔒 **Security**
    - Sandboxed environment
    - No file system access
    - Same-origin policy

### Node.js Optimization Goals:

1. 🚀 **Server Throughput**
    
    - Handle many concurrent connections
    - Fast I/O operations
    - Efficient resource usage
2. 💾 **System Access**
    
    - File system operations
    - Network sockets
    - Process management
3. ⏱️ **Long-Running Processes**
    
    - Stable over extended periods
    - Memory leak prevention
    - Process monitoring

---

## 🧠 JavaScript Engine Deep Dive

> [!abstract] What is a JS Engine? A **JavaScript Engine** is a program or piece of software that executes JavaScript code.

### Engine Characteristics

|Property|Description|
|---|---|
|**Written In**|Low-level languages (C, C++, Rust)|
|**Input**|High-level JavaScript code|
|**Output**|Low-level machine code|
|**Purpose**|Convert JS → Machine instructions|
|**Execution**|Runs on bare metal processor|

### Popular JS Engines

```
┌─────────────────────────────────────────┐
│           JavaScript Engines            │
├─────────────────────────────────────────┤
│ V8          → Chrome, Node.js, Edge    │
│ SpiderMonkey → Firefox                  │
│ JavaScriptCore (Nitro) → Safari        │
│ Chakra      → Old Edge (discontinued)   │
│ Hermes      → React Native              │
└─────────────────────────────────────────┘
```

---

## 🔄 JS Engine: Code Transformation Process

> [!success] High-Level Overview

### The Journey of JavaScript Code

```
┌──────────────────────────────────────────────────────────┐
│                   JavaScript Code                        │
│    const sum = (a, b) => a + b;                         │
└────────────────────┬─────────────────────────────────────┘
                     ↓
            ┌────────────────┐
            │   JS Engine    │
            │   (C/C++)      │
            └───────┬────────┘
                    ↓
        ┌───────────────────────┐
        │  Parsing & Compilation │
        └───────────┬───────────┘
                    ↓
        ┌───────────────────────┐
        │   Machine Code        │
        │   (0s and 1s)         │
        └───────────┬───────────┘
                    ↓
        ┌───────────────────────┐
        │   Processor/CPU       │
        │   Executes on chip    │![[V8 Engine.png]]
        └───────────────────────┘
```

![[JS Engine Architecture.png]]


![[V8 Engine.png]]
### Step-by-Step Breakdown

#### Step 1: Input (High-Level Code)

```javascript
// Human-readable JavaScript
function greet(name) {
  return `Hello, ${name}!`;
}

greet("World");
```

> [!info] High-Level Code
> 
> - Written by developers
> - Human-readable
> - Platform-independent
> - Needs conversion to run on hardware

#### Step 2: JS Engine Processing

```
JS Engine Tasks:
1. Parsing → Create Abstract Syntax Tree (AST)
2. Compilation → Convert to bytecode/machine code
3. Optimization → Just-In-Time (JIT) compilation
4. Execution → Run on processor
```

#### Step 3: Output (Machine Code)

```
// Example of machine code (simplified)
10110000 01100001  // Load value
01010100 01001000  // Push to stack
10110000 01100010  // Load another value
00000101 00000000  // Add values
// ... more binary instructions
```

> [!note] Machine Code
> 
> - Binary instructions (0s and 1s)
> - Processor-specific
> - Directly executed by CPU
> - Not human-readable

#### Step 4: Execution on Processor

```
Processor (CPU):
├── Fetch instruction from memory
├── Decode instruction
├── Execute instruction
└── Store result
```

---

## 🚀 Engine Implementation Languages

> [!info] Why C/C++?

### Reasons for Low-Level Languages:

|Reason|Benefit|
|---|---|
|**Performance**|Direct hardware access, fast execution|
|**Memory Control**|Manual memory management|
|**Portability**|Compile for different architectures|
|**System Access**|Direct OS and hardware interaction|
|**Efficiency**|Minimal overhead, optimized machine code|

### Example: V8 Engine Structure (Simplified)

```cpp
// Simplified C++ pseudocode of how V8 might work
class V8Engine {
  public:
    // Parse JavaScript source code
    AST* parse(string jsCode) {
      // Convert JS to Abstract Syntax Tree
      return parser.createAST(jsCode);
    }
    
    // Compile to machine code
    MachineCode* compile(AST* ast) {
      // Convert AST to executable machine code
      return compiler.generateCode(ast);
    }
    
    // Execute the code
    Value execute(MachineCode* code) {
      // Run on processor
      return runtime.execute(code);
    }
};
```

---

## 📊 Runtime Environment Comparison

### Complete Feature Matrix

|Feature|Chrome|Firefox|Safari|Node.js|
|---|---|---|---|---|
|**JS Engine**|V8|SpiderMonkey|JavaScriptCore|V8|
|**DOM Access**|✅|✅|✅|❌|
|**File System**|❌|❌|❌|✅|
|**HTTP Server**|❌|❌|❌|✅|
|**Web APIs**|✅|✅|✅|❌|
|**Node APIs**|❌|❌|❌|✅|
|**Event Loop**|Browser|Browser|Browser|libuv|
|**Use Case**|Web Pages|Web Pages|Web Pages|Servers|

---

## 💡 Practical Implications

> [!warning] Write Platform-Aware Code

### ❌ This Won't Work Everywhere:

```javascript
// Browser-specific code (won't work in Node.js)
document.getElementById('btn').addEventListener('click', () => {
  localStorage.setItem('clicked', 'true');
});

// Node.js-specific code (won't work in browser)
const fs = require('fs');
fs.readFileSync('file.txt', 'utf8');
```

### ✅ Cross-Platform Approaches:

```javascript
// Check environment
if (typeof window !== 'undefined') {
  // Browser code
  console.log('Running in browser');
} else if (typeof process !== 'undefined') {
  // Node.js code
  console.log('Running in Node.js');
}

// Use universal patterns
// Promises work everywhere!
fetch('https://api.example.com/data') // Available in both now
  .then(res => res.json())
  .then(data => console.log(data));
```

---

## 🎓 Key Takeaways

> [!abstract] Summary

### JavaScript Runtime Environment:

- 🏗️ **Complete ecosystem** for executing JS code
- 💖 **JS Engine** is the heart
- 🔧 **Different platforms** have different implementations
- 🎯 **Optimized** for their specific use cases

### Common Component: JS Engine

- ✅ V8 used in both Chrome and Node.js
- 🔄 Converts high-level JS → machine code
- ⚙️ Written in C/C++ for performance
- 🚀 Executes on bare metal processor

### Different Implementations:

- 🌐 **APIs** - Platform-specific (Web vs Node)
- 🔄 **Event Loop** - Browser vs libuv
- ⏱️ **Timers** - Different optimizations
- 📊 **Console** - Different output mechanisms

### Why Different Implementations?

- 🎨 **Performance** optimization for use case
- 🔒 **Security** requirements differ
- 💾 **Resource** constraints vary
- 🎯 **Purpose** drives design (web vs server)

### For Developers:

- 📝 Write **platform-aware** code
- 🔍 Check environment before using APIs
- 🌍 Use **universal patterns** when possible
- 📚 Know which APIs work where

---

## Next topic: [[SetTimeout Issues]]