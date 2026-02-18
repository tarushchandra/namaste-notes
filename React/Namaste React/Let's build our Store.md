# Redux & Redux Toolkit

## 📚 Table of Contents

- [[#What is Redux?]]
- [[#Redux vs Redux Toolkit]]
- [[#Redux Architecture]]
- [[#Deep Copy vs Shallow Copy]]
- [[#Common Mistakes]]
- [[#Pure vs Impure Functions]]
- [[#Redux DevTools]]
- [[#Redux vs React Context]]
- [[#Homework]]

---

## What is Redux?

Redux provides a **single source of truth** - a global store that allows any component in your React app to access and use state without prop drilling.

### The Problem: Prop Drilling

> [!info] **Prop Drilling**: occurs when data is passed from parent → child → grandchild → etc.

**Issues with Prop Drilling:**

- 🐌 Performance loss - all components in the hierarchy re-render when props update
- 🔄 Unnecessary re-renders of intermediate components
- 📦 Components that don't use the data still get re-rendered

### The Redux Solution

With Redux, components **subscribe directly to the store**:

- ✅ Only subscribed components re-render on state changes
- ✅ Parent components remain untouched
- ✅ No unnecessary re-renders in the component tree

---

## Redux vs Redux Toolkit

### 🔧 Redux (Traditional)

**Manual Setup Required:**

1. Create the store manually
2. Write action creator functions
3. Create actions (type + payload)
4. Dispatch actions manually
5. Write reducer functions in switch-case pattern
6. Handle all boilerplate code yourself

```javascript
// Traditional Redux - Lots of boilerplate
const ADD_TODO = 'ADD_TODO';

function addTodo(text) {
  return { type: ADD_TODO, payload: text };
}

function todoReducer(state = [], action) {
  switch(action.type) {
    case ADD_TODO:
      return [...state, action.payload];
    default:
      return state;
  }
}
```

### ⚡ Redux Toolkit (RTK)

**Automated & Simplified:**

RTK provides two main functions that handle most tasks automatically:

#### 1. `createSlice()`

- ✨ Creates actions automatically
- ✨ Creates action creator functions
- ✨ Generates reducer function with switch-case logic
- ✨ Uses **Immer library** for "mutative" immutable updates
- ✨ Returns an object with all necessary data

#### 2. `configureStore()`

- ✨ Creates the store
- ✨ Uses `combineReducers` under the hood
- ✨ Adds thunk middleware automatically
- ✨ Sets up Redux DevTools
- ✨ Clubs all slice reducers together

```javascript
// Redux Toolkit - Clean & Simple
import { createSlice, configureStore } from '@reduxjs/toolkit';

const todoSlice = createSlice({
  name: 'todos',
  initialState: [],
  reducers: {
    addTodo: (state, action) => {
      state.push(action.payload); // "Mutative" but actually immutable!
    }
  }
});

const store = configureStore({
  reducer: {
    todos: todoSlice.reducer
  }
});
```

---

## Redux Architecture

### 📝 Writing Data (State Updates)

```mermaid
graph LR
    A[Component] -->|1. Create Action| B[Action Creator]
    B -->|2. Dispatch| C[Redux Store]
    C -->|3. Execute| D[Reducer Function]
    D -->|4. Update| E[State in Store]
```

**Flow:**

1. **Action Created** - Using action creator function
2. **Action Dispatched** - Sent to the store
3. **Reducer Receives** - Action contains `type` and `payload`
4. **State Updated** - Reducer updates the specific slice of store

### 📖 Reading Data (State Access)

```mermaid
graph LR
    A[Redux Store] -->|Subscribe| B[useSelector]
    B -->|Notify on Change| C[Component]
    C -->|Re-render| D[Updated UI]
```

**Flow:**

1. Components **subscribe** using `useSelector`
2. Store **notifies** subscribed components on changes
3. Components **re-render** to reflect updates

---

## How Redux Code Actually Works?

> 📖 [Deep Dive Article](https://www.linkedin.com/pulse/redux-vs-toolkit-choosing-right-state-management-solution-birta/)

### Execution Timeline

1. **Initial Load** - Redux code executes when components are exported
2. **Slice Creation** - `createSlice()` automatically generates:
    - Actions
    - Action creators
    - Reducers
3. **Store Setup** - `configureStore()` combines everything together
4. **Runtime** - Components interact with the store via hooks

---

## Why This Complex Architecture?

### ❌ Why We Can't Directly Mutate State

**Reason 1: JavaScript Immutability**

```javascript
// ❌ This won't work - Redux won't detect the change
state.count = state.count + 1;
```

Redux can't track if state actually changed when you mutate directly.

**Reason 2: Reference vs Value**

```javascript
// ❌ This only updates local scope
state = { ...state, count: state.count + 1 };
```

Objects are passed by reference. Creating a new object locally doesn't update the store's reference.

### ✅ The Solution: Dispatch Actions

By dispatching actions, we:

- Make the original state object **aware** of changes
- Let Redux **track** state updates properly
- Maintain **immutability** principles
- Enable **time-travel debugging**

---

## Deep Copy vs Shallow Copy

### Shallow Copy

Creates a new object but **nested objects are still referenced**.

```javascript
const obj = { a: 1, b: { c: 2 } };
const shallow = { ...obj };
shallow.b.c = 3; // ⚠️ Mutates original obj.b.c too!
```

### Deep Copy Methods

#### 1️⃣ JSON Parse + Stringify

```javascript
const deep = JSON.parse(JSON.stringify(obj));
```

**Limitations:**

- ❌ Cannot copy `Functions`
- ❌ Cannot copy `Maps`, `Sets`
- ❌ Cannot copy `undefined` values
- ❌ Cannot copy circular references

#### 2️⃣ StructuredClone (Modern)

```javascript
const deep = structuredClone(obj);
```

**Limitations:**

- ❌ Cannot copy `Functions`
- ❌ Limited browser support

#### 3️⃣ Klona (Recommended) 📦

```bash
npm install klona
```

```javascript
import { klona } from 'klona';
const deep = klona(obj);
```

**Advantages:**

- ✅ Fast performance
- ✅ Handles complex data types
- ✅ Reliable for most use cases

---

## Common Mistakes & Best Practices

### ⚠️ Mistake #1: Using `useSelector` Unwisely

**Bad Practice:**

```javascript
// ❌ Re-renders on ANY store change
const entireStore = useSelector(state => state);
```

**Good Practice:**

```javascript
// ✅ Only re-renders when todos change
const todos = useSelector(state => state.todos);
```

> 💡 **Rule:** Select only the slice of state you need!

### ⚠️ Mistake #2: Confusing `reducer` vs `reducers`

#### In `createSlice()` → Use `reducers` (plural)

```javascript
const todoSlice = createSlice({
  name: 'todos',
  initialState: [],
  reducers: {  // ✅ plural
    addTodo: (state, action) => { /* ... */ }
  }
});
```

#### In `configureStore()` → Use `reducer` (singular)

```javascript
const store = configureStore({
  reducer: {  // ✅ singular
    todos: todoSlice.reducer,
    users: userSlice.reducer
  }
});
```

### The Reducer Chain Flow

```mermaid
graph TD
    A[slice.js] -->|Export slice.reducer| B[store.js]
    B -->|configureStore| C[Combined Reducer]
    C -->|Routing Actions| D[Specific Slice Reducer]
    D -->|Update| E[Store State]
```

**Flow Explanation:**

1. **Slice File** - `createSlice()` generates `slice.reducer`
2. **Store File** - Import and combine all slice reducers
3. **combineReducers** - RTK automatically combines them
4. **Action Routing** - Actions dispatched to correct slice reducer
5. **State Update** - Specific slice of store gets updated

---

## Pure vs Impure Functions

### Pure Functions ✅

- Same input → Same output (deterministic)
- No side effects
- Doesn't mutate arguments
- Doesn't depend on external state

```javascript
// ✅ Pure
function add(a, b) {
  return a + b;
}
```

### Impure Functions ❌

- May produce different outputs for same input
- Has side effects (API calls, DOM manipulation, modifying a global variable, modifying an argument, reading/writing files)
- If the function is either not returning same outputs for same inputs or has one of the side effect, then the function is known as impure function.

```javascript
// ❌ Impure
function addRandom(a) {
  return a + Math.random();
}
```

> 🎯 **Redux Rule:** Reducers must be pure functions!

---

## Why Can We "Mutate" State in RTK?

### The Immer Magic ✨

```javascript
// In RTK, this looks like mutation but isn't!
reducers: {
  addTodo: (state, action) => {
    state.push(action.payload); // 👈 Looks mutative
  }
}
```

**What Really Happens:**

1. **Immer.js** wraps your state in a `Proxy`
2. Tracks all "mutations" you make
3. Creates a new immutable state behind the scenes
4. You write simple code, Immer handles immutability!

### Behind the Scenes:

```javascript
// What you write
state.push(item);

// What Immer does
return [...state, item];
```

> 💡 **Key Point:** It's not actual mutation - it's "mutative" immutable updates powered by Immer!

---

## Redux DevTools 🛠️

Browser extension for debugging Redux applications.

**Features:**

- 🕐 Time-travel debugging
- 📊 Action history
- 🔍 State inspection
- ⚡ Action replay
- 📸 State snapshots

**Installation:**

```javascript
// Automatic with configureStore()
const store = configureStore({
  reducer: rootReducer
  // DevTools enabled by default!
});
```

---

## Redux vs React Context

|Feature|Redux|React Context|
|---|---|---|
|**Learning Curve**|Steeper|Gentle|
|**Boilerplate**|More (even with RTK)|Minimal|
|**Performance**|Optimized selectors|Can cause re-renders|
|**DevTools**|Excellent|Basic|
|**Middleware**|Built-in support|Manual setup|
|**Best For**|Large apps, complex state|Small apps, theme/auth|
|**Time Travel**|✅ Yes|❌ No|

### When to Use What?

**Use Redux when:**

- 🏢 Large application with complex state
- 🔄 Many state updates from many places
- 📊 Need powerful debugging tools
- 🎯 Want predictable state management

**Use Context when:**

- 🏠 Small to medium apps
- 🎨 Theme, language, or auth state
- 📦 State doesn't change frequently
- 💡 Want minimal setup

---

## 📝 Homework

### Read About RTK Query

RTK Query is a powerful data fetching and caching tool built on top of Redux Toolkit.

**Topics to Cover:**

- [ ] API slice creation
- [ ] Automatic caching
- [ ] Query & Mutation hooks
- [ ] Cache invalidation
- [ ] Optimistic updates

**Resources:**

- [RTK Query Documentation](https://redux-toolkit.js.org/rtk-query/overview)
- RTK Usage Guide (pending study)

---

## 🎓 Additional Study Materials

### Still To Study from RTK Docs:

- [ ] RTK Usage Guide
- [ ] Advanced Patterns
- [ ] TypeScript Integration
- [ ] Testing Redux Applications

---

## 📌 Quick Reference

### Essential Redux Toolkit Imports

```javascript
import { 
  createSlice, 
  configureStore,
  createAsyncThunk 
} from '@reduxjs/toolkit';
```

### Essential React-Redux Hooks

```javascript
import { useSelector, useDispatch } from 'react-redux';
```

### Basic Slice Template

```javascript
const mySlice = createSlice({
  name: 'feature',
  initialState: {},
  reducers: {
    action: (state, action) => {
      // Update state here
    }
  }
});
```

---

## Next topic: [[Time for the test]]