# Class Components & Lifecycle Methods

## Table of Contents

- [[#Class Based Components]]
- [[#Component Lifecycle Overview]]
- [[#Lifecycle Phases]]
    - [[#Mounting Phase]]
    - [[#Updating Phase]]
    - [[#Unmounting Phase]]
- [[#Parent-Child Lifecycle Experiments]]
- [[#React's Performance Optimization]]
- [[#Advanced Concepts]]
- [[#Importance of Lifecycle Methods]]

---

## Class Based Components

### How to Create Class Based Component

```jsx
import React from 'react';

class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      count: 0
    };
  }
  
  render() {
    return (
      <div>
        <h1>Hello from Class Component</h1>
        <p>Count: {this.state.count}</p>
      </div>
    );
  }
}

export default MyComponent;
```

**Key Points:**

- Extend `React.Component`
- Must have `render()` method
- State managed in `this.state`
- Props accessed via `this.props`

---

### How Props Are Passed into Class Based Component

```jsx
// Parent Component
<MyComponent name="John" age={25} />

// Inside Class Component
class MyComponent extends React.Component {
  constructor(props) {
    super(props);  // Must call super(props) to access this.props
    console.log(this.props.name);  // "John"
    console.log(this.props.age);   // 25
  }
  
  render() {
    return (
      <div>
        <h1>Name: {this.props.name}</h1>
        <p>Age: {this.props.age}</p>
      </div>
    );
  }
}
```

> [!important] Super(props) Always call `super(props)` in the constructor before accessing `this.props`. This initializes the parent class with props.

---

## Component Lifecycle Overview

### What is Component Lifecycle?

How the lifecycle of a component works from creation to destruction.

```mermaid
graph TD
    A[Component Created] --> B[Mounting Phase]
    B --> C[Component Mounted]
    C --> D[Updating Phase]
    D --> E{Still Needed?}
    E -->|Yes| D
    E -->|No| F[Unmounting Phase]
    F --> G[Component Destroyed]
```

---

## Lifecycle Phases

### Mounting Phase

When component is being created and inserted into the DOM.

**Lifecycle Methods (in order):**

```jsx
class MyComponent extends React.Component {
  // 1. Constructor
  constructor(props) {
    super(props);
    console.log('1. Constructor called');
    this.state = { data: null };
  }
  
  // 2. Render
  render() {
    console.log('2. Render called');
    return <div>Hello World</div>;
  }
  
  // 3. ComponentDidMount
  componentDidMount() {
    console.log('3. ComponentDidMount called');
    // Perfect place for API calls
  }
}
```

**Mounting Flow:**

```
1. constructor()
   ↓
2. render()
   ↓
3. React updates DOM
   ↓
4. componentDidMount()
```

**Common Uses:**

- **constructor()**: Initialize state, bind methods
- **render()**: Return JSX to display
- **componentDidMount()**: Make API calls, set up subscriptions

---

### Updating Phase

When component is re-rendered due to changes in props or state.

**Lifecycle Methods (in order):**

```jsx
class MyComponent extends React.Component {
  // 1. Render (re-render)
  render() {
    console.log('1. Render called again');
    return <div>{this.state.count}</div>;
  }
  
  // 2. ComponentDidUpdate
  componentDidUpdate(prevProps, prevState) {
    console.log('2. ComponentDidUpdate called');
    
    // Compare prev and current state/props
    if (prevState.count !== this.state.count) {
      console.log('Count changed from', prevState.count, 'to', this.state.count);
    }
  }
}
```

**Updating Flow:**

```
State/Props Change
   ↓
1. render()
   ↓
2. React updates DOM
   ↓
3. componentDidUpdate(prevProps, prevState)
```

**Common Uses:**

- **componentDidUpdate()**: Make API calls based on prop/state changes, update DOM

> [!warning] Avoid Infinite Loops Be careful when calling `setState()` in `componentDidUpdate()`. Always use conditions to prevent infinite loops!

```jsx
// ❌ BAD - Infinite loop
componentDidUpdate() {
  this.setState({ count: this.state.count + 1 });
}

// ✅ GOOD - Conditional update
componentDidUpdate(prevProps) {
  if (prevProps.userId !== this.props.userId) {
    this.fetchUserData(this.props.userId);
  }
}
```

---

### Unmounting Phase

When component is being removed from the DOM.

**Lifecycle Method:**

```jsx
class MyComponent extends React.Component {
  componentDidMount() {
    // Set up subscription
    this.timer = setInterval(() => {
      console.log('Timer running');
    }, 1000);
  }
  
  // ComponentWillUnmount
  componentWillUnmount() {
    console.log('Component is about to unmount');
    // Clean up
    clearInterval(this.timer);
  }
  
  render() {
    return <div>Timer Component</div>;
  }
}
```

**Unmounting Flow:**

```
Component no longer needed
   ↓
1. componentWillUnmount()
   ↓
2. Component removed from DOM
```

**Common Uses:**

- Clean up timers
- Cancel API requests
- Remove event listeners
- Clear subscriptions
- Free up memory

> [!important] Memory Leaks Always clean up in `componentWillUnmount()` to prevent memory leaks!

---

## Parent-Child Lifecycle Experiments

### Experiment Setup

Explore in what order these functions are called for different component hierarchies:

---

### Phase 1: Parent and Single Child (Constructor + Render Only)

```jsx
class Parent extends React.Component {
  constructor(props) {
    super(props);
    console.log('Parent Constructor');
  }
  
  render() {
    console.log('Parent Render');
    return <Child />;
  }
}

class Child extends React.Component {
  constructor(props) {
    super(props);
    console.log('Child Constructor');
  }
  
  render() {
    console.log('Child Render');
    return <div>Child</div>;
  }
}
```

**Console Output:**

```
Parent Constructor
Parent Render
Child Constructor
Child Render
```

**Key Insight:** Parent methods execute first, then child methods follow.

---

### Phase 2: Parent and Single Child (With ComponentDidMount)

```jsx
class Parent extends React.Component {
  constructor(props) {
    super(props);
    console.log('Parent Constructor');
  }
  
  render() {
    console.log('Parent Render');
    return <Child />;
  }
  
  componentDidMount() {
    console.log('Parent ComponentDidMount');
  }
}

class Child extends React.Component {
  constructor(props) {
    super(props);
    console.log('Child Constructor');
  }
  
  render() {
    console.log('Child Render');
    return <div>Child</div>;
  }
  
  componentDidMount() {
    console.log('Child ComponentDidMount');
  }
}
```

**Console Output:**

```
Parent Constructor
Parent Render
Child Constructor
Child Render
Child ComponentDidMount
Parent ComponentDidMount
```

> [!important] Critical Pattern Notice: Child's `componentDidMount()` runs **before** Parent's `componentDidMount()`!
> 
> This is because React ensures all children are mounted before calling parent's `componentDidMount()`.

---

### Phase 3: Parent and Multiple Children

```jsx
class Parent extends React.Component {
  constructor(props) {
    super(props);
    console.log('Parent Constructor');
  }
  
  render() {
    console.log('Parent Render');
    return (
      <>
        <Child1 />
        <Child2 />
      </>
    );
  }
  
  componentDidMount() {
    console.log('Parent ComponentDidMount');
  }
}

class Child1 extends React.Component {
  constructor(props) {
    super(props);
    console.log('Child1 Constructor');
  }
  
  render() {
    console.log('Child1 Render');
    return <div>Child1</div>;
  }
  
  componentDidMount() {
    console.log('Child1 ComponentDidMount');
  }
}

class Child2 extends React.Component {
  constructor(props) {
    super(props);
    console.log('Child2 Constructor');
  }
  
  render() {
    console.log('Child2 Render');
    return <div>Child2</div>;
  }
  
  componentDidMount() {
    console.log('Child2 ComponentDidMount');
  }
}
```

**Console Output:**

```
Parent Constructor
Parent Render
Child1 Constructor
Child1 Render
Child2 Constructor
Child2 Render
Child1 ComponentDidMount
Child2 ComponentDidMount
Parent ComponentDidMount
```

**Pattern:**

```
All Constructors (Parent → Children)
   ↓
All Renders (Parent → Children)
   ↓
All ComponentDidMounts (Children → Parent)
```

---

### Phase 4: GrandParent, Parent and Multiple Children

```jsx
class GrandParent extends React.Component {
  constructor(props) {
    super(props);
    console.log('GrandParent Constructor');
  }
  
  render() {
    console.log('GrandParent Render');
    return <Parent />;
  }
  
  componentDidMount() {
    console.log('GrandParent ComponentDidMount');
  }
}

class Parent extends React.Component {
  constructor(props) {
    super(props);
    console.log('Parent Constructor');
  }
  
  render() {
    console.log('Parent Render');
    return (
      <>
        <Child1 />
        <Child2 />
      </>
    );
  }
  
  componentDidMount() {
    console.log('Parent ComponentDidMount');
  }
}

// Child1 and Child2 same as Phase 3
```

**Console Output:**

```
GrandParent Constructor
GrandParent Render
Parent Constructor
Parent Render
Child1 Constructor
Child1 Render
Child2 Constructor
Child2 Render
Child1 ComponentDidMount
Child2 ComponentDidMount
Parent ComponentDidMount
GrandParent ComponentDidMount
```

**Visual Flow:**

```
┌─────────────────────────────────────┐
│ RENDER PHASE (Top to Bottom)       │
├─────────────────────────────────────┤
│ GrandParent Constructor & Render    │
│ Parent Constructor & Render         │
│ Child1 Constructor & Render         │
│ Child2 Constructor & Render         │
└─────────────────────────────────────┘
           ↓
┌─────────────────────────────────────┐
│ COMMIT PHASE (Bottom to Top)        │
├─────────────────────────────────────┤
│ Child1 ComponentDidMount            │
│ Child2 ComponentDidMount            │
│ Parent ComponentDidMount            │
│ GrandParent ComponentDidMount       │
└─────────────────────────────────────┘
```

---

### ComponentWillUnmount in Parent-Child Relationships

Explore the parent child relationship of componentWillUnmount in all the above 4 cases.

**Order of Unmounting:**

```jsx
class Parent extends React.Component {
  componentWillUnmount() {
    console.log('Parent ComponentWillUnmount');
  }
  
  render() {
    return <Child />;
  }
}

class Child extends React.Component {
  componentWillUnmount() {
    console.log('Child ComponentWillUnmount');
  }
  
  render() {
    return <div>Child</div>;
  }
}
```

**When Parent is Unmounted:**

```
Parent ComponentWillUnmount
Child ComponentWillUnmount
```

> [!info] Unmounting Pattern Parent's `componentWillUnmount()` is called **before** children's `componentWillUnmount()`.
> 
> This is opposite to mounting! Unmounting happens top-down (Parent → Children).

**Complete Lifecycle Summary:**

|Phase|Order|
|---|---|
|**Constructor**|Parent → Children|
|**Render**|Parent → Children|
|**ComponentDidMount**|Children → Parent (Bottom-Up)|
|**ComponentWillUnmount**|Parent → Children (Top-Down)|

---

## React's Performance Optimization

React optimizes the performance by running only the rendering or the commit process in a single time. Basically react batches both the processes in single go to optimize the performance.

### Render Phase

**What happens:**

- All constructors called
- All render methods called
- Virtual DOM created/updated

**Characteristics:**

- Can be paused and resumed
- Can be aborted if not needed
- No side effects
- Pure computation

```
Render Phase:
├── GrandParent Constructor + Render
├── Parent Constructor + Render
├── Child1 Constructor + Render
└── Child2 Constructor + Render
```

---

### Commit Phase

**What happens:**

- DOM updates applied
- All componentDidMount called
- All componentDidUpdate called
- All refs updated

**Characteristics:**

- Cannot be interrupted
- Side effects executed
- Synchronous
- Browser has control

```
Commit Phase:
├── Update DOM with all changes at once
├── Child1 ComponentDidMount
├── Child2 ComponentDidMount
├── Parent ComponentDidMount
└── GrandParent ComponentDidMount
```

> [!success] Batching for Performance React batches the render phase for all components, then does a single commit phase. This is why all constructors and renders happen first, then all componentDidMounts happen together.

**Why Batching Matters:**

```jsx
// Without batching (slow):
Render Parent → Commit Parent → Render Child1 → Commit Child1 → Render Child2 → Commit Child2
(6 separate operations, multiple DOM updates)

// With batching (fast):
Render Parent → Render Child1 → Render Child2 → Commit All at Once
(4 operations, single DOM update)
```

---

## Advanced Concepts

### Don't Compare Class Lifecycle Methods to useEffect

> [!warning] Important Distinction Don't compare class based lifecycle methods to useEffect's functionalities.

It's true that we can do all sort of things, even more in hooks version, but still we should not compare class based lifecycle methods to useEffect's functionalities because behind the scenes `componentDidMount`, `componentWillUnmount`, `componentDidUpdate` and even more lifecycle methods are re-written from scratch in the useEffect's version and the useEffect functionalities doesn't uses class based lifecycle methods behind the scenes.

**Key Points:**

1. **Different Implementations:**
    
    - useEffect is NOT just a wrapper around lifecycle methods
    - Completely rewritten from scratch
    - Different internal mechanism
2. **Different Mental Models:**
    
    - Class components: Think in lifecycle methods
    - Functional components: Think in synchronization and effects

---

### Why Functional Components Were Introduced

useEffect or in general functional components are introduced to make the developer experience better because in case of class components, devs need to understand the whole lifecycle journey of a component in order to create react apps which was bit difficult or create very unreadable, and unmaintainable code.

**Comparison:**

#### Class Component (Complex)

```jsx
class UserProfile extends React.Component {
  constructor(props) {
    super(props);
    this.state = { user: null };
  }
  
  componentDidMount() {
    this.fetchUser(this.props.userId);
  }
  
  componentDidUpdate(prevProps) {
    if (prevProps.userId !== this.props.userId) {
      this.fetchUser(this.props.userId);
    }
  }
  
  componentWillUnmount() {
    // Cancel any pending requests
  }
  
  fetchUser = async (userId) => {
    const user = await fetch(`/api/user/${userId}`);
    this.setState({ user });
  }
  
  render() {
    return <div>{this.state.user?.name}</div>;
  }
}
```

**Issues:**

- Same logic spread across multiple lifecycle methods
- Need to remember to update in componentDidUpdate
- Need to remember cleanup in componentWillUnmount
- Verbose and repetitive

---

#### Functional Component (Simple)

```jsx
const UserProfile = ({ userId }) => {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    let cancelled = false;
    
    const fetchUser = async () => {
      const userData = await fetch(`/api/user/${userId}`);
      if (!cancelled) setUser(userData);
    };
    
    fetchUser();
    
    return () => {
      cancelled = true;  // Cleanup
    };
  }, [userId]);  // Re-run when userId changes
  
  return <div>{user?.name}</div>;
};
```

**Benefits:**

- All related logic in one place
- Automatic re-execution on dependency change
- Built-in cleanup
- Less code, easier to understand

---

### Developer Experience Improvement

Now, after useEffect has introduced, we can implement same functionalities in very less lines of code.

The best thing about functional components is devs don't need to understand the whole lifecycle journey of a component, in order to create react apps. We just need to understand the syntax of how the useEffect, useState, functional component works, and we can just simply start using react and we can now create large scale apps even without not knowing anything about lifecycle methods of a component.

**Learning Curve:**

```
Class Components:
├── Understand lifecycle phases
├── Understand when each method is called
├── Understand parent-child relationships
├── Remember to clean up
└── Handle updates correctly
   (High learning curve)

Functional Components:
├── Understand useState syntax
├── Understand useEffect dependencies
└── Write code
   (Low learning curve)
```

---

### Value of Understanding Lifecycle Methods

Although knowledge of lifecycle methods are not required while coding functional component, but having good understanding about it do help in how react works internally and gives a deeper level of understanding about how lifecycle methods played a huge role in react apps.

> [!tip] Why Learn Both?
> 
> - Understanding class components helps understand React's evolution
> - Many legacy codebases still use class components
> - Deeper understanding of React's internal workings
> - Better debugging skills
> - Appreciation for why hooks were created

---

## Importance of Lifecycle Methods

### Why Lifecycle Methods Were Introduced?

What is the importance/use of lifecycle methods? Or, why even lifecycle methods were introduced originally? What was the need for it?

#### The Problem They Solved

Since react app uses client side routing or it is a SPA (Single Page Application), which means it doesn't reload to showcase the updated data onto the DOM. It just replaces the component onto the DOM which makes SPAs faster and performant.

Since react prevents the reloading of Page, we won't be able to make an API call to server and request data to showcase the updated state of our app.

**Without Lifecycle Methods:**

```
Component renders → User sees UI → No way to fetch data!
```

**With Lifecycle Methods:**

```
Component renders → componentDidMount runs → API call → Update state → Re-render with data
```

---

### The Core Need

That's why the lifecycle methods exist which runs at their respective time which serves their respective purpose and due to them we can make API calls to showcase the updated state of our app.

**Lifecycle Methods Enable:**

1. **Data Fetching:**
    
    ```jsx
    componentDidMount() {
      this.fetchData();  // Load data after component mounts
    }
    ```
    
2. **Responding to Changes:**
    
    ```jsx
    componentDidUpdate(prevProps) {
      if (prevProps.userId !== this.props.userId) {
        this.fetchData(this.props.userId);  // Fetch new data
      }
    }
    ```
    
3. **Cleanup:**
    
    ```jsx
    componentWillUnmount() {
      this.cancelRequests();  // Clean up before component removed
    }
    ```
    

---

### Why They Were Critical

**In SPAs:**

- No page reloads
- Need programmatic way to fetch data
- Need to respond to state/prop changes
- Need to clean up resources

**Lifecycle methods provided:**

- Predictable timing (when to run code)
- Clear phases (mount, update, unmount)
- Hooks into React's rendering process
- Way to synchronize with external systems

---

## Summary

> [!summary] Key Takeaways
> 
> - **Class components** use lifecycle methods for different phases
> - **Mounting order**: Constructor → Render → ComponentDidMount
> - **Update order**: Render → ComponentDidUpdate
> - **Unmounting**: ComponentWillUnmount
> - **Parent-child mounting**: Parent renders first, but children mount first
> - **Parent-child unmounting**: Parent unmounts first, then children
> - **React batches** render and commit phases for performance
> - **useEffect is NOT** a wrapper around lifecycle methods (rewritten from scratch)
> - **Functional components** provide better DX without requiring lifecycle knowledge
> - **Lifecycle methods** were critical for SPAs to fetch data without page reloads

### Lifecycle Method Cheat Sheet

|Lifecycle Method|Phase|Common Uses|
|---|---|---|
|`constructor()`|Mounting|Initialize state, bind methods|
|`render()`|Mounting/Updating|Return JSX|
|`componentDidMount()`|Mounting|API calls, subscriptions|
|`componentDidUpdate()`|Updating|Respond to prop/state changes|
|`componentWillUnmount()`|Unmounting|Cleanup, cancel requests|

### useEffect Equivalents

|Class Method|Functional Equivalent|
|---|---|
|`componentDidMount()`|`useEffect(() => { ... }, [])`|
|`componentDidUpdate()`|`useEffect(() => { ... }, [deps])`|
|`componentWillUnmount()`|`useEffect(() => { return () => {...} }, [])`|

---

## Next topic: [[Optimizing our App]]