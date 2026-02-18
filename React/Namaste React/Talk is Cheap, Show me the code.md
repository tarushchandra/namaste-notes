# Props, Keys, Reconciliation & React Fiber

## Table of Contents

- [[#Building a Food Ordering App]]
- [[#Props - Making Components Generic]]
- [[#Key Prop and Its Importance]]
- [[#Why Not Use Index as Key]]
- [[#Config Driven UI]]
- [[#Reconciliation Process]]
- [[#React Fiber Algorithm]]

---

## Building a Food Ordering App

### Planning Phase

Before start building it, we should plan the architecture of our app.

### Development Approach

1. **Break your UI into different components**
    
    - Header
    - Body
    - Footer
2. **Start Coding**
    
    - Build components one by one
    - Use props to make components reusable
    - Render multiple components using map function
3. **Key Concepts to Remember**
    
    - Props for component customization
    - Key prop for list rendering
    - Config driven UI (UI is a function of data)

---

## Props - Making Components Generic

### What are Props?

A JS Object which is passed to a component to make that component generic.

**Or**

When a component (JS function) is called, props object is passed as a parameter to it which is used to create react elements with the information stored in props object.

### Props Example

#### JSX Code (What We Write)

```jsx
const Card = (props) => {
  return (
    <div>
      <h1>{props.heading}</h1>
      <h1>{props.title}</h1>
    </div>
  )
}

<Card heading="abc" title="xyz" />
```

**Key Points:**

- Props is an object: `{heading: "abc", title: "xyz"}`
- Passed as parameter to component function
- Accessed using dot notation: `props.heading`, `props.title`

---

#### Transpiled Code (What Babel Converts)

When Babel transpiled this code:

```javascript
const Card = (props) => {
  return (
    React.createElement("div", {}, [
      React.createElement("h1", {}, props.heading),
      React.createElement("h1", {}, props.title)
    ])
  )
}

Card({heading: "abc", title: "xyz"})
```

> [!info] Props Under the Hood Notice how `<Card heading="abc" title="xyz" />` becomes `Card({heading: "abc", title: "xyz"})`. The JSX attributes are converted into an object and passed as a function argument.

---

## Key Prop and Its Importance

### What is Key Prop?

Key prop is used when there are multiple react elements dynamically rendered. It is used to uniquely identify every element so, that react exactly knows which elements are added, modified or removed.

### Performance Benefits

It provides react a performance boost in reconciliation.

#### With Unique Key Prop ✅

When we provide unique key prop for every element, and if some new element has to be rendered, since react identified every element uniquely, so it will only render that particular element.

**Example:**

```jsx
{restaurants.map((restaurant) => (
  <RestaurantCard 
    key={restaurant.id}  // Unique identifier
    data={restaurant} 
  />
))}
```

**What happens when new element is added:**

- React identifies existing elements by their keys
- Only the new element is rendered
- Existing elements remain untouched
- ⚡ **Performance: Optimal**

---

#### Without Unique Key Prop ❌

When we did not provide unique key prop, then react won't be able to uniquely identify other elements, and if some new react element needs to be rendered in future, then all the react elements in that array will be rendered again which comes with a performance loss.

**Example:**

```jsx
{restaurants.map((restaurant) => (
  <RestaurantCard 
    // No key prop
    data={restaurant} 
  />
))}
```

**What happens when new element is added:**

- React cannot differentiate between elements
- **All elements re-rendered** (even unchanged ones)
- 🐌 **Performance: Poor**

> [!warning] Always Provide Unique Keys Without keys, React has to re-render all elements in the list, causing unnecessary performance overhead.

---

## Why Not Use Index as Key?

We should not use indexes as key prop because if some elements are added or removed from the array, indexes gets manipulated accordingly and data might not get rendered on the screen as we expected it to be.

React won't be able to uniquely identify all the react elements, which leads to inconsistency in rendering.

### The Problem with Index as Key

**Example Scenario:**

**Initial State:**

```jsx
// Array: ['Apple', 'Banana', 'Cherry']
items.map((item, index) => <Item key={index} name={item} />)

// Keys assigned:
// Apple -> key=0
// Banana -> key=1
// Cherry -> key=2
```

**After Adding Item at Beginning:**

```jsx
// Array: ['Mango', 'Apple', 'Banana', 'Cherry']
items.map((item, index) => <Item key={index} name={item} />)

// Keys assigned:
// Mango -> key=0   (was Apple before!)
// Apple -> key=1   (was Banana before!)
// Banana -> key=2  (was Cherry before!)
// Cherry -> key=3  (new key)
```

> [!danger] The Issue All keys have changed even though only one item was added! React thinks all items changed and re-renders everything, potentially causing:
> 
> - Lost form input values
> - Lost component state
> - Incorrect animations
> - Performance issues

### When Index as Key is Acceptable

Only use index as key when **ALL** of these conditions are true:

- Items will never be reordered
- Items will never be deleted
- Items will never be added in the middle
- The list is static and never changes

> [!tip] Best Practice Always use a unique, stable identifier (like database ID) as the key prop. If your data doesn't have one, consider adding a unique ID when fetching the data.

---

## Config Driven UI

> [!info] Core Concept **Config Driven UI** means UI is a function of data.

The UI components and their behavior are determined by configuration data rather than hardcoded logic.

**Benefits:**

- Easy to modify UI by changing config
- No code changes needed for UI updates
- Centralized control over UI elements
- Dynamic and flexible interfaces

**Example:**

```jsx
// Config data
const menuConfig = [
  { id: 1, name: 'Home', path: '/' },
  { id: 2, name: 'About', path: '/about' },
  { id: 3, name: 'Contact', path: '/contact' }
];

// UI driven by config
{menuConfig.map((item) => (
  <MenuItem key={item.id} name={item.name} path={item.path} />
))}
```

---

## Reconciliation Process

### Definition

The process of comparing and finding the differences in virtual DOM state 1 and virtual DOM state 2, and then converting those differences (react elements) into DOM elements and updating the Actual DOM by replacing those differences from the virtual DOM state 2 and finally updating the states of virtual DOM 1 and virtual DOM 2.

**Or**

The process by which react updates the actual DOM with the help of virtual DOM.

### How Reconciliation Works

```mermaid
graph TD
    A[State Change] --> B[Create New Virtual DOM - State 2]
    B --> C[Compare with Old Virtual DOM - State 1]
    C --> D[Find Differences - Diffing Algorithm]
    D --> E[Convert Differences to DOM Elements]
    E --> F[Update Actual DOM - Replace Changed Elements]
    F --> G[Update Virtual DOM State 1 = State 2]
```

**Step-by-step:**

1. Something triggers a re-render (state change, props change)
2. React creates new Virtual DOM (State 2)
3. Compares new Virtual DOM with old Virtual DOM (State 1)
4. Identifies differences between them
5. Converts only the differences into actual DOM elements
6. Replaces changed elements in Actual DOM
7. Updates Virtual DOM states

> [!success] Performance Advantage React only updates what changed, not the entire DOM. This makes updates extremely efficient.

---

## React Fiber Algorithm

### What is React Fiber?

This is the core algorithm which performs reconciliation. It is a newer version of the reconciliation algorithm which performs rendering tasks **asynchronously**.

### The Old Way: Stack Reconciliation

Earlier stack reconciliation algorithm was used which performs all the tasks **synchronously** which doesn't provide a good user experience.

**The Problem:**

Because suppose a user is waiting for the data to be returned by the backend, until then, all we can do is wait till that data is not returned from the server. We cannot indicate user by doing some sort of animation since this is a sync operation.

**Issues with Synchronous Rendering:**

- ❌ Blocking operations
- ❌ No animations during loading
- ❌ UI freezes
- ❌ Poor user experience
- ❌ Cannot prioritize urgent updates

---

### The New Way: React Fiber (Asynchronous)

But after react fiber, react has got some really good features, since this algorithm performs tasks **asynchronously**. Means user doesn't need to wait for the data to be returned.

For the time being, data is being returned, we can show some animations and when data arrives, we can directly render the data on the web page. It improves the User experience in many good ways.

### Benefits of React Fiber

|Feature|Stack Reconciliation|React Fiber|
|---|---|---|
|**Execution**|Synchronous|Asynchronous|
|**Animations**|❌ Blocked during updates|✅ Smooth animations|
|**Interruptibility**|❌ Cannot pause|✅ Can pause and resume|
|**Priority**|❌ All updates equal|✅ Priority-based updates|
|**User Experience**|🐌 Can freeze|⚡ Always responsive|

### Key Features of React Fiber

#### 1. **Asynchronous Rendering**

Tasks can be performed in the background without blocking the UI.

#### 2. **Work can be Paused and Resumed**

React can start rendering, pause if something more urgent comes up, and resume later.

#### 3. **Priority to Different Updates**

- High priority: User interactions (clicks, typing)
- Low priority: Data fetching, off-screen content

#### 4. **Better User Experience**

```jsx
// While data is loading
<Spinner />  // Can show animation

// When data arrives
<RestaurantList data={restaurants} />  // Render data
```

> [!success] React Fiber Impact React Fiber transformed React from a library that could freeze during updates to one that feels smooth and responsive, even with complex updates happening in the background.

---

## Summary

> [!summary] Key Takeaways
> 
> - **Props** are objects passed to components to make them generic and reusable
> - **Key prop** is essential for uniquely identifying elements in lists for optimal reconciliation
> - **Never use index as key** when list can be reordered, added to, or items removed
> - **Config Driven UI** makes interfaces dynamic and controlled by data
> - **Reconciliation** is the process of updating the DOM efficiently using Virtual DOM comparison
> - **React Fiber** enables asynchronous rendering, making React apps smooth and responsive

### Best Practices Checklist

- ✅ Break UI into small, reusable components
- ✅ Pass data through props
- ✅ Always provide unique keys for list items
- ✅ Use stable IDs (not indexes) as keys
- ✅ Let data drive your UI configuration
- ✅ Trust React's reconciliation for performance
- ✅ Leverage React Fiber's async capabilities for better UX

---

## Next topic: [[Let's get Hooked]]