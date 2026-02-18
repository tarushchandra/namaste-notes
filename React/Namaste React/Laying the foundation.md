# JSX, Babel & React Components

## Table of Contents

- [[#What is JSX]]
- [[#Why JSX Cannot Be Understood by Browsers]]
- [[#What is Babel]]
- [[#How JSX is Understood by Browsers]]
- [[#React Components]]
- [[#JSX to JavaScript Transformation Example]]
- [[#JSX Escaping and Security]]

---

## What is JSX?

> [!important] Common Misconceptions
> 
> - JSX is **NOT** HTML written inside JS
> - JSX is **NOT** JavaScript code
> - JSX is **NOT** a core feature of React Library

### What JSX Actually Is

JSX is just a **HTML-like syntax** which internally uses `React.createElement()` to create react element.

It was introduced to make developer life easy. Through JSX, we are able to write much more readable and maintainable code which was not the case when creating elements using `React.createElement()`.

**Example Comparison:**

```jsx
// With JSX (readable)
const element = <h1 className="title">Hello World</h1>;

// Without JSX (verbose)
const element = React.createElement('h1', { className: 'title' }, 'Hello World');
```

---

## Why JSX Cannot Be Understood by Browsers

JSX cannot be understood natively by browsers or JS Engine, because **JSX is not a JS code**.

Browsers only understand JavaScript. They don't have built-in parsers for JSX syntax.

This is where Babel comes in.

---

## What is Babel?

Babel is just a piece of software / package.

### Core Function

Babel is a **JS compiler** or **JS transpiler** which transforms the syntax of one type of code to another type of code.

### How Babel Gets Installed

It automatically gets installed when we install our bundler. It comes as a **dev dependency** of our bundler.

It doesn't need to but since babel comes as dev dependency of parcel (bundler) and it instructs babel to transpile the JSX to the form of `React.createElement()` syntax.

> [!info] Dev Dependency Babel is a dev dependency because it's only needed during the build process, not in production. The final bundle already contains transpiled code.

---

## How JSX is Understood by Browsers?

The process starts when we ignite our app. That is when bundler starts building our project along with its necessary dependencies.

### Step-by-Step Build Process

```mermaid
graph TD
    A[Start App] --> B[Bundler Starts Building]
    B --> C[Read Files from Root]
    C --> D{Encounters JSX?}
    D -->|Yes| E[Control to Babel]
    E --> F[Babel Transpiles JSX to React.createElement]
    F --> G[Control Back to Bundler]
    D -->|No| G
    G --> H[Optimize Code]
    H --> I[Add to bundle.js]
    I --> J{More Files?}
    J -->|Yes| C
    J -->|No| K[Club All Dependencies]
    K --> L[Ship Final Bundle to Browser]
    L --> M[Browser Executes JS]
```

#### 1. **Building Process Starts**

The building process starts from the root node (top module of the tree). When the file is read by the bundler, it creates a production ready code and populate that code in a separate file - `bundle.js`.

#### 2. **Bundler Encounters JSX**

When the bundler encounters the JSX syntax, it gives the control of code execution to Babel.

Now Babel takes this JSX as an input and transpile it to the format of `React.createElement()`. Hence, Babel returns the equivalent `React.createElement()` format of that particular JSX.

#### 3. **Control Returns to Bundler**

Now the control of code execution is again to the bundler and bundler receives this `React.createElement()` format of that particular JSX and this code is further optimized and then populated to the final bundle file.

#### 4. **Recursive Traversal**

Now, all the modules (nodes) of our project will be traversed recursively and all the modules will be clubbed together in that final bundle file.

In all the modules whenever bundler will encounter the JSX syntax, the above process will again repeats itself. Basically **babel is responsible for transpiling all the JSX syntax to `React.createElement()` syntax**.

#### 5. **Final Bundle Creation**

Now, when our whole application is built successfully, then the bundler will finally club all the dependencies into that particular file in the most optimized manner and then this final bundle file will be shipped to the browser.

#### 6. **Browser Execution**

Now, browser will execute that JS file and load content on the web page.

Since, React is already present as an object in the final bundle file which is sent to the browser, `React.createElement()` can be easily executed.

### Result

This way, we have used the good readability feature of JSX and before it is sent to the browser, it got transformed to the `React.createElement()` format (which is the actual and only way to create React Elements) and as a developer, we got a really good experience.

---

## Manual Babel Installation (CDN Approach)

> [!warning] Not Recommended This approach has significant drawbacks compared to using a bundler.

In the above case, since the babel comes as a dev dependency of parcel, so we don't need to install it manually but if we are using cdn link to import react into our project and also writing JSX, then we manually need to install babel which will transpile our JSX to `React.createElement()` syntax and saved our codebase to a new folder.

Notice it will **not build** our codebase because it is not a bundler, it just have the job of transpiling code. And we can ship this transpiled code to the browser (but it comes with the drawbacks of using cdn links of react).

> [!tip] Best Approach Best approach is to install a bundler which will automatically install babel as a dependency and can further be helpful in also building our project.

---

## React Components

> [!info] Definition React Component is a normal JS function which returns some piece of JSX code.

### Component Characteristics

- Normal JavaScript function
- Returns JSX
- Can be reused throughout the application
- Can accept props (parameters)
- Component names should start with capital letter

---

## JSX to JavaScript Transformation Example

### Developer Code (JSX)

This is the JSX version of code which we wrote as a dev to make our life easy:

```jsx
const Title = () => <h1>This is Title!</h1>;

const Heading = () => {
  return (
    <div>
      <Title />
      <h1>Namaste React Functional Component</h1>
    </div>
  );
};

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(<Heading />);
```

**Features visible in above code:**

- ✅ Clean, readable syntax
- ✅ HTML-like structure
- ✅ Easy to understand component composition
- ✅ Component reusability (`<Title />`)

---

### Transpiled Code (Pure JavaScript)

Babel transpiles the above code to something like this (which is pure JS) to the final bundle file and this JS will be executed by the JS Engine when the bundle file is received by the browser:

```javascript
const Title = () => React.createElement("h1", {}, "This is Title!");

const Heading = () => {
  return React.createElement("div", {}, [
    Title(),
    React.createElement("h1", {}, "Namaste React Functional Component"),
  ]);
};

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(Heading());
```

**What changed:**

- 🔄 JSX syntax → `React.createElement()` calls
- 🔄 `<Title />` → `Title()` function call
- 🔄 Nested elements → Array of createElement calls
- 🔄 Self-closing tags → Function calls with parameters

> [!success] Key Insight The browser never sees JSX. It only executes pure JavaScript with `React.createElement()` calls. JSX is purely a developer experience enhancement.

---

## JSX Escaping and Security

### Protection Against XSS Attacks

> [!important] Built-in Security JSX automatically escapes any values embedded in JSX before rendering them. This helps prevent **Cross-Site Scripting (XSS)** attacks.

**How it works:**

```jsx
const userInput = '<script>alert("XSS Attack!")</script>';

// JSX automatically escapes this
const element = <div>{userInput}</div>;

// Renders as plain text, not executed as script
// Output: <div>&lt;script&gt;alert("XSS Attack!")&lt;/script&gt;</div>
```

**What JSX escapes:**

- Special HTML characters (`<`, `>`, `&`, etc.)
- Script tags
- Event handlers in strings
- Any potentially dangerous content

**Safety guarantee:** By default, React DOM escapes any values embedded in JSX before rendering them. Thus it ensures that you can never inject anything that's not explicitly written in your application. Everything is converted to a string before being rendered.

> [!tip] Security Best Practice This built-in escaping is one reason why JSX is safer than manually concatenating strings to build HTML.

---

## Summary

> [!summary] Key Takeaways
> 
> - **JSX** is a HTML-like syntax that makes React code more readable
> - **JSX is NOT JavaScript** - browsers cannot understand it natively
> - **Babel** transpiles JSX to `React.createElement()` calls
> - **Babel comes automatically** with bundlers like Parcel as a dev dependency
> - **The build process**: JSX → Babel → React.createElement() → Bundle → Browser
> - **React Components** are functions that return JSX
> - **JSX provides security** by automatically escaping values to prevent XSS attacks
> - **Browser only sees JavaScript** - JSX is completely transformed before execution

### The Complete Flow

```
Developer writes JSX
      ↓
Bundler reads files
      ↓
Encounters JSX → Sends to Babel
      ↓
Babel transpiles to React.createElement()
      ↓
Returns to Bundler
      ↓
Bundler optimizes and bundles
      ↓
Final bundle.js shipped to browser
      ↓
Browser executes pure JavaScript
      ↓
React creates DOM elements
```

---

## Next topic: [[Talk is Cheap, Show me the code]]