# App Optimization - Custom Hooks & Lazy Loading

## Table of Contents

- [[#Custom Hooks]]
    - [[#What Are Custom Hooks]]
    - [[#Single Responsibility Principle]]
    - [[#Benefits of Custom Hooks]]
    - [[#How Custom Hooks Work]]
    - [[#Why "use" Prefix]]
- [[#Lazy Loading]]
    - [[#What is Lazy Loading]]
    - [[#Different Names]]
    - [[#Implementation Behind the Scenes]]
    - [[#Benefits of Lazy Loading]]
    - [[#React.Suspense]]

---

## Two Major Optimization Topics

There are 2 major topics covered in this video to optimize our App:

1. **Custom hooks** - Code modularity and reusability
2. **Lazy loading of components** - Performance optimization

---

## Custom Hooks

### What Are Custom Hooks?

Custom hooks are the normal JS function which are made by the developer, unlike useState and useEffect which are provided by the React.

Custom hooks are used when we want to abstract away our react logic into a single function to make our code modular.

Generally custom hooks contains the react stateful logic, so that the component in which this custom hook is called, should only be concerned with returning the JSX (rendering the component), nothing more than that. It also makes code much more readable and more maintainable.

**Example: Without Custom Hook**

```jsx
const RestaurantMenu = () => {
  const [restaurant, setRestaurant] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    fetchRestaurantData();
  }, []);
  
  const fetchRestaurantData = async () => {
    setLoading(true);
    const response = await fetch(`/api/restaurant/${id}`);
    const data = await response.json();
    setRestaurant(data);
    setLoading(false);
  };
  
  if (loading) return <Shimmer />;
  
  return (
    <div>
      <h1>{restaurant.name}</h1>
      <p>{restaurant.description}</p>
    </div>
  );
};
```

**Problems:**

- Component doing two things: fetching data AND rendering UI
- Not reusable logic
- Harder to test
- Less readable

---

**Example: With Custom Hook**

```jsx
// Custom Hook
const useRestaurantData = (id) => {
  const [restaurant, setRestaurant] = useState(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    const fetchRestaurantData = async () => {
      setLoading(true);
      const response = await fetch(`/api/restaurant/${id}`);
      const data = await response.json();
      setRestaurant(data);
      setLoading(false);
    };
    
    fetchRestaurantData();
  }, [id]);
  
  return { restaurant, loading };
};

// Component
const RestaurantMenu = () => {
  const { restaurant, loading } = useRestaurantData(id);
  
  if (loading) return <Shimmer />;
  
  return (
    <div>
      <h1>{restaurant.name}</h1>
      <p>{restaurant.description}</p>
    </div>
  );
};
```

**Benefits:**

- ✅ Component only responsible for rendering
- ✅ Data fetching logic reusable
- ✅ Easy to test separately
- ✅ Much more readable

---

### Single Responsibility Principle

Single Responsibility principle is a fundamental concept in computer science, which emphasizes on separation of concerns.

#### Definition

Meaning, every module should be responsible for doing only its job. It should not be worried about more than its respective job.

**Or**

Every Module in our codebase should be having a single responsibility of completing its own task without worrying about other modules.

#### Benefits

It makes the codebase more:

- ✅ **Readable** - Easy to understand what each module does
- ✅ **Modular** - Independent, reusable pieces
- ✅ **Maintainable** - Easy to update or fix
- ✅ **Testable** - Easy to write tests

#### Why More Testable?

It makes it more testable because if we get any random bug, instead of us searching down the whole component tree, we can directly write test cases for that particular module, and if any bug or error occurs, we can get instant notification of which component is failing the test case and further we can resolve the bug very easily if we incorporate modularity in our codebase.

**Example:**

```jsx
// ❌ Hard to Test - Component doing everything
const UserProfile = () => {
  // 50 lines of data fetching logic
  // 30 lines of data processing logic
  // 40 lines of UI rendering logic
  // Bug could be anywhere!
};

// ✅ Easy to Test - Separated concerns
const useUserData = () => { /* data fetching */ };
const useProcessedData = (data) => { /* processing */ };
const UserProfile = () => { /* just UI */ };

// Now can test each part independently!
```

---

### Benefits of Using Custom Hooks

It makes our code more readable, more modular, more maintainable and more testable.

#### Example Scenario

For Example - Suppose if our component is responsible for doing 2 tasks: **fetching data** and **display that data** onto the UI.

**Solution:**

Then in this case, we can simply abstract away the fetching data logic into a custom hook and now our component will be only responsible for displaying the data onto the UI.

This way:

- 🎯 Custom hook is responsible for **fetching data**
- 🎯 Component is responsible for **rendering the JSX**

This makes our code clean and modular.

**Real-World Example:**

```jsx
// Custom Hooks
const useOnlineStatus = () => {
  const [isOnline, setIsOnline] = useState(true);
  
  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);
    
    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);
    
    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);
  
  return isOnline;
};

const useWindowSize = () => {
  const [size, setSize] = useState({ width: window.innerWidth, height: window.innerHeight });
  
  useEffect(() => {
    const handleResize = () => {
      setSize({ width: window.innerWidth, height: window.innerHeight });
    };
    
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);
  
  return size;
};

// Component - Just uses the hooks and renders
const Dashboard = () => {
  const isOnline = useOnlineStatus();
  const { width } = useWindowSize();
  
  return (
    <div>
      {!isOnline && <p>You are offline!</p>}
      <p>Screen width: {width}px</p>
    </div>
  );
};
```

---

### How Custom Hooks Work

#### What Happens to the Component Using Custom Hook?

Abstracting away the react logic inside custom hook is same as writing the same code inside the local scope of the component because when the custom hook will be called, it will anyhow has to store the state variables and attach it to that particular component, so that whenever the state of this variable updates, this component can be re-rendered.

**Key Points:**

1. **State Attachment:**
    
    - Custom hooks generally contains stateful react logic meaning they generally contains their own local state variables
    - When updated, will trigger this functional component to get re-rendered in which this custom hook is being called
2. **Re-rendering:**
    
    - Re-rendering means calling the functional component once again
3. **Lifecycle Methods:**
    
    - All the functionalities of lifecycle methods will be written inside the useEffect hook which can also be abstracted away inside the custom hook
    - Since this custom hook is attached to the component, when the component gets mounted onto the DOM, then the componentDidMount will run, so componentDidUpdate and componentWillUnmount which are present inside the useEffect which is present inside the custom hook

**Visual Representation:**

```
Component calls Custom Hook
        ↓
Custom Hook creates state variables
        ↓
State variables attached to Component
        ↓
State updates in Custom Hook
        ↓
Component re-renders
        ↓
useEffect in Custom Hook follows component lifecycle
```

> [!important] Same as Local Code Writing logic in a custom hook is functionally the same as writing it directly in the component. The hook's state and effects are bound to the component that calls it.

---

### Why "use" Prefix?

Why custom hooks also starts with the word "use"?

#### It's a Convention

It just a convention React community follows.

Custom hooks works even without writing "use" because at the end of the day, custom hooks are nothing but just plain JS functions.

But some linters like ESLint gives error if we don't put "use", because it is widely accepted in the react projects and community.

#### Benefits of Convention

It also kinda increase the readability of the code. Like we can be sure that if a function starting with "use" is there, it is custom hook and custom hooks contains react stateful logic.

**Examples:**

```jsx
// ✅ GOOD - Follows convention
const useUserData = () => { /* ... */ };
const useFetchData = () => { /* ... */ };
const useWindowSize = () => { /* ... */ };

// ❌ BAD - Doesn't follow convention (ESLint error)
const getUserData = () => { /* ... */ };
const fetchData = () => { /* ... */ };
const windowSize = () => { /* ... */ };
```

> [!tip] Naming Convention Always prefix custom hooks with "use" to:
> 
> - Follow community standards
> - Pass ESLint checks
> - Make code more readable
> - Signal that it contains React stateful logic

---

## Lazy Loading

### What is Lazy Loading?

Lazy loading is when any piece of code is loaded on demand.

Means some piece of code will be loaded onto the browser only when there's requirement of it instead of loading our whole codebase at once.

**Example:**

```jsx
// Without Lazy Loading - All loaded upfront
import Home from './Home';
import About from './About';
import Contact from './Contact';
import HugeComponent from './HugeComponent';  // Loaded even if never used!

// With Lazy Loading - Loaded only when needed
const Home = lazy(() => import('./Home'));
const About = lazy(() => import('./About'));
const Contact = lazy(() => import('./Contact'));
const HugeComponent = lazy(() => import('./HugeComponent'));  // Loaded only when accessed!
```

---

### Different Names of Lazy Loading

Lazy loading is also known by these names:

- **Chunking**
- **Code Splitting**
- **Dynamic Bundling**
- **On Demand Loading**
- **Dynamic Import**

All these terms refer to the same concept!

---

### Implementation Behind the Scenes

#### The Bundling Process

Basically the process starts with the bundler like Parcel, Webpack, Vite, Snowpack, etc.

**Normal Bundling Flow:**

```mermaid
graph LR
    A[Source Files] --> B[Bundler]
    B --> C[Single bundle.js]
    C --> D[Browser Downloads]
    D --> E[JS Engine Executes]
    E --> F[Display Content]
```

1. The bundler bundles our whole codebase and create a optimized version of our codebase in separate JS file which is then shipped to the browser
    
2. The file is downloaded by the browser (a JS runtime environment) and then that particular file is executed by the JS Engine and after successful execution, the content is displayed onto the DOM / Web Page / Screen
    
3. Now, by default bundler bundles our whole codebase and shipped it to the browser as a single JS file which is also called **bundle.js** file
    
4. This bundle.js file is the file that contains the minified version of our whole codebase
    

---

#### Problems with Single Bundle File

Though this is a good approach but bundling our whole codebase has 2 major drawbacks:

1. **Large File Size:**
    
    - It creates a really big bundle file which requires significant amount of time to be downloaded by the browser
2. **Unused Code:**
    
    - It also contains the code of that part of the application which might not even be clicked by the user
    - In this case, there is no point of sending that part of application to the bundle file

**What We Save with Lazy Loading:**

It saves 2 things:

- ✅ **Firstly**, the bundle file size reduced due to which this file can be downloaded by the browser much faster
- ✅ **Secondly**, we are saving memory on the user's (client) machine since now only that piece of code is taking up the memory of the client machine which is actually required to run the displayed content onto the browser

---

#### Two Approaches Comparison

Now, we can do 2 things:

**First Method:** Fetch the bundle file (whole codebase bundled) **Second Method:** Fetch the individual files (whole codebase)

##### Method 1: Single Bundle File

```
Browser → Download 1 large file (5MB) → Execute all
```

**Problems:**

- ❌ Very large file size (slow download)
- ❌ Contains unused code
- ❌ High memory usage

**Benefits:**

- ✅ Single HTTP request
- ✅ Fast execution once downloaded

---

##### Method 2: Individual Files

```
Browser → Download file 1 → Download file 2 → Download file 3 → ... → Download file 100
```

**Problems:**

- ❌ Not very practical to make API call to fetch every file (component)
- ❌ Making API call to fetch every single individual file requires a lot of more time
- ❌ If thousands of users are concurrently present on the website, first method will make thousands of requests but in the second method, there will be lakhs of requests made to the server

**Benefits:**

- ✅ Only download what's needed
- ✅ Smaller individual downloads

> [!important] Neither is Optimal First method, have its own problems discussed above. Second method, have its own set of problems. Other than the 2 problems of first method, the first method still outperforms the second method.

---

#### The Solution: Lazy Loading (Best of Both Worlds)

We need something, that is kind of best of both worlds, which can minimize the bundle file size as well as minimize the number of API calls made to the server. (Something that is in the middle of the first method and the second method).

**That's what lazy loading of components is.**

We ship bundle files of our app in **smaller chunks** which is only responsible for doing its job and displaying its respective content onto the browser.

**Lazy Loading Flow:**

```mermaid
graph TD
    A[Source Code] --> B[Bundler]
    B --> C[Main Bundle - 500KB]
    B --> D[About Chunk - 50KB]
    B --> E[Contact Chunk - 30KB]
    B --> F[Admin Chunk - 200KB]
    C --> G[Browser Loads Main]
    G --> H{User Clicks About?}
    H -->|Yes| I[Download About Chunk]
    H -->|No| J[Don't Download]
```

**How It Works:**

**In Development Server:**

- Bundler defers the bundling of other routes, small apps of our big app
- So that our dev server can run more faster

**In Production Server:**

- Bundler sends the reference to our whole codebase
- When there's some piece of code that is required to display the content, it quickly requests those files
- Those files will be downloaded by the browser
- Respective content will be displayed onto the browser

---

#### Example Implementation

```jsx
import { lazy, Suspense } from 'react';

// Main bundle includes these
import Home from './Home';
import Header from './Header';

// Lazy loaded - separate chunks
const About = lazy(() => import('./About'));          // about.chunk.js
const Contact = lazy(() => import('./Contact'));      // contact.chunk.js
const Admin = lazy(() => import('./Admin'));          // admin.chunk.js

const App = () => {
  return (
    <Router>
      <Header />  {/* Always loaded */}
      <Routes>
        <Route path="/" element={<Home />} />  {/* Always loaded */}
        
        <Route 
          path="/about" 
          element={
            <Suspense fallback={<Shimmer />}>
              <About />  {/* Loaded only when user visits /about */}
            </Suspense>
          } 
        />
        
        <Route 
          path="/contact" 
          element={
            <Suspense fallback={<Shimmer />}>
              <Contact />  {/* Loaded only when user visits /contact */}
            </Suspense>
          } 
        />
      </Routes>
    </Router>
  );
};
```

**Bundle Structure:**

```
Initial Load:
├── main.bundle.js (500KB)     ← Loaded immediately
│   ├── App
│   ├── Home
│   ├── Header
│   └── Router

On Demand:
├── about.chunk.js (50KB)      ← Loaded when /about accessed
├── contact.chunk.js (30KB)    ← Loaded when /contact accessed
└── admin.chunk.js (200KB)     ← Loaded when /admin accessed
```

---

### Benefits of Lazy Loading

> [!success] Performance Improvements Lazy loading provides significant performance benefits through smaller initial bundles and on-demand code loading.

**Benefits:**

1. **Faster Initial Load**
    
    - Smaller main bundle downloads faster
    - User sees content sooner
2. **Reduced Memory Usage**
    
    - Only loads code that's actually used
    - Saves client machine memory
3. **Better Performance**
    
    - Less JavaScript to parse initially
    - Faster Time to Interactive (TTI)
4. **Improved User Experience**
    
    - App feels faster
    - Progressive loading
5. **Optimized Resource Usage**
    
    - Server handles fewer large requests
    - Better bandwidth utilization

**Performance Comparison:**

|Metric|Without Lazy Loading|With Lazy Loading|
|---|---|---|
|**Initial Bundle**|5 MB|500 KB|
|**Initial Load Time**|10 seconds|2 seconds|
|**Time to Interactive**|12 seconds|3 seconds|
|**Memory Usage**|High (all code loaded)|Low (only used code)|
|**Unused Code**|70% loaded but unused|0% (loaded on demand)|

---

### React.Suspense

#### What is React.Suspense?

There is some amount of time that is required to download those bundle files and for that particular time, react will try to render a component that comes under Suspense fallback and when those files are successfully downloaded by the browser, then the fallback component will be replaced by the actual component which has been downloaded from the network.

**Purpose:**

- Show loading UI while lazy component is downloading
- Graceful user experience during code splitting
- Prevents blank screen or errors

---

#### How Suspense Works

```mermaid
graph TD
    A[User Navigates to /about] --> B{Is About.js Downloaded?}
    B -->|No| C[Show Suspense Fallback]
    C --> D[Download about.chunk.js]
    D --> E[Replace Fallback with About Component]
    B -->|Yes| F[Show About Component Directly]
```

**Flow:**

1. User navigates to lazy-loaded route
2. React checks if component code is available
3. If not available:
    - Show Suspense fallback (loading UI)
    - Download component chunk
    - Once downloaded, replace fallback with actual component
4. If available (already downloaded):
    - Show component immediately

---

#### Suspense Implementation

```jsx
import { lazy, Suspense } from 'react';

const About = lazy(() => import('./About'));

const App = () => {
  return (
    <Suspense fallback={<div>Loading About page...</div>}>
      <About />
    </Suspense>
  );
};
```

**Better Fallback UI:**

```jsx
const LoadingSpinner = () => (
  <div style={{ textAlign: 'center', padding: '50px' }}>
    <div className="spinner"></div>
    <p>Loading...</p>
  </div>
);

const App = () => {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <About />
    </Suspense>
  );
};
```

**Multiple Lazy Components:**

```jsx
<Suspense fallback={<Shimmer />}>
  <Routes>
    <Route path="/about" element={<About />} />
    <Route path="/contact" element={<Contact />} />
    <Route path="/profile" element={<Profile />} />
  </Routes>
</Suspense>
```

---

#### Suspense Best Practices

> [!tip] Fallback UI Guidelines
> 
> - Keep fallback UI simple and fast to render
> - Match the layout of the actual component (prevent layout shift)
> - Show meaningful loading indicators
> - Don't nest Suspense unnecessarily

**Good Fallback Examples:**

```jsx
// ✅ Skeleton matching actual layout
<Suspense fallback={<RestaurantCardSkeleton />}>
  <RestaurantCard />
</Suspense>

// ✅ Shimmer UI
<Suspense fallback={<Shimmer />}>
  <RestaurantList />
</Suspense>

// ✅ Loading spinner with message
<Suspense fallback={<LoadingSpinner message="Loading menu..." />}>
  <RestaurantMenu />
</Suspense>
```

**Bad Fallback Examples:**

```jsx
// ❌ Too simple (jarring experience)
<Suspense fallback={<div>Loading...</div>}>
  <ComplexDashboard />
</Suspense>

// ❌ Heavy fallback (defeats purpose)
<Suspense fallback={<ComplexAnimatedLoader />}>
  <SmallComponent />
</Suspense>
```

---

## Summary

> [!summary] Key Takeaways
> 
> **Custom Hooks:**
> 
> - Normal JS functions made by developers
> - Abstract away React stateful logic
> - Follow Single Responsibility Principle
> - Make code readable, modular, maintainable, and testable
> - Must start with "use" prefix (convention)
> - State and effects bound to calling component
> 
> **Lazy Loading:**
> 
> - Load code on demand, not upfront
> - Also called chunking, code splitting, dynamic bundling
> - Best of both worlds (small bundles + few requests)
> - Significantly improves initial load time
> - Reduces memory usage
> - Use React.Suspense for loading states
> - Separate chunks downloaded only when needed

### Optimization Checklist

**Custom Hooks:**

- ✅ Extract reusable logic into custom hooks
- ✅ Follow single responsibility principle
- ✅ Name hooks with "use" prefix
- ✅ Keep components focused on rendering
- ✅ Write tests for custom hooks separately

**Lazy Loading:**

- ✅ Lazy load route components
- ✅ Lazy load large, rarely-used components
- ✅ Always wrap lazy components in Suspense
- ✅ Provide good fallback UI
- ✅ Monitor bundle sizes
- ✅ Don't lazy load critical above-the-fold content

---

## Next topic: [[Jo dikhta hai, woh bikhta hai]]