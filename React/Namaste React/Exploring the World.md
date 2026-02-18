# API Calls, useEffect & Architecture Patterns

## Table of Contents

- [[#Monolith vs Microservice Architecture]]
- [[#Why Microservice Architecture is Preferred]]
- [[#Connecting to the External World]]
- [[#Two Approaches for Rendering Data]]
- [[#Using useEffect for API Calls]]
- [[#Actual Flow of Execution of useEffect]]
- [[#Conditional Rendering]]
- [[#CORS - Cross Origin Resource Sharing]]
- [[#Key Takeaways]]

---

## Monolith vs Microservice Architecture

### Monolith Architecture

When all the services of our app is running inside one machine or one big project.

**Characteristics:**

- Single codebase
- All features in one application
- Tightly coupled components
- Single deployment unit

**Example:**

```
┌─────────────────────────────┐
│     Monolithic Application   │
│  ┌────────────────────────┐  │
│  │   User Service         │  │
│  │   Payment Service      │  │
│  │   Notification Service │  │
│  │   Product Service      │  │
│  └────────────────────────┘  │
└─────────────────────────────┘
        Single Machine
```

---

### Microservice Architecture

When different service of our app is running on different machines or small subprojects of our main project.

**Characteristics:**

- Multiple small services
- Each service is independent
- Loosely coupled
- Separate deployments

**Example:**

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│    User      │  │   Payment    │  │   Product    │
│   Service    │  │   Service    │  │   Service    │
└──────────────┘  └──────────────┘  └──────────────┘
   Machine 1         Machine 2         Machine 3
```

---

## Why Microservice Architecture is Preferred?

### 1. Team Independence

Different teams can work on their respective services/repositories while not interfering with the domains of other teams.

**Example:** Backend team will work only on their repository. So as other teams.

**Benefits:**

- Parallel development
- No code conflicts
- Team autonomy
- Faster development cycles

---

### 2. Technology Flexibility

Different services can use different tech stacks which is absolutely top in the market for its specific needs rather than Monolith which needs to be written inside one tech stack so that it can be successfully compiled.

**Example:**

- Payment Service: Java (for security)
- Recommendation Service: Python (for ML)
- Real-time Chat: Node.js (for WebSockets)
- Analytics Service: Go (for performance)

> [!success] Best Tool for the Job Each service can use the technology that best suits its requirements, not restricted to a single stack.

---

### 3. Single Responsibility Principle

Follows Single Responsibility Principle: meaning, every service is responsible for serving only its particular task, which organizes our project very well.

This is also called we have introduced **separation of concerns**.

**Benefits:**

- Easy to understand
- Easy to maintain
- Easy to scale specific services
- Easy to debug issues

---

## Connecting to the External World

Making API calls to fetch data from servers.

### Common Use Cases

- Fetching restaurant data
- Getting user information
- Loading product catalogs
- Retrieving search results

---

## Two Approaches for Rendering Data

### Approach 1: Load → API → Render ❌

In the first approach when the js file loads (downloaded) to the browser, it immediately calls the API to contact server in order to request the data which needs to be displayed onto the screen.

**Flow:**

```mermaid
graph LR
    A[File Loads] --> B[API Call]
    B --> C[Wait for Data...]
    C --> D[Render with Data]
```

**Issues:**

- While this is happening, this is providing a bad UX
- Browser will kinda appear as it has frozen (actually it is not, it is just busy in fetching the data)
- User sees blank/loading screen
- Feels slow and unresponsive

**Renders Required:** 1 render only

---

### Approach 2: Load → Shimmer → API → Render ✅

In the second approach, we are rendering a shimmer UI, till the data is fetched and then react is simply re-rendering the component and the updated data will be appeared on the screen.

**Flow:**

```mermaid
graph LR
    A[File Loads] --> B[Render Shimmer UI]
    B --> C[API Call in Background]
    C --> D[Re-render with Actual Data]
```

**Benefits:**

- User sees something immediately
- It creates a psychological effect on the mind of user, that our web app is running really fast
- Better perceived performance
- Modern user experience

**Renders Required:** 2 renders

1. First render: Loading shimmer UI
2. Second render: Loading actual data

> [!tip] Best Practice The second approach is better because it provides immediate visual feedback, making the app feel faster even though both approaches take similar time to load data.

---

## Using useEffect for API Calls

### What is useEffect?

useEffect is basically used as:

- **componentDidMount** - Runs after first render
- **componentDidUpdate** - Runs after updates
- **componentWillUnmount** - Cleanup before unmount

It runs every time when the component is re-rendered on the screen.

### Basic Usage for API Calls

```jsx
import { useState, useEffect } from 'react';

const RestaurantList = () => {
  const [restaurants, setRestaurants] = useState([]);
  
  useEffect(() => {
    // API call
    fetchRestaurants();
  }, []); // Empty array = runs only once (componentDidMount)
  
  const fetchRestaurants = async () => {
    const response = await fetch('API_URL');
    const data = await response.json();
    setRestaurants(data);
  };
  
  return (
    <div>
      {restaurants.map(restaurant => (
        <RestaurantCard key={restaurant.id} data={restaurant} />
      ))}
    </div>
  );
};
```

---

## Actual Flow of Execution of useEffect

### Initial Render Flow

```mermaid
graph TD
    A[Virtual DOM State 1 and 2 Empty] --> B[Component Rendered on Virtual DOM State 2]
    B --> C[Reconciliation Starts]
    C --> D[Update Actual DOM]
    D --> E[useEffect Callback Runs - componentDidMount]
    E --> F{setState Called?}
    F -->|Yes| G[Trigger Re-render]
    F -->|No| H[Update Virtual DOM State 1 = State 2]
    G --> I[Virtual DOM State 1 = State 2]
    I --> J[Execute setState Functions]
```

### Step-by-Step Breakdown

#### 1. **Initial State**

Virtual DOM state 1 and state 2 is empty.

#### 2. **First Render**

Now component is rendered on the virtual DOM state 2.

#### 3. **Reconciliation**

Now, the reconciliation process starts (finding min diff b/w 1st and 2nd tree) and updating the actual DOM.

#### 4. **useEffect Callback Runs**

Now, the useEffect's callback function (componentDidMount) runs.

#### 5. **setState Execution**

Now, if the componentDidMount callback function contains a setState function, it will be called at this time which will again trigger the rendering of the component and the reconciliation process will again start.

#### 6. **Virtual DOM Update**

When the componentDidMount's callback function is finished executing, virtual DOM state 1 is updated to Virtual DOM's state 2. Basically at this point, Virtual DOM state 1 is pointing to the actual DOM and Virtual DOM state 1 = Virtual DOM state 2 (at this point).

#### 7. **Final setState Execution**

Now, if there's any setState function which was triggered in the componentDidMount's callback function will be start executing at this moment.

---

### useEffect Dependency Array Variations

#### Without Any Dependency Array

```jsx
useEffect(() => {
  console.log('Runs on every render');
});
```

Above process will repeats over and over again.

**Use Case:** Rarely needed, usually indicates a bug

---

#### With Empty Dependency Array

```jsx
useEffect(() => {
  console.log('Runs only once');
}, []);
```

Above process will be called only once. Since useEffect internally also keeps track of how many times a component has been rendered.

**Use Case:**

- API calls on mount
- Setting up subscriptions
- Initial data fetching

---

#### With State Variable in Dependency Array

```jsx
useEffect(() => {
  console.log('Runs when searchText changes');
}, [searchText]);
```

The above process will be repeated only when the state variable in the 2nd tree has been updated. (If state variable in 1st Virtual DOM and 2nd Virtual DOM is different), then only the componentDidMount will run.

**Use Case:**

- Fetch data when search term changes
- Update UI when specific state changes
- Sync with external systems

---

## Conditional Rendering

Rendering different UI based on conditions.

### Example: Shimmer UI Pattern

```jsx
const RestaurantList = () => {
  const [restaurants, setRestaurants] = useState([]);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    fetchData();
  }, []);
  
  const fetchData = async () => {
    setLoading(true);
    const data = await fetch('API_URL');
    setRestaurants(data);
    setLoading(false);
  };
  
  // Conditional rendering
  if (loading) {
    return <Shimmer />;  // Show shimmer while loading
  }
  
  return <RestaurantCards data={restaurants} />;  // Show actual data
};
```

### Example: Login/Logout Toggle

```jsx
const LoginButton = () => {
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  
  return (
    <button onClick={() => setIsLoggedIn(!isLoggedIn)}>
      {isLoggedIn ? 'Logout' : 'Login'}
    </button>
  );
};
```

> [!info] Why useState is Needed Akshay explained in detail why do we even need useState hook (state variables) with this Login/Logout toggle button example. Without useState, React wouldn't know to re-render when the value changes.

---

## Additional Concepts Covered

### onChange Handler

Used onChange handler on input box for search functionality.

```jsx
const SearchBar = () => {
  const [searchText, setSearchText] = useState('');
  
  return (
    <input 
      type="text"
      value={searchText}
      onChange={(e) => setSearchText(e.target.value)}
    />
  );
};
```

### Importance of Reconciliation

Akshay explained the importance of reconciliation with the search functionality.

---

## Key Takeaways

> [!important] Critical Concepts Basically whenever setState function of useState hook is called, the re-rendering of that particular component happens and the reconciliation process is started.

### Definitions

**Re-rendering:** Means when the component gets updated in the 2nd virtual DOM state.

**Reconciliation:** Means the min difference of both the virtual DOMs is only replaced to the actual DOM. Basically React exactly knows what to render.

**Process:**

1. setState called
2. Component re-renders (updates Virtual DOM State 2)
3. Reconciliation compares State 1 and State 2
4. Only differences replaced in actual DOM
5. Virtual DOM State 1 updated to match State 2

---

## CORS - Cross Origin Resource Sharing

### What is CORS?

A security feature provided by browser so that any unauthorized machine/domain/IP Address is not able to fetch data from a remote server. They cannot directly access request the data on the server. It needs to follow the cors policy in order to make connection which in turn makes our system more secure because any unauthorized access will directly be rejected by the browser.

CORS mechanism happens in the HTTP headers.

---

### Before CORS Policy

Before CORS Policy was standardized, web apps were not able to share resources among themselves if:

- ❌ Both the apps are running on different domains
- ❌ Both the apps are running on different subdomains
- ❌ Both the apps are running on different ports of same IP Address
- ❌ Both the apps are running on different web protocols (http, https)

**Example of Blocked Requests:**

```
App on https://example.com
Cannot access API on https://api.example.com  ❌
Cannot access API on http://example.com       ❌
Cannot access API on https://example.com:8080 ❌
```

---

### Why CORS Was Standardized

Now, since the world is moving towards microservice architecture, where every small service needs to be managed and maintained separately (which is the secret behind creating large scale apps), we need to somehow create a way so that these microservices can be able to talk among themselves. That's why CORS policy was standardized.

---

### How CORS Works

```mermaid
graph TD
    A[Browser] -->|1. Preflight Request| B[Server]
    B -->|2. Check CORS Config| C{Origin Allowed?}
    C -->|Yes| D[Send Access-Control-Allow-Origin Header]
    C -->|No| E[Reject Request]
    D -->|3. Actual Request| B
    B -->|4. Response with Data| A
```

#### Step 1: Preflight Request

Before making the actual request to the server, a preflight request is made from the browser to the server (in the request headers) in which information about the client is there, like:

- Origin of the client (from which domain this client is requesting the resource)
- Which HTTP method is it requesting

**Preflight Request Headers:**

```http
OPTIONS /api/data HTTP/1.1
Origin: https://myapp.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Content-Type
```

---

#### Step 2: Server Validation

Now, the request is received by the server and now, there are already some CORS configuration present inside the server and the server already knows request coming from which domain needs to be validated and which request needs to be rejected.

**Server Configuration Options:**

- We can specify this configuration of CORS in server, so that only our particular client would be able to validate this request
- If it is a public API, then we can simply allow all the origins to make request to this server
- We can also configure our server to accept only certain type of HTTP request from the following: GET, POST, DELETE, PUT, PATCH

**Example Server Config (Express.js):**

```javascript
app.use(cors({
  origin: 'https://myapp.com',        // Specific origin
  // OR
  origin: '*',                        // Public API
  methods: ['GET', 'POST'],           // Allowed methods
}));
```

---

#### Step 3: Server Response

Now, the server will compute the information of the client from the request headers and try to validate the request based on what is the origin of the client and what request can be made further.

Now, when all the checks and validation are done successfully, then the server will respond with a response header of `access-control-allow-origin` and this header will contain the validated origin of the client (could be some specific domain or * for public API), meaning our cross origins have been verified.

**Successful Response Headers:**

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://myapp.com
Access-Control-Allow-Methods: GET, POST
Access-Control-Allow-Headers: Content-Type
```

---

#### Step 4: Actual Request

Now, our actual request to the server will be made and this request will be responsible for doing any computation on the server and returning us the required result as response which would be further used to render the UI.

**Actual Request:**

```javascript
fetch('https://api.example.com/data', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ key: 'value' })
})
.then(response => response.json())
.then(data => console.log(data));
```

---

### CORS Error Example

**Common Error:**

```
Access to fetch at 'https://api.example.com' from origin 
'https://myapp.com' has been blocked by CORS policy: 
No 'Access-Control-Allow-Origin' header is present on 
the requested resource.
```

**Solutions:**

1. Configure server to allow your origin
2. Use a proxy server during development
3. For public APIs, ensure they allow cross-origin requests
4. Contact API provider to whitelist your domain

---

## Summary

> [!summary] Key Takeaways
> 
> - **Microservices** offer better scalability, team independence, and technology flexibility than Monoliths
> - **Shimmer UI approach** provides better UX than blocking renders
> - **useEffect** is the right place for API calls with proper dependency arrays
> - **setState triggers re-render** and reconciliation process
> - **Re-rendering** updates Virtual DOM State 2
> - **Reconciliation** updates only differences to actual DOM
> - **CORS** is a security feature that allows controlled cross-origin requests
> - **Preflight requests** validate origins before actual API calls

### Best Practices Checklist

- ✅ Use microservices for large-scale applications
- ✅ Implement shimmer UI for better perceived performance
- ✅ Use useEffect with empty dependency array for initial API calls
- ✅ Use conditional rendering for loading states
- ✅ Understand CORS and configure servers properly
- ✅ Always handle API errors gracefully
- ✅ Use proper dependency arrays in useEffect

---

## Next topic: [[Finding the Path]]