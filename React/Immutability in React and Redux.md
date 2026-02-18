> 📖 **Reference:** [React Redux Immutability Guide by Dave Ceddia](https://daveceddia.com/react-redux-immutability-guide/)

## 📚 Table of Contents

- [[#What is Immutability?]]
- [[#Data Types & Mutability]]
- [[#Rules of Immutability]]
- [[#Pure vs Impure Functions]]
- [[#Why React Prefers Immutability]]
- [[#Pure Components & Performance]]
- [[#Referential Equality]]
- [[#State Updates in React & Redux]]
- [[#Updating State with Immer]]

---

## What is Immutability?

### Definition

|Term|Meaning|Can Change?|
|---|---|---|
|**Mutable**|Changeable|✅ Yes|
|**Immutable**|Unchangeable|❌ No|

> ⚠️ **Important Distinction:** Mutable means changing the **data inside** the memory address, NOT changing the memory address itself where the object/array is stored.

### Example

```javascript
// Mutable - changes data at same memory address
const obj = { count: 0 };
obj.count = 1; // ✅ Mutates data, same memory address

// Immutable - creates new object at new memory address
const obj2 = { count: 0 };
const newObj = { ...obj2, count: 1 }; // ✅ New object, new address
```

---

## Data Types & Mutability

### Primitive Types (Immutable) 🔒

```javascript
let num = 5;
let str = "hello";
let bool = true;
let undef = undefined;
let nul = null;
```

**Characteristics:**

- ✅ Always immutable
- ✅ Stored by value
- ✅ Reassignment creates new memory reference

```javascript
let a = 5;
let b = a;  // Copy of value
b = 10;     // 'a' is still 5
```

### Non-Primitive Types (Mutable) 🔓

```javascript
let obj = { name: "John" };
let arr = [1, 2, 3];
let func = function() {};
```

**Characteristics:**

- ⚠️ Mutable by default
- ⚠️ Stored by reference
- ⚠️ Assignment copies reference, not value

```javascript
let obj1 = { name: "John" };
let obj2 = obj1;  // Copy of reference
obj2.name = "Jane";  // Both obj1 and obj2 show "Jane"!
```

---

## Rules of Immutability

### Core Principles

1. **Pure functions must only call other pure functions** (Purity is transitive)
2. **Never mutate parameters** - Always work with copies
3. **Return new objects** - Don't modify existing ones
4. **Preserve original state** - Keep references to both old and new

---

## Pure vs Impure Functions

### Pure Functions ✅

A pure function:

- ✅ Returns the same output for the same input
- ✅ Has no side effects
- ✅ Doesn't mutate its arguments
- ✅ Creates copies instead of modifying originals

#### Example: Pure Function

```javascript
// ✅ PURE - Creates new object
function updateUser(user, newName) {
  return {
    ...user,           // Copy original
    name: newName      // Update copy
  };
}

const user = { name: "John", age: 30 };
const updated = updateUser(user, "Jane");

console.log(user.name);    // "John" - Original unchanged
console.log(updated.name); // "Jane" - New object
```

### Impure Functions ❌

An impure function:

- ❌ May return different outputs for same input
- ❌ Has side effects
- ❌ Mutates its arguments
- ❌ Modifies external state

#### Example: Impure Function

```javascript
// ❌ IMPURE - Mutates original
function updateUser(user, newName) {
  user.name = newName;  // Mutates parameter!
  return user;          // Returns same reference
}

const user = { name: "John", age: 30 };
const updated = updateUser(user, "Jane");

console.log(user.name);    // "Jane" - Original mutated!
console.log(updated.name); // "Jane" - Same object
console.log(user === updated); // true - Same reference!
```

---

## Benefits of Pure Functions

### 1. Two States Available 📸

```mermaid
graph LR
    A[Original Object] -->|Pure Function| B[Updated Object]
    A -->|Reference Kept| C[Before State]
    B -->|New Reference| D[After State]
    C & D -->|Compare| E[Diff Algorithm]
```

**Advantages:**

- 🔍 Can compute differences between states
- ⏮️ Can implement undo/redo functionality
- 🐛 Easier debugging (time-travel)
- 📊 Can track state history

### 2. Proper State Detection 🎯

#### ❌ Mutation Problem

```javascript
const state = { count: 0 };
state.count = 1;

// state variable points to SAME memory address
// React/Redux can't detect the change!
// No re-render triggered
```

#### ✅ Immutable Solution

```javascript
const state = { count: 0 };
const newState = { ...state, count: 1 };

// newState points to NEW memory address
// React/Redux detects the change!
// Re-render triggered
```

### Memory Reference Visualization

```javascript
// Before Update
state variable → 0x1234 → { count: 0 }

// After Mutation (BAD)
state variable → 0x1234 → { count: 1 }  // Same address!
// React thinks: "No change, no re-render"

// After Immutable Update (GOOD)
state variable → 0x5678 → { count: 1 }  // New address!
old reference  → 0x1234 → { count: 0 }  // Still accessible
// React thinks: "New reference, re-render!"
```

---

## Why React Prefers Immutability

### React Components are Pure Functions

> 💡 **Rule:** Never mutate state or props - it's a side effect!

### The Memory Address Problem

```javascript
// ❌ BAD: Direct mutation
this.state.user.name = "Jane";
// - Data changed ✅
// - Memory address same ❌
// - React doesn't detect change ❌
// - No re-render ❌

// ✅ GOOD: Immutable update
this.setState({
  user: {
    ...this.state.user,
    name: "Jane"
  }
});
// - Data changed ✅
// - New memory address ✅
// - React detects change ✅
// - Re-render triggered ✅
```

### Why setState() Exists

`setState()` ensures:

1. 📍 New object created in new memory location
2. 🔄 State variable points to new memory address
3. 🚨 React detects the reference change
4. 🎨 Component re-renders with new data

### Props Work the Same Way

```javascript
// ❌ BAD: Mutating props
function ChildComponent({ user }) {
  user.name = "Jane"; // Mutates parent's data!
  // Parent's memory reference unchanged
  // No re-render triggered
}

// ✅ GOOD: Creating new object
function ChildComponent({ user }) {
  const updatedUser = { ...user, name: "Jane" };
  onUpdateUser(updatedUser); // Pass new object up
  // Parent gets new reference
  // Re-render triggered
}
```

---

## Pure Components & Performance

### What are Pure Components?

> 📖 **Reference:** [Why Not Modify React State Directly](https://daveceddia.com/why-not-modify-react-state-directly/)

**Default React Behavior:** Regular components re-render when:

- ✅ Parent component re-renders
- ✅ Component's state changes via `setState`
- ✅ Component's context changes

### Making Components Pure

#### Class Components

```javascript
// ❌ Regular Component - Re-renders on parent update
class MyComponent extends React.Component {
  render() {
    return <div>{this.props.name}</div>;
  }
}

// ✅ Pure Component - Only re-renders on prop/state change
class MyComponent extends React.PureComponent {
  render() {
    return <div>{this.props.name}</div>;
  }
}
```

#### Functional Components

```javascript
// ❌ Regular Component
function MyComponent({ name }) {
  return <div>{name}</div>;
}

// ✅ Pure Component with React.memo
const MyComponent = React.memo(function({ name }) {
  return <div>{name}</div>;
});
```

### Pure Component Re-render Conditions

A Pure Component only re-renders when:

1. 🎯 **Props change** (new reference)
2. 🎯 **Local state changes** (via setState/useState)

**Does NOT re-render when:**

- ❌ Parent re-renders (if props didn't change)
- ❌ Sibling components update
- ❌ Props mutated (same reference)

### Performance Impact

```javascript
// Without PureComponent
Parent renders → Child ALWAYS renders (wasteful)

// With PureComponent
Parent renders → Child checks props → 
  Props changed? → Re-render ✅
  Props same? → Skip render ⚡ (optimization!)
```

### The Catch: Shallow Comparison

```javascript
// ❌ This won't trigger re-render in PureComponent
const user = { name: "John" };
user.name = "Jane"; // Mutated, but same reference!
<PureChild user={user} /> // Won't re-render!

// ✅ This will trigger re-render
const user = { name: "John" };
const newUser = { ...user, name: "Jane" };
<PureChild user={newUser} /> // Will re-render!
```

---

## Referential Equality

> 🎯 **Key Concept:** React uses **shallow comparison** to check if props/state changed

### What is Referential Equality?

```javascript
const obj1 = { name: "John" };
const obj2 = { name: "John" };
const obj3 = obj1;

console.log(obj1 === obj2); // false - Different references
console.log(obj1 === obj3); // true - Same reference
```

### Why Not Deep Comparison?

**Performance Reasons:**

```javascript
// Shallow Check (Fast) ⚡
obj1 === obj2
// Just compares memory addresses
// O(1) complexity

// Deep Check (Slow) 🐌
JSON.stringify(obj1) === JSON.stringify(obj2)
// Must traverse entire object tree
// O(n) complexity where n = properties
```

### Example: Why Deep Equality is Expensive

```javascript
const complexState = {
  users: [...1000 users],
  posts: [...10000 posts],
  comments: [...50000 comments],
  settings: { /* nested object */ }
};

// Shallow check
oldState === newState // Instant! ⚡

// Deep check
deepEqual(oldState, newState) // Slow! 🐌
// Must compare 61,000+ objects
```

### React's Optimization Strategy

```mermaid
graph TD
    A[State Update] -->|Quick Check| B{Same Reference?}
    B -->|Yes| C[Skip Re-render ⚡]
    B -->|No| D[Re-render Component 🎨]
```

**Why This Works:**

- ✅ Fast reference checks (O(1))
- ✅ Developers create new objects on updates
- ✅ Same reference = definitely no changes
- ✅ Different reference = might have changes

---

## State Updates in React & Redux

### Must Read Scenarios

Different patterns for updating state immutably:

### 1. Updating Object Properties

```javascript
// ❌ Mutation
state.user.name = "Jane";

// ✅ Immutable
const newState = {
  ...state,
  user: {
    ...state.user,
    name: "Jane"
  }
};
```

### 2. Updating Arrays

```javascript
// ❌ Mutation
state.todos.push(newTodo);

// ✅ Immutable
const newState = {
  ...state,
  todos: [...state.todos, newTodo]
};
```

### 3. Removing from Array

```javascript
// ❌ Mutation
state.todos.splice(index, 1);

// ✅ Immutable
const newState = {
  ...state,
  todos: state.todos.filter((_, i) => i !== index)
};
```

### 4. Updating Nested State

```javascript
// ❌ Mutation
state.user.address.city = "New York";

// ✅ Immutable
const newState = {
  ...state,
  user: {
    ...state.user,
    address: {
      ...state.user.address,
      city: "New York"
    }
  }
};
```

### 5. Redux State Update

```javascript
// Traditional Redux
function reducer(state, action) {
  switch(action.type) {
    case 'UPDATE_USER':
      return {
        ...state,
        user: {
          ...state.user,
          ...action.payload
        }
      };
    default:
      return state;
  }
}
```

---

## Updating State with Immer

> 💡 **Problem:** Writing immutable updates is complex and error-prone

### Why Immer?

**Without Immer (Complex):**

```javascript
const newState = {
  ...state,
  user: {
    ...state.user,
    address: {
      ...state.user.address,
      city: "New York"
    },
    preferences: {
      ...state.user.preferences,
      theme: "dark"
    }
  }
};
```

**With Immer (Simple):**

```javascript
produce(state, draft => {
  draft.user.address.city = "New York";
  draft.user.preferences.theme = "dark";
});
```

### How Immer Works

```mermaid
graph TD
    A[Original State] -->|Immer wraps| B[Draft State Proxy]
    B -->|You mutate| C[Track Changes]
    C -->|Compare| D{Changes Made?}
    D -->|Yes| E[Create New State]
    D -->|No| F[Return Original]
    E -->|New Memory Address| G[Trigger Re-render]
```

### The Immer Process

#### Step 1: Create Draft Copy

```javascript
const originalState = { count: 0, user: { name: "John" } };
// Immer creates a Proxy of this state
const draft = createDraft(originalState);
```

#### Step 2: Mutate Draft (Safely)

```javascript
// You write "mutative" code
draft.count = 1;
draft.user.name = "Jane";
// But it's actually tracking changes, not mutating original!
```

#### Step 3: Compare States

```javascript
// Immer compares:
originalState → 0x1234 (Original memory address)
draft → 0x5678 (New memory address)

// Different addresses = state updated!
```

#### Step 4: Update Redux Store

```javascript
// Redux store now points to new state
store.state → 0x5678 (New state)
old reference → 0x1234 (Original state, for diffing)
```

#### Step 5: Notify Subscribers

```javascript
// All subscribed components get notified
useSelector(state => state.count) // Triggers re-render
useSelector(state => state.user)  // Triggers re-render
```

### RTK Integration

**Redux Toolkit uses Immer automatically:**

```javascript
import { createSlice } from '@reduxjs/toolkit';

const todoSlice = createSlice({
  name: 'todos',
  initialState: [],
  reducers: {
    addTodo: (state, action) => {
      // Looks like mutation, but Immer makes it immutable!
      state.push(action.payload);
      
      // Behind the scenes:
      // return [...state, action.payload]
    },
    updateTodo: (state, action) => {
      const todo = state.find(t => t.id === action.payload.id);
      if (todo) {
        todo.completed = true;  // "Mutative" but safe!
      }
    }
  }
});
```

### Immer Under the Hood

```javascript
// What you write in RTK
state.todos.push(newTodo);

// What Immer does
const draft = createDraft(state);
draft.todos.push(newTodo);
const newState = finishDraft(draft); // Creates new immutable state
return newState;
```

### Memory Management

```javascript
// Before Update
Redux Store → 0x1000 → { todos: [1, 2, 3] }

// During Update (Immer)
Draft Copy → 0x2000 → { todos: [1, 2, 3] }
draft.todos.push(4) // Modify draft
// Draft now: { todos: [1, 2, 3, 4] }

// After Update
Redux Store → 0x2000 → { todos: [1, 2, 3, 4] } (New!)
Old State → 0x1000 → { todos: [1, 2, 3] } (GC'd later)
```

### Key Benefits

|Aspect|Without Immer|With Immer|
|---|---|---|
|**Code Complexity**|High (spread operators everywhere)|Low (write naturally)|
|**Readability**|Poor (nested spreads confusing)|Excellent (clear intent)|
|**Error Prone**|Very (easy to forget spreads)|Minimal (Immer handles it)|
|**Performance**|Good (if done right)|Good (structural sharing)|
|**Learning Curve**|Steep (immutability patterns)|Gentle (write like normal JS)|

### Immer Rules in RTK

✅ **You can do this:**

```javascript
state.count = 5;
state.todos.push(item);
state.user.name = "Jane";
delete state.temporary;
```

❌ **Don't do this:**

```javascript
return { ...state, count: 5 };  // Mixing paradigms
state = newState;                // Reassigning state
```

> 💡 **Rule:** In RTK reducers, either mutate the draft state OR return a new state, never both!

---

## 🎯 Key Takeaways

### Immutability Essentials

- 🔒 Primitive types are immutable by nature
- 🔓 Objects/Arrays are mutable by default
- 📍 Memory address changes signal state updates
- 🎯 React uses referential equality for performance

### Pure Functions

- ✅ Same input → Same output
- ✅ No side effects
- ✅ Don't mutate parameters
- ✅ Return new objects

### React & Redux

- 🎨 Pure components optimize re-renders
- ⚡ Shallow comparison is fast
- 🚨 Mutation breaks change detection
- 🛠️ Immer makes immutability easy

### Best Practices

- 📝 Use spread operator for shallow copies
- 🔧 Use Immer for complex state
- 🧪 Write pure reducer functions
- 📊 Keep two states for comparison

---

## 📚 Additional Resources

### Essential Reading

- [React Redux Immutability Guide](https://daveceddia.com/react-redux-immutability-guide/)
- [Why Not Modify React State Directly](https://daveceddia.com/why-not-modify-react-state-directly/)
- [Immer Documentation](https://immerjs.github.io/immer/)

