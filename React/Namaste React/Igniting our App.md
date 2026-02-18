# Package Managers, Bundlers & Build Tools

## Table of Contents

- [[#NPM - Package Manager]]
- [[#JavaScript Bundlers]]
- [[#Package Files Explained]]
- [[#Node Modules Best Practices]]
- [[#React via CDN vs Local Package]]
- [[#Bundler Features in Development]]
- [[#Bundler Features in Production]]

---

## NPM - Package Manager

> [!info] What is NPM? **NPM (Node Package Manager)** is a program that provides access to the world's largest collection of packages. It helps download and install packages according to project needs.

**Core Purpose:** Manage dependencies and automate common development tasks.

---

## JavaScript Bundlers

### What is a Bundler?

A **bundler** is a tool that combines your entire codebase (JS, HTML, CSS, media files, etc.) into optimized output files for the browser.

```mermaid
graph LR
    A[Multiple Files] --> B[Bundler]
    B --> C[Optimized Bundle]
    C --> D[Browser]
```

### Key Features of Bundlers

#### 1. **Optimized Delivery**

- Combines multiple files into single bundle(s)
- Reduces HTTP requests to server
- Acts as a wrapper around the browser
- Quickly serves files from cached references

> [!success] Performance Benefit Browser makes fewer HTTP requests, resulting in faster page loads and smoother user experience.

#### 2. **Minification**

- Removes whitespace and comments
- Shortens variable names
- Eliminates unnecessary characters
- **Result:** Smaller file size = faster downloads

#### 3. **Code Transformation**

- Converts modern ECMAScript to browser-compatible versions
- Applies performance optimizations
- Transpiles newer syntax for older browsers

#### 4. **Code Splitting**

- Dynamically loads modules on demand
- Improves initial load times
- Loads files based on user interactions
- Makes applications run faster

#### 5. **Caching**

- **Initial Build:** Caches entire codebase
- **Subsequent Builds:** Only rebuilds changed files and dependencies
- Caches stored in:
    - Browser (development)
    - CDNs (production)

> [!tip] Smart Rebuilding When you change a file, only that file and its dependent modules are rebuilt. Everything else remains cached, making build times much faster.

#### 6. **Dependency Management**

- Maintains correct execution order
- Ensures proper module sequence
- Handles complex dependency chains

---

### Development vs Production Usage

> [!warning] Bundlers in Production Bundlers are typically **NOT included** in production deployments.

**Why?**

- Only the optimized output code is shipped to production
- Bundlers would bloat the production package unnecessarily
- Increases build file size without adding value
- Slows down download times

**What Goes to Production:**

- ✅ Optimized, minified code
- ✅ Code splitting capabilities
- ✅ Caching mechanisms
- ❌ Bundler itself

**Goal:** Keep build file size as small as possible for faster downloads.

---

## Package Files Explained

### package.json

**Purpose:** Metadata file for your project

**Contains:**

- 📋 Project details (name, version, description, author, license)
- 📦 Dependencies list
- 🛠️ Dev dependencies
- 📜 Scripts configuration

**Key Functions:**

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "scripts": {
    "start": "parcel index.html",
    "build": "parcel build index.html",
    "test": "jest"
  },
  "dependencies": {
    "react": "^18.0.0"
  },
  "devDependencies": {
    "parcel": "^2.0.0"
  }
}
```

- NPM reads this file to install dependencies
- Provides centralized configuration
- Scripts can be executed via package manager

### package-lock.json

**Purpose:** Locked version of dependencies

**Contains:**

- 🔒 Exact versions of all installed packages
- 🔗 Transitive dependencies (dependencies of dependencies)
- 🛡️ Integrity hashes for verification

> [!important] Dependency Resolution **Transitive Dependencies:** If Package A depends on Package B, and Package B depends on Package C, then C is a transitive dependency of A.

**How Installation Works:**

```mermaid
graph TD
    A[Developer runs npm install] --> B[NPM reads package.json]
    B --> C[NPM reads package-lock.json]
    C --> D[Downloads exact versions]
    D --> E[Installs to node_modules]
```

1. Check `package.json` for dependency list
2. Use `package-lock.json` for exact versions
3. Download specified versions (including transitive deps)
4. Ensures consistency across machines

> [!success] Consistency Guarantee The integrity hash ensures that the exact same package versions are installed on collaborator machines and production servers, making your project run seamlessly everywhere.

---

## Node Modules Best Practices

### ⚠️ Never Push node_modules to GitHub

**Reasons:**

#### 1. **Platform-Specific Files**

- Linux, Windows, and macOS have different file systems
- node_modules may contain platform-specific binaries
- Pushing from one OS can break project on another OS
- File system conflicts can prevent project from starting

#### 2. **Size and Regenerability**

- node_modules can be massive (hundreds of MBs)
- Bloats repository unnecessarily
- Can be regenerated from package files
- Difficult to maintain in version control

> [!tip] Golden Rule **Never push files/folders that can be regenerated.** Always rely on `package.json` and `package-lock.json` instead.

**Best Practice:**

```bash
# Add to .gitignore
node_modules/
.cache/
dist/
```

**Workflow:**

1. Maintain `package.json` and `package-lock.json`
2. Collaborators run `npm install`
3. node_modules regenerates according to their system
4. Everyone has compatible, working dependencies

---

## React via CDN vs Local Package

### ❌ Why NOT to Use CDN Links

#### Problem 1: Performance Cost

**CDN Approach:**

```html
<!-- Browser must fetch React before running app -->
<script src="https://cdn.react.com/react.js"></script>
<script src="app.js"></script>
```

**Issues:**

- 🐌 Extra HTTP request every time
- 🐌 Slow initial page load
- 🐌 Browser waits for React before executing app code
- ⚠️ Different behavior between dev and prod

**With CDN:**

- **Development:** Browser fetches React separately (slow)
- **Production:** Bundler combines React + app code (fast)
- **Result:** Inconsistent performance across environments

#### Problem 2: Version Control

**CDN Behavior:**

```html
<!-- Automatically gets minor updates -->
<script src="https://cdn.react.com/react@18.x.x"></script>
```

- 🔄 Automatically updates to latest minor version
- 🚫 No control over when updates happen
- 🚫 Must manually change CDN link for major upgrades
- ⚠️ Potential breaking changes without notice

### ✅ Local Package Approach

**Install React Locally:**

```bash
npm install react react-dom
```

**Benefits:**

|Aspect|CDN|Local Package|
|---|---|---|
|**Dev Performance**|Slow (separate fetch)|Fast (bundled)|
|**Prod Performance**|Fast (bundled)|Fast (bundled)|
|**Consistency**|❌ Different dev/prod|✅ Same dev/prod|
|**Version Control**|⚠️ Auto-updates|✅ Explicit control|
|**Autosuggestion**|❌ Limited|✅ Full IDE support|

> [!success] Best Practice Install React as a local dependency for:
> 
> - Consistent performance across environments
> - Full control over versioning
> - Better developer experience
> - Optimal bundler integration

---

## Bundler Features in Development

### 1. Development Server

Bundler builds your project and hosts it on a local development server.

```bash
npm run dev
# Server starts at http://localhost:1234
```

### 2. Hot Module Replacement (HMR)

> [!info] What is HMR? **Hot Module Replacement** updates only changed modules without full page reload, preserving application state.

**How HMR Works:**

```mermaid
graph TD
    A[File Change] --> B[Bundler Rebuilds Changed Module]
    B --> C[New Bundle Sent to Browser]
    C --> D[Browser Replaces Only Changed Module]
    D --> E[State Preserved]
```

**HMR Process:**

1. You save a changed file
2. Bundler rebuilds only that file + dependent modules
3. New bundle shipped to browser
4. Browser replaces ONLY the changed content
5. Application state retained

**HMR vs Hot Reloading:**

|Feature|HMR|Hot Reloading|
|---|---|---|
|**Speed**|⚡ Very Fast|🐌 Slower|
|**State**|✅ Preserved|❌ Lost|
|**Reload**|❌ No full reload|✅ Full page reload|
|**Cache Usage**|✅ Uses cached files|⚠️ Limited cache use|

> [!success] Developer Experience HMR provides excellent dev experience by making updates nearly instantaneous while preserving your work-in-progress state.

### 3. Lazy Mode

**Feature:** Defer building files until browser requests them

```bash
parcel index.html --lazy
```

**Benefits:**

- ⚡ Super fast server startup
- 📄 Only landing page built initially
- 🎯 Other pages built on-demand
- 🎭 Seamless user experience (builds happen in background)

> [!tip] Dev vs Prod Build Speed **Dev builds** are faster (lazy loading, less optimization) **Prod builds** are slower (full optimization, minification)

### 4. Development Caching

**Caching Strategy:**

1. Initial build caches entire codebase
2. Tracks source files, dependencies, and config
3. On file change: Invalidates only changed file's cache
4. Rebuilds changed file + dependent modules
5. Combines new build with cached untouched files

**Result:**

- ⚡ Faster subsequent builds
- 💾 Persistent cache even after server restart
- 🎯 Smart invalidation strategy

### 5. Additional Dev Features

#### HTTPS Server

```bash
parcel index.html --https
```

Creates HTTPS server out of the box.

#### Proxy Server

Emulates production environment by proxying requests to another server.

#### File Watching Algorithm

- Written in **C++** for maximum performance
- Integrates with low-level OS file system APIs
- Instantly detects file changes
- Immediately triggers rebuild

---

## Bundler Features in Production

### Size Optimization

#### 1. **Minification**

Includes minifiers for JavaScript, CSS, HTML, and SVG.

**Before Minification:**

```javascript
function calculateTotal(price, quantity) {
  const subtotal = price * quantity;
  return subtotal;
}
```

**After Minification:**

```javascript
function calculateTotal(p,q){return p*q}
```

**Results:**

- Removes whitespace
- Shortens variable names
- Removes comments
- **Smaller file size = faster downloads**

#### 2. **Tree Shaking** (Dead Code Elimination)

> [!info] What is Tree Shaking? Statically analyzes imports/exports and removes unused code from the final bundle.

**Example:**

```javascript
// utils.js exports 10 functions
export { fn1, fn2, fn3, ... fn10 }

// app.js only imports 2
import { fn1, fn2 } from './utils'
```

**Result:** Final bundle contains ONLY `fn1` and `fn2`.

**Benefits:**

- 🎯 Only essential code in bundle
- 📉 Significantly smaller file sizes
- ⚡ Faster downloads and execution

#### 3. **Development Branch Removal**

Parcel automatically sets `NODE_ENV=production`.

**Why This Matters:**

- Many libraries (like React) have separate dev and prod code
- **Dev version:** Includes debugging features, warnings, helpful errors
- **Prod version:** Stripped-down, optimized, smaller

**Process:**

```mermaid
graph LR
    A[Set NODE_ENV=production] --> B[Bundler detects prod mode]
    B --> C[Uses prod versions of libraries]
    C --> D[Further optimizes code]
    D --> E[Smaller bundle size]
```

> [!warning] Development Code Bloat Development versions include extensive debugging features that increase bundle size. Production versions remove these for optimal performance.

#### 4. **Image Optimization**

Automatically optimizes images for web delivery.

#### 5. **Differential Bundling**

Creates multiple bundle versions for different browsers:

- 🆕 **Modern browsers:** Uses latest JS features (smaller)
- 🕰️ **Legacy browsers:** Transpiled code (larger but compatible)

**Benefits:**

- Modern browsers get smaller, faster bundles
- Legacy browsers still work (with transpiled code)
- Automatic browser detection
- Best performance for each user

#### 6. **Compression**

Additional compression algorithms applied to reduce file sizes.

#### 7. **Code Splitting**

Same as development but with production optimizations.

---

### Cache Optimization

#### 1. **Content Hashing**

Generates unique hashes for each file version:

```
app.a3f9b2c1.js
styles.d8e7f3a2.css
```

**Benefits:**

- Browser caches files indefinitely
- Changed files get new hashes = automatic cache invalidation
- Unchanged files remain cached

#### 2. **Cascading Invalidation**

When a file changes:

1. Its hash changes
2. Parent modules referencing it update
3. Cache chain invalidates properly
4. Only affected files re-downloaded

#### 3. **Shared Bundles**

Common code extracted into shared bundles:

- Vendor code (React, libraries)
- Common utilities
- Shared across multiple pages

**Result:** Download once, use everywhere.

---

## Summary

> [!tip] Key Takeaways
> 
> - **NPM** manages packages and dependencies
> - **Bundlers** optimize code for production
> - **package.json** defines dependencies; **package-lock.json** locks versions
> - **Never push node_modules** to version control
> - **Install React locally** for consistency and performance
> - **HMR** provides instant feedback during development
> - **Production builds** focus on size and performance optimization

### Development Focus

- 🚀 Fast rebuilds (HMR, lazy mode, caching)
- 🛠️ Great developer experience
- 📝 Debugging features enabled

### Production Focus

- 📦 Smallest possible bundle size
- ⚡ Maximum performance
- 🎯 Code optimization (minification, tree shaking)
- 💾 Intelligent caching strategies

---

## Browserslist

> [!info] Coming Soon Configuration tool to specify which browsers your project should support. Used by bundlers to determine code transformations needed.

---

## Next topic: [[Laying the foundation]]