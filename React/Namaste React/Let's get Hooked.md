# React Hooks & State Management

## Table of Contents

- [[#Code Organization]]
- [[#Export and Import Syntax]]
- [[#React Hooks Introduction]]
- [[#useState Hook]]
- [[#Processes Involved in useState]]
- [[#Reconciliation Algorithm]]
- [[#Why Use useState Hook]]
- [[#Why Normal JS Variables Don't Work]]
- [[#React's Core Responsibility]]
- [[#Advanced Topics]]
    - [[#How React Works Behind the Scenes]]
    - [[#How Hooks Are Stored]]
    - [[#Rules for Hooks]]
    - [[#Why Hooks Can't Be Used in Loops or Conditionals]]

---

## Code Organization

### Refactoring Our Code

Refactoring our code into separate modules for better organization and maintainability.

### Export/Import Syntax

#### Default Export and Named Export

**Default Export:**

```javascript
// Can only have one default export per file
export default ComponentName;
```

**Named Export:**

```javascript
// Can have multiple named exports
export { Component1, Component2, utility1 };
```

#### Importing Default Export and Named Export

**Importing Default Export:**

```javascript
import ComponentName from './ComponentName';
// Can rename during import
import MyComponent from './ComponentName';
```

**Importing Named Export:**

```javascript
import { Component1, Component2 } from './components';
// Must use exact names or rename with 'as'
import { Component1 as MyComp } from './components';
```

---

## React Hooks Introduction

> [!info] What are React Hooks? These are the normal JS functions (utility functions) provided by React, so that we can use the core functionalities of React.

There are many hooks which are present to serve their respective purposes.

### Most Popular React Hooks

The most common ones are:

- **useState()** - For managing local state
- **useEffect()** - For side effects

---

## useState Hook

> [!info] Purpose This hook is used to provide a local state variable to a component.

### Basic Usage

```jsx
import { useState } from 'react';

const Counter = () => {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
};
```

**What useState returns:**

- An array with two elements:
    1. The state variable (current value)
    2. The setState function (to update the value)

---

## Processes Involved in useState

When setState is called, multiple processes are triggered:

### Step-by-Step Flow

```mermaid
graph TD
    A[setState Called] --> B[Update State Variable]
    B --> C[Unmount Component]
    C --> D[Call Component Again with Updated State]
    D --> E[Component Returns New JSX/React Element]
    E --> F[Update Virtual DOM State 2]
    F --> G[setState Calls root.render]
    G --> H[Start Reconciliation Process]
```

#### 1. **Create State Variable**

Firstly, we need to create a variable using useState hook.

#### 2. **setState Responsibilities**

setState will only be responsible for updating that state variable.

#### 3. **setState Tasks:**

**a) Update the State Variable** Firstly, it will update the state variable.

**b) Unmount the Component** Then, it will unmount the component.

**c) Re-call the Component** Then, the component will be again called, and it will return JSX which is ultimately a react element but this time the component will be called with the updated value of the state variable.

**d) Update Virtual DOM State 2** Now, since the virtual DOM state 2 is just a copy of the virtual DOM state 1 at this point, so only the updated component will be changed in the virtual DOM state 2 which starts from the root component (App Component).

**e) Trigger Reconciliation** Now, all the tasks of setState is done. Now it must be having the reference of the root.render() function and it will call this function. Now, root.render will start the reconciliation process.

---

## Reconciliation Algorithm

This Algo will compare both the virtual DOM states and it will try to find the difference between both of them.

### How Reconciliation Works

That difference will be a react element (or a group of nested react elements). The difference will be converted to the actual DOM element and then, will be replaced in the actual DOM.

> [!important] Replace, Not Append Notice, the difference will be **replaced**, not appended.

**Process:**

1. Compare Virtual DOM State 1 and State 2
2. Find differences (diffing algorithm)
3. Identify changed React elements
4. Convert differences to actual DOM elements
5. Replace changed elements in actual DOM

---

## Why Use useState Hook?

> [!success] useState as a Trigger useState hook is a trigger point for the reconciliation process to get started.

Meaning, the second parameter of the array returned by the useState hook is the setState function, when called, then only react gets to know it needs to re-render the component (that particular component in which this state variable is present).

**Key Point:**

- Without calling setState, React doesn't know the component needs to update
- setState acts as a signal to React
- React then starts the re-render and reconciliation process

---

## Why Normal JS Variables Don't Work?

Suppose if we were using a normal JS variable to render our UI, then first time we will be able to render the UI perfectly fine. But the problem occurs when we want to add dynamism into our web app, meaning first time the UI will be powered by its respective data but on some user interaction, when the variable gets updated we need to update the DOM in order to reflect those changes to the UI.

### The Problems with Normal Variables

#### Problem 1: Manual Component Calling

Suppose, now user clicks on a button and our variable gets updated.

To reflect those changes, we need to call that component once again with the updated variable, so that when that particular component is called, then the new JSX element can be created and returned (a new react element will be returned) and we need to replace this react element to the actual DOM.

The problem in this case is, suppose 10 components gets updated on the click of that particular button, then we need to call every component when the user is clicking on the button, making code less readable (this thing could be easily be taken care internally).

#### Problem 2: No Cleanup on Unmount

Second problem is this way, we won't be able to do something when the component gets unmount and clearing up memory when the component gets unmounted impacts a great performance boost but since we are just manually calling the component, all the components will be called again.

### Why React Handles This Better

That's why react is internally implementing a react fiber algorithm which is the core functionality of react, basically it keeps the track of both the virtual DOMs and only the difference of both of them will be actually replaced in the actual DOM.

> [!tip] React's Advantage React automatically:
> 
> - Tracks which components need updates
> - Handles component lifecycle
> - Cleans up memory efficiently
> - Updates only what changed

---

## React's Core Responsibility

> [!important] What React Does React's only job is to optimize the DOM manipulation, not any of those which bundler does.

**React focuses on:**

- Efficient DOM updates
- Virtual DOM management
- Reconciliation process
- Component lifecycle management

**Bundler handles:**

- Code bundling
- Minification
- Code splitting
- Asset optimization

### How React Achieves Faster DOM Manipulation

React is doing faster DOM manipulation behind the scenes through:

1. **Virtual DOM** - Lightweight JavaScript representation
2. **Diffing Algorithm** - Efficiently finds changes
3. **Batching Updates** - Groups multiple updates together
4. **Fiber Architecture** - Asynchronous, interruptible rendering
5. **Reconciliation** - Only updates what changed

---

## Advanced Topics

### How React Works Behind the Scenes

> [!info] Deep Dive How the flow happens, from creating both the trees, storing all of the component meta data in the fiber nodes till collecting all of the side effects stored in effect list to finally committing all the required changes to the DOM along with executing all of the lifecycle methods stored in the effect list of the fiber root node of the workInProgress tree.

**To understand all of those things:** Watch the video by Lin Clark on YouTube for a visual explanation of React's internal workings.

**The Complete Flow:**

1. Create fiber trees (current and workInProgress)
2. Store component metadata in fiber nodes
3. Collect side effects in effect list
4. Commit changes to DOM
5. Execute lifecycle methods from effect list

---

### How Hooks Are Stored in Fiber Nodes

They are actually stored as a **linked list of hooks object** which stores all of the information regarding to a particular hook.

#### Hook Storage Format

The data stored in the hook object can be of different format depending upon what type of hook is being stored:

**For useState():**

- Directly state variables stored
- updateQueue is stored

**For useEffect():**

- effectObject is stored
- Information about callback function
- Clean up function callback
- Dependencies array

#### How State Updates Work

State object which is stored as a hook object is responsible for re-rendering a particular component.

**Process:**

1. React checks at a particular hook object if it's a state object
2. Checks if there's any event pending inside the update queue
3. If yes, updates the states of that particular component in that particular state object
4. React talks with the renderer (ReactDOM) to start reconciliation
5. Creation of workInProgress tree starts
6. Finally compared with the current tree

---

### Priority-Based Updates

If suppose react is already building the workInProgress tree and if there's an update comes of some high priority:

**What Happens:**

1. React always pauses creation of workInProgress after processing one unit of work (fiber node)
2. When creation is paused, React looks for every state object in current tree
3. Checks if any state object has a new event with higher priority
4. If true:
    - Creation of existing workInProgress **aborts or cancels**
    - Low priority work stored using `requestIdleCallback`
    - Creation of workInProgress tree starts with high priority work
    - React quickly creates tree, reconciles, finds changes
    - Flushes changes to DOM along with lifecycle methods
5. After high priority update executes:
    - Creation of workInProgress tree starts again
    - This time due to low priority work stored in memory
    - Same process: reconciliation, DOM commits, side effects
6. When there's no work to do, execution stops
7. Both trees (current and workInProgress) stored in memory for next render cycle

> [!info] Storage Details I think it could be stored locally, those are internal implementation (LLD) and I don't want to get into all those jazz right now, but in future I'll definitely be looking over its source code and making sense of it.

---

### Rules for Hooks

> [!warning] 2 Very Important Rules To be able to call a function as a hook, it must follow these rules:

#### 1. Composition

Hooks should not conflict with each other. Suppose if we have 2 hook calls and if the first one is making the second one not to work, then we can say the first hook call is breaking the composition.

#### 2. Debugging

A hook should be really developer friendly to warn, showcase errors, so that codebase regarding hooks can be easily maintainable.

---

### Why Hooks Can't Be Used Inside Loops or Conditionals?

> [!danger] Critical Rule Never call hooks inside loops, conditionals, or nested functions!

#### The Reason

Because react stores all the hooks in a particular order (in the order they appeared in the component) and react expects those hooks will again be called in the same sequence in the upcoming renders.

This is because react maps the new called hook to the exact same position as before, so that it easily make sense of it, i.e. what are the state changes, etc.

#### What Goes Wrong?

**With Conditionals:**

If we call hooks inside the conditionals, then it could happen sometimes a hook is called depending upon the truthness of the condition and sometimes it is not. When the hook is not called, then the order of stored hooks gets mismatch and react can extract state variable values of some different state variables when comparing the state variables in different renders which could lead to bugs.

**With Loops:**

If hook is called inside a loop, then again the same problem might occur because the number of times a loop is running in a particular render might be different, which will again lead to same problem.

#### React's Enforcement

So, react enforces us to use hooks to the top of the component scope without loops or conditionals.

**Correct Usage:**

```jsx
// ✅ CORRECT - At component top level
const MyComponent = () => {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');
  
  // ... rest of component
}
```

**Incorrect Usage:**

```jsx
// ❌ WRONG - Inside conditional
const MyComponent = () => {
  if (condition) {
    const [count, setCount] = useState(0); // DON'T DO THIS!
  }
}

// ❌ WRONG - Inside loop
const MyComponent = () => {
  for (let i = 0; i < 3; i++) {
    const [count, setCount] = useState(0); // DON'T DO THIS!
  }
}
```

**Why the Order Matters:**

**First Render:**

```
Hook 1: useState - count
Hook 2: useState - name
Hook 3: useEffect - data fetch
```

**Second Render (if conditional hook skipped):**

```
Hook 1: useState - count
Hook 2: useEffect - data fetch  ❌ React thinks this is 'name' state!
```

React gets confused about which hook is which, leading to bugs!

---

## Summary

> [!summary] Key Takeaways
> 
> - **React Hooks** are utility functions provided by React to access core functionalities
> - **useState** provides local state and triggers re-renders via setState
> - **setState** updates state, unmounts component, re-calls it, and triggers reconciliation
> - **Normal JS variables** don't work because they don't trigger React's update mechanism
> - **React's job** is to optimize DOM manipulation, not bundling
> - **Hooks are stored** as linked lists in fiber nodes
> - **Hooks must be called** at the top level, never in loops or conditionals
> - **React uses priority** to handle urgent updates over less important ones

### Best Practices

- ✅ Always use hooks at the top of component
- ✅ Never use hooks inside conditions or loops
- ✅ Use setState to trigger updates, not direct variable changes
- ✅ Trust React's reconciliation for optimal performance
- ✅ Keep hooks in the same order across renders
- ✅ Use ESLint plugin for React hooks to catch errors

---

## Simplified React Hooks Implementation

> [!info] Understanding Hooks Internally Here's a simplified implementation that demonstrates how React hooks work under the hood. This helps visualize the concepts of hook storage, ordering, and dependency tracking.

### Complete Implementation

```javascript
const React = (() => {
  let hooks = [];
  let index = 0;

  const useState = (initialValue) => {
    const currentIndex = index++;
    if (hooks[currentIndex] === undefined) hooks[currentIndex] = initialValue;

    const setState = (value) => {
      hooks[currentIndex] = value;
    };

    return [hooks[currentIndex], setState];
  };

  const useEffect = (cb, dependencies) => {
    let isDependencyChanged = true;

    const previousDependencies = hooks[index];
    if (previousDependencies) {
      isDependencyChanged = false;
      dependencies.forEach((dependency, index) => {
        if (dependency !== previousDependencies[index]) {
          isDependencyChanged = true;
        }
      });
    }

    if (isDependencyChanged) cb();
    hooks[index++] = dependencies;
  };

  const resetIndex = () => {
    index = 0;
  };

  return {
    useState,
    useEffect,
    resetIndex,
  };
})();

const { useState, resetIndex, useEffect } = React;

const Component = () => {
  const [counter, setCounter] = useState(1);
  const [name, setName] = useState("Jhon");

  console.log("counter -", counter);
  console.log("name -", name);

  useEffect(() => {
    console.log("useEffect CB runs");
  }, [name]);

  if (counter !== 2) setCounter(2);
  if (name !== "Jane" && counter === 2) setName("Jane");
};

Component();
resetIndex();
Component();
resetIndex();
Component();
```

### How This Implementation Works

#### 1. **The Closure Pattern**

```javascript
const React = (() => {
  let hooks = [];  // Stores all hook values
  let index = 0;   // Tracks current hook position
  // ...
})();
```

The entire React object is wrapped in an IIFE (Immediately Invoked Function Expression). This creates a closure that maintains `hooks` array and `index` variable across multiple component renders.

#### 2. **useState Implementation**

```javascript
const useState = (initialValue) => {
  const currentIndex = index++;  // Capture current index, then increment
  if (hooks[currentIndex] === undefined) hooks[currentIndex] = initialValue;

  const setState = (value) => {
    hooks[currentIndex] = value;  // Update value at specific index
  };

  return [hooks[currentIndex], setState];
};
```

**Key Points:**

- Each `useState` call gets its own index position
- The index increments with each hook call
- `currentIndex` is captured in closure for `setState`
- First render: initializes value if undefined
- Subsequent renders: returns existing value

#### 3. **useEffect Implementation**

```javascript
const useEffect = (cb, dependencies) => {
  let isDependencyChanged = true;

  const previousDependencies = hooks[index];
  if (previousDependencies) {
    isDependencyChanged = false;
    dependencies.forEach((dependency, index) => {
      if (dependency !== previousDependencies[index]) {
        isDependencyChanged = true;
      }
    });
  }

  if (isDependencyChanged) cb();
  hooks[index++] = dependencies;  // Store dependencies for next render
};
```

**Key Points:**

- Compares current dependencies with previous ones
- Only runs callback if dependencies changed
- First render: always runs (no previous dependencies)
- Stores dependencies array at current index position

#### 4. **The resetIndex Function**

```javascript
const resetIndex = () => {
  index = 0;
};
```

**Why This is Needed:**

- Resets index to 0 before each component render
- Ensures hooks are read from same positions
- Simulates React's internal index reset between renders

### Execution Flow Analysis

Let's trace what happens with our Component:

```javascript
const Component = () => {
  const [counter, setCounter] = useState(1);     // Hook index 0
  const [name, setName] = useState("Jhon");      // Hook index 1
  
  useEffect(() => {
    console.log("useEffect CB runs");
  }, [name]);                                     // Hook index 2
  
  if (counter !== 2) setCounter(2);
  if (name !== "Jane" && counter === 2) setName("Jane");
};
```

#### **First Render:**

```
Component();
```

**Hook Order:**

1. `useState(1)` at index 0 → `[counter: 1, setCounter]`
2. `useState("Jhon")` at index 1 → `[name: "Jhon", setName]`
3. `useEffect` at index 2 → Runs callback (dependencies changed: first render)

**Console Output:**

```
counter - 1
name - Jhon
useEffect CB runs
```

**State Updates During Render:**

- `setCounter(2)` called → hooks[0] = 2
- `setName` not called (condition false: counter is not 2 yet)

**Hooks Array After First Render:**

```javascript
hooks = [2, "Jhon", ["Jhon"]]
```

---

#### **Second Render:**

```
resetIndex();  // index reset to 0
Component();
```

**Hook Order:**

1. `useState(1)` at index 0 → Returns hooks[0] = 2 (not initialValue!)
2. `useState("Jhon")` at index 1 → Returns hooks[1] = "Jhon"
3. `useEffect` at index 2 → Dependencies same ["Jhon"], callback NOT run

**Console Output:**

```
counter - 2
name - Jhon
```

**State Updates During Render:**

- `setCounter(2)` not called (condition false: counter === 2)
- `setName("Jane")` called → hooks[1] = "Jane"

**Hooks Array After Second Render:**

```javascript
hooks = [2, "Jane", ["Jhon"]]
```

---

#### **Third Render:**

```
resetIndex();  // index reset to 0
Component();
```

**Hook Order:**

1. `useState(1)` at index 0 → Returns hooks[0] = 2
2. `useState("Jhon")` at index 1 → Returns hooks[1] = "Jane"
3. `useEffect` at index 2 → Dependencies changed ["Jane"] !== ["Jhon"], callback RUNS

**Console Output:**

```
counter - 2
name - Jane
useEffect CB runs
```

**State Updates During Render:**

- No setState calls (both conditions false)

**Hooks Array After Third Render:**

```javascript
hooks = [2, "Jane", ["Jane"]]
```

### Key Insights from This Implementation

> [!important] Why Hook Order Matters This implementation clearly shows why hooks must be called in the same order:
> 
> - Each hook is stored at a specific index in the array
> - The index increments sequentially with each hook call
> - On re-render, hooks are retrieved from the same index positions
> - If order changes, hooks get mapped to wrong values!

**Example of What Goes Wrong:**

```javascript
// ❌ WRONG - Conditional hook
const BadComponent = () => {
  const [counter, setCounter] = useState(1);  // Index 0
  
  if (counter === 2) {
    const [name, setName] = useState("Jhon");  // Sometimes index 1, sometimes skipped!
  }
  
  const [email, setEmail] = useState("");     // Sometimes index 1, sometimes index 2!
}
```

**First render (counter = 1):**

```
hooks = [1, ""]
indices: counter=0, email=1
```

**Second render (counter = 2):**

```
hooks = [2, ""]  // But now trying to read: counter=0, name=1, email=2
```

React reads hooks[1] for `name` but finds email's value instead! 💥 Bug!

### Differences from Real React

This simplified implementation demonstrates the core concepts but real React:

1. **Doesn't actually reset index** - Uses linked list structure instead
2. **Handles updates asynchronously** - Batches setState calls
3. **Triggers reconciliation** - Compares virtual DOM and updates real DOM
4. **Has cleanup functions** - For useEffect
5. **Supports more features** - Dependencies array can be empty, callback can return cleanup
6. **Error handling** - Validates hook rules during development

> [!tip] Learning Value This implementation is excellent for understanding:
> 
> - Why hooks must maintain order
> - How state persists between renders
> - How useEffect dependency comparison works
> - Why resetIndex (or equivalent) is needed between renders

---

## Next topic: [[Exploring the World]]