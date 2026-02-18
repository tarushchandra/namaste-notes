# Routing & Single Page Applications

## Table of Contents

- [[#useEffect Dependency Array Recap]]
- [[#Routing in React Apps]]
- [[#Server Side Routing vs Client Side Routing]]
- [[#Single Page Applications (SPA)]]
- [[#Dynamic Routing]]
- [[#Performance Comparison]]

---

## useEffect Dependency Array Recap

Akshay told little bit more about useEffect dependency array and how the useEffect's callback function will be executed based on 3 cases.

### 3 Cases of useEffect Dependency Array

> [!info] Reference I've talked about all the 3 cases in the last notes section - [[#API Calls, useEffect & Architecture Patterns|Exploring the world]]

#### Case 1: Without Dependency Array

```jsx
useEffect(() => {
  console.log('Runs after every render');
});
```

**Behavior:** Runs after every single render of the component.

---

#### Case 2: With Empty Dependency Array

```jsx
useEffect(() => {
  console.log('Runs only once');
}, []);
```

**Behavior:** Runs only once after the initial render (componentDidMount).

---

#### Case 3: With Variables in Dependency Array

```jsx
useEffect(() => {
  console.log('Runs when searchText changes');
}, [searchText]);
```

**Behavior:** Runs after initial render and whenever the dependency variable changes.

---

## Routing in React Apps

Now, comes the router section.

### react-router-dom Package

Routing in react apps is possible through a JS package: **react-router-dom**

**Installation:**

```bash
npm install react-router-dom
```

### Creating App Router

Read docs on how to create an app router which is the configuration file for defining our routes.

**Basic Setup:**

```jsx
import { createBrowserRouter, RouterProvider } from 'react-router-dom';

const appRouter = createBrowserRouter([
  {
    path: '/',
    element: <Home />,
  },
  {
    path: '/about',
    element: <About />,
  },
  {
    path: '/contact',
    element: <Contact />,
  },
]);

const App = () => {
  return <RouterProvider router={appRouter} />;
};
```

---

## Server Side Routing vs Client Side Routing

### Server Side Routing (Traditional Approach)

When the website actually sends a request to the server to receive the index.html file for that particular route and when the file is received by the browser, the browser will parse the html file line by line and create a DOM tree from scratch.

Hence in this case, browser tends to reload the whole page and show the content on the screen by replacing the previous DOM tree with the newly created one.

Basically browser reloads the page in this case which leads to creation of DOM tree once again from scratch.

#### How Server Side Routing Works

```mermaid
graph TD
    A[User Clicks Link] --> B[Browser Sends Request to Server]
    B --> C[Server Sends New HTML File]
    C --> D[Browser Reloads Page]
    D --> E[Parse HTML Line by Line]
    E --> F[Create New DOM Tree from Scratch]
    F --> G[Display New Content]
```

**Process:**

1. User clicks on a link (e.g., `/about`)
2. Browser sends HTTP request to server
3. Server sends complete HTML file for that route
4. **Browser reloads the entire page**
5. Browser parses new HTML from scratch
6. New DOM tree created
7. Previous DOM tree completely replaced
8. Content displayed

**Characteristics:**

- ❌ Page reload (white flash)
- ❌ Complete DOM tree recreation
- ❌ Slower navigation
- ❌ Lost JavaScript state
- ❌ Re-download all resources

**Example URLs:**

```
https://example.com/           → Server sends home.html
https://example.com/about      → Server sends about.html
https://example.com/contact    → Server sends contact.html
```

---

### Client Side Routing (Modern Approach)

When the bundler bundles the whole project and sends the required html, js files to the browsers. In this method, that method is enough for the browser to display new pages without reloading the browser.

Basically when we want a new page to appear, it already contains the code for next page and it just need to execute that particular piece of code.

#### How Client Side Routing Works

```mermaid
graph TD
    A[User Clicks Link] --> B[React Router Intercepts]
    B --> C[Unmount Current Component]
    C --> D[Mount New Component]
    D --> E[Reconciliation Process]
    E --> F[Update Only Changed DOM Nodes]
    F --> G[Display New Content - No Reload]
```

**Process:**

1. User clicks on a link
2. React Router intercepts the navigation
3. Current component unmounts
4. New component mounts
5. Reconciliation process starts
6. **Only the difference is updated in actual DOM**
7. Browser never reloads
8. New content displayed instantly

**In React Context:**

In react, opening a new page is just equivalent to unmounting the current component and mounting the next component, and during the reconciliation process, only the diff will be actually be updated in the real DOM.

This creates a huge performance boost because browser don't need to parse another html file and create the DOM tree again from scratch. It just need to replace only the DOM node which actually needs to be changed and in this process, browser doesn't reload the page, it just need to interchange the components on the DOM tree and the updated content will be displayed onto the screen.

All the updation process happens through reconciliation process.

Basically browser doesn't reload the whole page, it just updates the DOM node which needs to be changed which doesn't lead to creation of new DOM tree which needs to be parsed and hence this method gives a performance boost.

**Characteristics:**

- ✅ No page reload (smooth transition)
- ✅ Only update changed components
- ✅ Faster navigation
- ✅ JavaScript state preserved
- ✅ Better user experience

**Example Navigation:**

```jsx
// All routes handled by single HTML + JavaScript bundle
<Link to="/">Home</Link>           → Just swap components
<Link to="/about">About</Link>     → Just swap components
<Link to="/contact">Contact</Link> → Just swap components
```

---

### Comparison Table

|Aspect|Server Side Routing|Client Side Routing|
|---|---|---|
|**Page Reload**|✅ Full reload|❌ No reload|
|**DOM Creation**|🔄 From scratch|♻️ Reuse existing|
|**Speed**|🐌 Slower|⚡ Faster|
|**Network Requests**|Every navigation|Initial load only|
|**User Experience**|⚠️ Jarring (white flash)|✅ Smooth transitions|
|**State Preservation**|❌ Lost|✅ Preserved|
|**SEO**|✅ Easy|⚠️ Needs SSR/SSG|
|**Initial Load**|⚡ Faster|🐌 Slower (larger bundle)|

---

## Single Page Applications (SPA)

### What is SPA?

SPA means when an app doesn't required to create a DOM tree from scratch and parse it line by line in order to display the web content on the browser.

It just need to replace the current component with the new component in order to showcase updated state of our app.

In the process, the browser never reloads the whole page, it just replaces the component which needs to get removed with the updated component.

### Key Characteristics

#### 1. Single HTML File

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My SPA</title>
  </head>
  <body>
    <div id="root"></div>
    <script src="bundle.js"></script>  <!-- All app code -->
  </body>
</html>
```

The entire application runs from this one HTML file.

---

#### 2. Component Swapping

```jsx
// Not creating new pages, just swapping components
Route: /home     → <Home />
Route: /about    → <About />
Route: /contact  → <Contact />
```

**Visual Representation:**

```
Initial State:
┌─────────────────┐
│     <Home />    │
└─────────────────┘

Navigate to /about:
┌─────────────────┐
│    <About />    │  ← Just replaced Home component
└─────────────────┘
```

---

#### 3. No Full Page Reloads

**Traditional Multi-Page App:**

```
/home    → Load home.html    → Parse → Build DOM → Render
/about   → Load about.html   → Parse → Build DOM → Render  ← Repeat everything!
/contact → Load contact.html → Parse → Build DOM → Render  ← Repeat everything!
```

**SPA:**

```
Initial Load → Load app.html + bundle.js → Parse → Build initial DOM
/home        → Swap components → Update DOM nodes only
/about       → Swap components → Update DOM nodes only
/contact     → Swap components → Update DOM nodes only
```

---

#### 4. Reconciliation-Based Updates

```mermaid
graph TD
    A[Route Changes] --> B[Unmount Current Component]
    B --> C[Mount New Component]
    C --> D[Virtual DOM Comparison]
    D --> E[Calculate Minimal Changes]
    E --> F[Update Only Changed Nodes]
    F --> G[New Content Displayed]
```

---

### Benefits of SPA

> [!success] Performance Advantages SPAs provide significant performance benefits through:
> 
> - No page reloads
> - Minimal DOM updates
> - State preservation
> - Smooth transitions

**User Experience Benefits:**

- ✅ Instant navigation
- ✅ App-like feel
- ✅ Smooth animations possible
- ✅ Responsive interactions
- ✅ Offline capabilities (with service workers)

**Developer Benefits:**

- ✅ Single codebase
- ✅ Reusable components
- ✅ Clear separation of concerns
- ✅ Easier state management

---

### Challenges of SPA

**Initial Load:**

- Larger JavaScript bundle
- Slower first page load
- Requires loading indicator

**SEO Concerns:**

- Search engines may struggle with JavaScript-rendered content
- Requires Server Side Rendering (SSR) or Static Site Generation (SSG)

**Browser History:**

- Need to manage history manually
- Back/forward buttons need special handling (react-router-dom handles this)

**Memory Management:**

- App runs continuously
- Need proper cleanup to avoid memory leaks

---

## Dynamic Routing

Different content is displayed onto the browser based on their unique URLs/Routes which is possible due to reusable components.

In the video, Akshay created a dynamic page to show every restaurant data.

### What is Dynamic Routing?

Routes that use parameters to display different content using the same component.

**Example:**

```jsx
// Single component used for all restaurants
const appRouter = createBrowserRouter([
  {
    path: '/restaurant/:id',  // :id is a dynamic parameter
    element: <RestaurantMenu />,
  },
]);
```

**URLs:**

```
/restaurant/123  → Shows menu for restaurant 123
/restaurant/456  → Shows menu for restaurant 456
/restaurant/789  → Shows menu for restaurant 789
```

All using the same `<RestaurantMenu />` component!

---

### Dynamic Route Implementation

```jsx
import { useParams } from 'react-router-dom';

const RestaurantMenu = () => {
  const { id } = useParams();  // Get dynamic parameter from URL
  const [restaurant, setRestaurant] = useState(null);
  
  useEffect(() => {
    fetchRestaurantData(id);  // Fetch data based on ID
  }, [id]);
  
  const fetchRestaurantData = async (restaurantId) => {
    const response = await fetch(`/api/restaurant/${restaurantId}`);
    const data = await response.json();
    setRestaurant(data);
  };
  
  return (
    <div>
      <h1>{restaurant?.name}</h1>
      <p>{restaurant?.description}</p>
      {/* Display restaurant-specific content */}
    </div>
  );
};
```

### Benefits of Dynamic Routing

**Code Reusability:**

- ✅ Single component for infinite variations
- ✅ No code duplication
- ✅ Easier maintenance

**Scalability:**

- ✅ Add new items without new routes
- ✅ Data-driven content
- ✅ Flexible architecture

**Example Use Cases:**

- Product pages: `/product/:productId`
- User profiles: `/user/:username`
- Blog posts: `/blog/:postSlug`
- Restaurant menus: `/restaurant/:restaurantId`

---

## Performance Comparison

### Traditional Multi-Page App (Server Side Routing)

```
User clicks "About" link
    ↓ (200-500ms)
Server sends HTML
    ↓ (100-300ms)
Browser reloads
    ↓ (50-200ms)
Parse HTML
    ↓ (50-150ms)
Build DOM
    ↓ (50-100ms)
Render
────────────────
Total: ~450-1250ms
```

**User Experience:** White flash, loading indicator, feels slow

---

### SPA (Client Side Routing)

```
User clicks "About" link
    ↓ (0-5ms)
React Router intercepts
    ↓ (5-10ms)
Swap components
    ↓ (10-20ms)
Reconciliation
    ↓ (5-15ms)
Update DOM
────────────────
Total: ~20-50ms
```

**User Experience:** Instant, smooth, feels native

> [!success] Performance Gain Client side routing is **10-25x faster** than server side routing for navigation!

---

## Summary

> [!summary] Key Takeaways
> 
> - **Server Side Routing** reloads entire page and rebuilds DOM from scratch
> - **Client Side Routing** swaps components without page reload
> - **SPA** (Single Page Application) uses one HTML file and swaps components
> - **React Router** enables client side routing in React apps
> - **Dynamic Routing** allows reusable components with URL parameters
> - **Reconciliation** ensures only changed DOM nodes are updated
> - **Performance** is dramatically better with client side routing
> - **User Experience** is smoother without page reloads

### Best Practices Checklist

- ✅ Use react-router-dom for routing in React apps
- ✅ Implement client side routing for better UX
- ✅ Use dynamic routes for scalable content
- ✅ Add loading states during route transitions
- ✅ Handle 404 pages gracefully
- ✅ Preserve scroll position when needed
- ✅ Use proper route nesting for layouts
- ✅ Consider SSR/SSG for SEO-critical pages

### Routing Flow Summary

**Server Side:**

```
Click → Request → Server → HTML → Reload → Parse → Build DOM → Render
```

**Client Side (SPA):**

```
Click → Intercept → Unmount → Mount → Reconcile → Update → Render
```

---

## Next topic: [[Let's get Classy]]