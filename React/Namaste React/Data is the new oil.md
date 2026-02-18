# React Advanced Concepts

## 📋 Table of Contents

- [[#Higher Order Components]]
- [[#State Management Patterns]]
- [[#React Context]]
- [[#Performance Considerations]]

---

##  Higher Order Components

### Definition

> **Higher Order Components (HOCs)** are JavaScript functions that take a component as input and return an enhanced component as output.

### Key Characteristics

- Similar to **higher order functions** in JavaScript
- Adds functionality/features to existing components
- Returns a new component with enhanced capabilities

### Practical Example: Promoted Restaurant Card

```javascript
// Original Component
const RestaurantCard = ({ restaurant }) => {
  return <div>{restaurant.name}</div>
}

// HOC that adds "Promoted" label
const withPromotedLabel = (Component) => {
  return (props) => {
    return (
      <div>
        <label>Promoted</label>
        <Component {...props} />
      </div>
    )
  }
}

// Enhanced Component
const PromotedRestaurantCard = withPromotedLabel(RestaurantCard)

// Conditional Rendering
{restaurant.isPromoted ? 
  <PromotedRestaurantCard restaurant={restaurant} /> : 
  <RestaurantCard restaurant={restaurant} />
}
```

**Use Case**: Wrapping existing components with additional features without modifying original code.

---

##  State Management Patterns

### Accordion Implementation Example

#### Stage 1: Uncontrolled Components

Each accordion item manages its own state independently.

```javascript
const AccordionItem = ({ title, content }) => {
  const [isOpen, setIsOpen] = useState(false)
  
  return (
    <div>
      <h3 onClick={() => setIsOpen(!isOpen)}>{title}</h3>
      {isOpen && <div>{content}</div>}
    </div>
  )
}
```

**Characteristics**:

- ✅ Simple to implement
- ✅ Component is self-sufficient
- ❌ No awareness of other accordion items
- ❌ Can't implement "only one open at a time" feature

#### Stage 2: Controlled Components

State is lifted to parent component for coordination.

```javascript
const AccordionContainer = ({ items }) => {
  const [openIndex, setOpenIndex] = useState(null)
  
  return (
    <div>
      {items.map((item, index) => (
        <AccordionItem
          key={index}
          title={item.title}
          content={item.content}
          isOpen={openIndex === index}
          onToggle={() => setOpenIndex(index === openIndex ? null : index)}
        />
      ))}
    </div>
  )
}

const AccordionItem = ({ title, content, isOpen, onToggle }) => {
  return (
    <div>
      <h3 onClick={onToggle}>{title}</h3>
      {isOpen && <div>{content}</div>}
    </div>
  )
}
```

**Characteristics**:

- ✅ Coordinated behavior across items
- ✅ Parent controls rendering logic
- ✅ Single source of truth
- ⚠️ More complex but more powerful

---

## 🎭 Controlled vs Uncontrolled Components

|Aspect|Uncontrolled|Controlled|
|---|---|---|
|**State Location**|Component's local state|Parent's state|
|**Rendering Control**|Self-managed|Parent-managed|
|**Coordination**|Independent|Coordinated|
|**Complexity**|Simpler|More complex|
|**Use Case**|Simple, isolated features|Interdependent features|

> [!tip] **Note**: All components are technically "controlled" by parents (parent must render for child to render), but we specifically use this term when the **major rendering logic** is controlled by the parent.

### Lifting State Up

**Problem**: When components need to be aware of each other's state.

**Solution**: Move state to the nearest common ancestor.

```
Before (Uncontrolled):          After (Controlled):
┌─────────────┐                 ┌─────────────┐
│   Parent    │                 │   Parent    │ ← State lives here
└─────────────┘                 │  [state]    │
       │                        └─────────────┘
   ┌───┴───┐                        │
   │   │   │                    ┌───┴───┐
 ┌─┴─┐ ┌─┴─┐                   │   │   │
 │ A │ │ B │                   ┌─┴─┐ ┌─┴─┐
 │[s]│ │[s]│                   │ A │ │ B │ ← Receive state as props
 └───┘ └───┘                   └───┘ └───┘
```

---

##  React Context

### What is React Context?

> [!info] **React Context** provides a way to share data across the entire component tree without passing props manually at every level.

### Core Concepts

#### 1. Creating Context

```javascript
import { createContext } from 'react'

const UserContext = createContext({
  user: null,  // Default value
  theme: 'light'
})
```

#### 2. Context Provider

Wraps the component tree and provides data.

```javascript
const App = () => {
  const [user, setUser] = useState({ name: 'John' })
  
  return (
    <UserContext.Provider value={{ user, setUser }}>
      <ComponentTree />
    </UserContext.Provider>
  )
}
```

#### 3. Consuming Context

**Method 1: useContext Hook** (Functional Components)

```javascript
import { useContext } from 'react'

const Profile = () => {
  const { user } = useContext(UserContext)
  return <div>{user.name}</div>
}
```

**Method 2: Context.Consumer** (Class Components)

```javascript
<UserContext.Consumer>
  {({ user }) => <div>{user.name}</div>}
</UserContext.Consumer>
```

### Advanced Features

#### Nested Providers

```javascript
<ThemeContext.Provider value="dark">
  <App />
  <ThemeContext.Provider value="light">
    <Section />  {/* This will use "light" */}
  </ThemeContext.Provider>
</ThemeContext.Provider>
```

**Rule**: Components use the value from the **nearest Provider** in the hierarchy.

#### Default Values

```javascript
const ThemeContext = createContext('light')  // Default

// Component NOT wrapped in Provider
const Button = () => {
  const theme = useContext(ThemeContext)  // Gets 'light'
  return <button>{theme}</button>
}
```

---

## Performance Considerations

### Context Re-rendering Behavior

#### When Context State Updates

```
Context.Provider (state updated)
         │
         ├─ Component A (uses context) ← RE-RENDERS ✓
         │   ├─ Child A1 ← RE-RENDERS (parent re-rendered)
         │   └─ Child A2 ← RE-RENDERS (parent re-rendered)
         │
         ├─ Component B (doesn't use context) ← NO RE-RENDER ✗
         │   └─ Child B1 ← NO RE-RENDER
         │
         └─ Component C (uses context) ← RE-RENDERS ✓
             └─ Child C1 ← RE-RENDERS (parent re-rendered)
```

#### Critical Rules

1. **Provider Exception**: Context.Provider does NOT re-render all children
    
    - Only re-renders components that call `useContext()`
    - Performance optimization by React
2. **Component Re-render**: If a component re-renders, ALL its children re-render
    
    - Applies to regular components
    - Does NOT apply to Context.Provider
3. **Context Usage Trigger**: Component re-renders if:
    
    - ✅ It calls `useContext()` for the updated context
    - ✅ Even if it doesn't use the updated state variable
    - ✅ Even if the value isn't in JSX
    - ❌ It doesn't call `useContext()` at all

### Performance Issues

#### Problem Scenario

```javascript
const MyComponent = () => {
  const { unusedValue, anotherValue } = useContext(MyContext)
  // Only uses 'anotherValue', but re-renders when 'unusedValue' changes!
  
  return <div>{anotherValue}</div>
}
```

**Issue**: Component re-renders for ANY context state change, even if it doesn't use that specific value.

**Cascading Effect**: If the component has children, they ALL re-render too.

---
## 🎯 Best Practices

### ✅ When to Use Context

- Theme management (dark/light mode)
- User authentication state
- Localization/language settings
- Small to medium-sized applications
- Infrequently changing data

### ❌ When to Avoid Context

- Large-scale applications with frequent updates
- Complex state with many interconnected pieces
- Performance-critical applications
- When components need fine-grained state control

### Alternatives for Large Apps

- **Redux** - More predictable state updates
- **Zustand** - Lightweight state management
- **Jotai** - Atomic state management
- **Recoil** - Fine-grained re-rendering control

---

## 🔑 Key Takeaways

1. **HOCs** add functionality to components without modification
2. **Lifting state up** enables component coordination
3. **Controlled components** have rendering logic managed by parents
4. **Context** solves prop drilling but has performance trade-offs
5. **Context re-renders** are selective but trigger child re-renders
6. **Custom hooks** provide better performance for extracted state
7. Choose state management based on **app size and complexity**

---

## 📝 Problems Solved by Context

### Prop Drilling Issues

**Before Context:**

```javascript
<App>
  <Header user={user}>
    <Nav user={user}>
      <Profile user={user} />  {/* Finally used here! */}
    </Nav>
  </Header>
</App>
```

**Problems**:

- 🔴 Unnecessary re-renders of intermediate components
- 🔴 Maintenance nightmare when component structure changes
- 🔴 Props passed through components that don't use them

**After Context:**

```javascript
<UserContext.Provider value={user}>
  <App>
    <Header>
      <Nav>
        <Profile />  {/* Directly accesses context */}
      </Nav>
    </Header>
  </App>
</UserContext.Provider>
```

**Benefits**:

- ✅ No prop drilling
- ✅ Cleaner component interfaces
- ✅ Easier refactoring

---

## Next topic: [[Let's build our Store]]