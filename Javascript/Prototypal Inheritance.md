# Prototypal Inheritance & **proto**

## 📚 What is Inheritance?

> [!abstract] Definition **Inheritance** means one object (child object) is able to access properties and methods of another object (parent object/class).

### Key Concept: Object Creation with Inheritance

```javascript
class Parent {
  constructor(name) {
    this.name = name;
  }
}

class Child extends Parent {
  constructor(name, age) {
    super(name);  // Calls parent constructor
    this.age = age;
  }
}

const child = new Child('Alice', 10);
```

> [!info] How It Works **Object Creation Process:**
> 
> 1. 🆕 **One object is created** (not two!)
> 2. 📞 `super()` call appends **parent properties** to this object
> 3. ➕ Child constructor continues, appends **child properties**
> 4. 📍 Variable points to memory address of this combined object
> 5. ✅ Result: One object with both parent and child properties

**Key Point:** Only **ONE object** is created, containing properties from both parent and child!

---

## 🔗 The `__proto__` Object

> [!success] Foundation of JavaScript Inheritance: **Inheritance in JavaScript is possible ONLY due to the `__proto__` object.**

### Universal Truth

> [!important] Every Entity Has `__proto__` **Every entity in JavaScript has a `__proto__` object:**
> 
> - Arrays (`[]`) → `arr.__proto__`
> - Functions (`function(){}`) → `fn.__proto__`
> - Objects (`{}`) → `obj.__proto__`

### The Inheritance Rule

> [!tip] Direct Access via `__proto__` **Any property or method present in the `__proto__` object will be:**
> 
> - ✅ Directly accessible by that entity
> - ✅ Inherited by that entity
> - ✅ Available as if it were the entity's own property

---

## 🌳 Prototype Chain: The Hierarchy

### Visual Representation

```javascript
let arr = [];
let fn = function() {};
let obj = {};

console.log(arr.__proto__);                 // Array.prototype
console.log(fn.__proto__);                  // Function.prototype
console.log(obj.__proto__);                 // Object.prototype

console.log(arr.__proto__.__proto__);       // Object.prototype
console.log(arr.__proto__.__proto__.__proto__); // null

console.log(fn.__proto__.__proto__);        // Object.prototype
console.log(fn.__proto__.__proto__.__proto__); // null

console.log(obj.__proto__.__proto__);       // null
```

### The Prototype Chain Diagram

```
┌─────────────────────────────────────────────────────────┐
│                     PROTOTYPE CHAIN                     │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Array []                                               │
│     ↓ __proto__                                         │
│  Array.prototype                                        │
│     ↓ __proto__                                         │
│  Object.prototype                                       │
│     ↓ __proto__                                         │
│  null                                                   │
│                                                         │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Function function(){}                                  │
│     ↓ __proto__                                         │
│  Function.prototype                                     │
│     ↓ __proto__                                         │
│  Object.prototype                                       │
│     ↓ __proto__                                         │
│  null                                                   │
│                                                         │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Object {}                                              │
│     ↓ __proto__                                         │
│  Object.prototype                                       │
│     ↓ __proto__                                         │
│  null                                                   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Inheritance Relationships

|Entity|Direct Parent|Ultimate Parent|Chain Length|
|---|---|---|---|
|**Array `[]`**|`Array.prototype`|`Object.prototype`|2 levels|
|**Function `function(){}`**|`Function.prototype`|`Object.prototype`|2 levels|
|**Object `{}`**|`Object.prototype`|`null`|1 level|

---

## 🎯 Key Inheritance Facts

> [!abstract] Inheritance Hierarchy

### 1. Arrays Inherit from Array.prototype

```javascript
let arr = [1, 2, 3];

// These methods come from Array.prototype:
arr.push(4);        // Available via inheritance
arr.map(x => x * 2); // Available via inheritance
arr.filter(x => x > 2); // Available via inheritance

console.log(arr.__proto__ === Array.prototype); // true
```

### 2. Functions Inherit from Function.prototype

```javascript
function greet() {
  console.log('Hello');
}

// These methods come from Function.prototype:
greet.call();       // Available via inheritance
greet.apply();      // Available via inheritance
greet.bind();       // Available via inheritance

console.log(greet.__proto__ === Function.prototype); // true
```

### 3. Objects Inherit from Object.prototype

```javascript
let obj = { name: 'Alice' };

// These methods come from Object.prototype:
obj.toString();           // Available via inheritance
obj.hasOwnProperty('name'); // Available via inheritance
obj.valueOf();            // Available via inheritance

console.log(obj.__proto__ === Object.prototype); // true
```

---

## 🌍 Everything is an Object

> [!success] Universal Truth in JavaScript **Since everything in JavaScript inherits from `Object.prototype`, everything in JavaScript is an object.**

### The Ultimate Parent

```javascript
// Array.prototype inherits from Object.prototype
console.log(Array.prototype.__proto__ === Object.prototype); // true

// Function.prototype inherits from Object.prototype
console.log(Function.prototype.__proto__ === Object.prototype); // true

// Object.prototype's parent is null (end of chain)
console.log(Object.prototype.__proto__); // null
```

### Inheritance Tree

```
                    null (end of chain)
                      ↑
                      |
              Object.prototype (root)
                      ↑
            ┌─────────┴─────────┐
            |                   |
      Array.prototype    Function.prototype
            ↑                   ↑
            |                   |
          arr []            fn function(){}
```

---

## 🔍 How Property Access Works

### Example Setup

```javascript
let arr = [];
let obj = {};
```

> [!info] Property Lookup Chain

**For Arrays:**

```javascript
arr.push(1);
// Lookup process:
// 1. Check arr itself → not found
// 2. Check arr.__proto__ (Array.prototype) → FOUND! ✅
// 3. Execute method
```

**For Objects:**

```javascript
obj.toString();
// Lookup process:
// 1. Check obj itself → not found
// 2. Check obj.__proto__ (Object.prototype) → FOUND! ✅
// 3. Execute method
```

### Cross-Type Property Access

> [!tip] Arrays Can Access Object Properties **Arrays can access all properties of objects because Arrays inherit from Objects!**

```javascript
let arr = [1, 2, 3];

// Array-specific methods (from Array.prototype)
arr.push(4);

// Object methods (from Object.prototype via inheritance chain)
arr.toString();        // ✅ Works!
arr.hasOwnProperty('length'); // ✅ Works!
arr.valueOf();         // ✅ Works!
```

**Why?**

```
arr → Array.prototype → Object.prototype
      ↑ has push()      ↑ has toString()
```

**Same case with functions:**

```javascript
function greet() {}

// Function-specific methods
greet.call();

// Object methods (inherited)
greet.toString();      // ✅ Works!
greet.hasOwnProperty('name'); // ✅ Works!
```

---

## 🎨 Custom Inheritance: Manual Setup

### Example 1: Basic Custom Inheritance

```javascript
let obj1 = {
  name: "Tarush",
  city: "Kanpur",
  getIntro: function () {
    console.log(this.name, this.city);
  },
};

let obj2 = {
  name: "John",
};

// Set obj1 as obj2's prototype
obj2.__proto__ = obj1;

console.log("obj1 proto -", obj1.__proto__); // Object.prototype
console.log("obj2 proto -", obj2.__proto__); // obj1

obj1.getIntro(); // "Tarush Kanpur"
obj2.getIntro(); // "John Kanpur" ✅ Inherits getIntro and city!
```

> [!success] How It Works **Property Lookup for `obj2.getIntro()`:**
> 
> 1. Check `obj2` → Has `name: "John"` ✅
> 2. Check `obj2` → No `getIntro` method ❌
> 3. Check `obj2.__proto__` (which is `obj1`) → Has `getIntro` ✅
> 4. Check `obj2.__proto__` → No `city` ❌
> 5. Check `obj2.__proto__` (which is `obj1`) → Has `city: "Kanpur"` ✅
> 6. Execute: `console.log("John", "Kanpur")`

**Key Point:** `this` refers to `obj2`, so `this.name` is "John", but `city` is inherited from `obj1`!

---

### Example 2: Different Ways to Set Prototype

```javascript
let obj1 = {
  name: "Tarush",
  city: "Kanpur",
  getIntro: function () {
    console.log(this.name, this.city);
  },
};

let obj2 = {
  name: "John",
};

// Method 1: Loop through keys
for (let key of Object.keys(obj1)) {
  obj2.__proto__[key] = obj1[key];
}

// Method 2: Object.assign
Object.assign(obj2.__proto__, obj1);

// Method 3: Spread operator
obj2.__proto__ = { ...obj1 };

obj1.getIntro(); // "Tarush Kanpur"
obj2.getIntro(); // "John Kanpur"
```

> [!warning] Comparison of Methods
> 
> |Method|Creates New Object?|Copies Properties|Best Use|
> |---|---|---|---|
> |`obj2.__proto__ = obj1`|❌ No|❌ No (reference)|Direct inheritance|
> |Loop + assign|❌ No|✅ Yes|Selective copying|
> |`Object.assign`|❌ No|✅ Yes|Merge multiple objects|
> |Spread `{...obj1}`|✅ Yes|✅ Yes|Create new prototype|

---

## 🎯 Default Prototype Assignments

> [!info] By Default

### Built-in Prototype Relationships

```javascript
let arr = [];
let fn = function() {};
let obj = {};

// Default assignments:
arr.__proto__ === Array.prototype;     // true
fn.__proto__ === Function.prototype;   // true
obj.__proto__ === Object.prototype;    // true
```

### What's Inside?

**Array.prototype, Function.prototype, and Object.prototype contain:**

- 📦 Set of default properties
- 🔧 Set of default methods
- ✨ Automatically inherited by their respective entities

```javascript
// Array.prototype has:
// - push, pop, shift, unshift
// - map, filter, reduce, forEach
// - slice, splice, concat, join
// - and many more...

// Function.prototype has:
// - call, apply, bind
// - toString
// - and more...

// Object.prototype has:
// - toString, valueOf
// - hasOwnProperty, isPrototypeOf
// - propertyIsEnumerable
// - and more...
```

---

## 🔧 Extending Prototypes (Advanced)

### Adding Custom Properties to Prototypes

> [!warning] Global Impact If you append custom properties to built-in prototypes, **ALL instances** will have access!

#### Example 1: Extending Array.prototype

```javascript
// Add custom method to Array.prototype
Array.prototype.sum = function() {
  return this.reduce((acc, curr) => acc + curr, 0);
};

// Now ALL arrays have this method!
let arr1 = [1, 2, 3];
let arr2 = [10, 20, 30];

console.log(arr1.sum()); // 6
console.log(arr2.sum()); // 60
```

#### Example 2: Extending Function.prototype

```javascript
// Add custom method to Function.prototype
Function.prototype.defer = function(ms) {
  setTimeout(this, ms);
};

// Now ALL functions have this method!
function greet() {
  console.log('Hello!');
}

greet.defer(2000); // Executes after 2 seconds
```

#### Example 3: Extending Object.prototype

```javascript
// Add custom method to Object.prototype
Object.prototype.describe = function() {
  return `Object with ${Object.keys(this).length} properties`;
};

// Now EVERYTHING has this method! (dangerous)
let obj = { name: 'Alice', age: 25 };
let arr = [1, 2, 3];
let fn = function() {};

console.log(obj.describe()); // "Object with 2 properties"
console.log(arr.describe()); // "Object with 3 properties" (arrays too!)
console.log(fn.describe());  // "Object with 0 properties" (functions too!)
```

> [!danger] Cascading Effect **If you append any property to `Object.prototype`:**
> 
> - ✅ All objects can access it
> - ✅ All arrays can access it (inherit from Object)
> - ✅ All functions can access it (inherit from Object)
> - ⚠️ This affects EVERYTHING in JavaScript!

---

## 📋 The Two Golden Rules

> [!abstract] Critical Rules to Remember

### Rule 1: Modifying `__proto__` (Instance-Level)

```javascript
let obj = {};
obj.__proto__.customProperty = 'value';
```

> [!important] Rule 1 **ANY PROPERTY APPENDED TO THE `__proto__` OBJECT WILL BE ACCESSIBLE BY THAT OBJECT IN WHICH WE MODIFIED THE `__proto__` OBJECT.**
> 
> - 🎯 Affects specific instance
> - 🔒 Local to that object
> - ✅ Safe for individual customization

**Example:**

```javascript
let obj1 = {};
let obj2 = {};

obj1.__proto__.greeting = 'Hello';

console.log(obj1.greeting); // "Hello" ✅
console.log(obj2.greeting); // "Hello" ✅ (also affected!)

// Why? Because both obj1 and obj2 share Object.prototype!
```

---

### Rule 2: Modifying `.prototype` (Group-Level)

```javascript
Array.prototype.customMethod = function() { /* ... */ };
```

> [!important] Rule 2 **ANY PROPERTY APPENDED TO THE `ENTITY.prototype` OBJECT WILL BE ACCESSIBLE BY ALL THE OBJECTS FOR THAT GROUP OF ENTITY.**
> 
> - 🌍 Affects all instances globally
> - 👥 Available to entire entity group
> - ⚠️ Use with caution!

**Example:**

```javascript
// Extend Array.prototype
Array.prototype.first = function() {
  return this[0];
};

// ALL arrays now have this method
let arr1 = [1, 2, 3];
let arr2 = ['a', 'b', 'c'];
let arr3 = [];

console.log(arr1.first()); // 1
console.log(arr2.first()); // "a"
console.log(arr3.first()); // undefined

// Even arrays created later will have it!
let arr4 = [10, 20];
console.log(arr4.first()); // 10 ✅
```

---

## 📊 Comparison: `__proto__` vs `.prototype`

|Feature|`__proto__`|`.prototype`|
|---|---|---|
|**What is it?**|Actual prototype object|Template for new instances|
|**Exists on**|Every object|Constructor functions only|
|**Points to**|Parent prototype|Object with shared properties|
|**Modification scope**|Instance-level (but shared)|All instances of that type|
|**Use case**|Read prototype chain|Extend built-in types|
|**Standard?**|❌ Deprecated (use `Object.getPrototypeOf()`)|✅ Standard|

### Visual Example

```javascript
function Person(name) {
  this.name = name;
}

Person.prototype.greet = function() {
  console.log(`Hi, I'm ${this.name}`);
};

const person1 = new Person('Alice');
const person2 = new Person('Bob');

// __proto__ points to prototype
console.log(person1.__proto__ === Person.prototype); // true
console.log(person2.__proto__ === Person.prototype); // true

// Both instances share the same prototype
console.log(person1.__proto__ === person2.__proto__); // true
```

**Diagram:**

```
Person.prototype ← { greet: function() {} }
     ↑                      ↑
     |                      |
person1.__proto__    person2.__proto__
     ↑                      ↑
     |                      |
  person1              person2
{ name: 'Alice' }   { name: 'Bob' }
```

---

## ⚠️ Best Practices & Warnings

### ❌ DON'T: Modify Built-in Prototypes

```javascript
// ❌ BAD: Modifying built-in prototypes
Array.prototype.clear = function() {
  this.length = 0;
};

// Problems:
// - May conflict with future JavaScript features
// - Can break third-party libraries
// - Affects ALL arrays in the application
// - Hard to debug issues
```

### ✅ DO: Create Your Own Prototype Chain

```javascript
// ✅ GOOD: Create custom objects with inheritance
const animal = {
  eat() {
    console.log('Eating...');
  }
};

const dog = Object.create(animal);
dog.bark = function() {
  console.log('Woof!');
};

dog.eat();  // Inherited from animal
dog.bark(); // Own method
```

### ✅ DO: Use Modern Alternatives

```javascript
// ✅ Instead of __proto__ (deprecated)
// Use Object.getPrototypeOf()
console.log(Object.getPrototypeOf(arr) === Array.prototype);

// Use Object.setPrototypeOf() (if you must)
Object.setPrototypeOf(obj2, obj1);

// Or better: Object.create()
const obj2 = Object.create(obj1);
```

---

## 🎓 Key Takeaways

> [!abstract] Summary

### Prototypal Inheritance:

- 🔗 **`__proto__`** enables inheritance in JavaScript
- 🌳 Every entity has a **prototype chain**
- 🎯 Property lookup follows the chain upward
- 🏁 Chain ends at `Object.prototype` → `null`

### The Prototype Chain:

- Arrays → `Array.prototype` → `Object.prototype` → `null`
- Functions → `Function.prototype` → `Object.prototype` → `null`
- Objects → `Object.prototype` → `null`

### Everything is an Object:

- 🌍 All types ultimately inherit from `Object.prototype`
- ✅ This is why everything has `.toString()`, `.valueOf()`, etc.

### Two Ways to Extend:

1. **`__proto__`** - Instance-level (affects specific object)
2. **`.prototype`** - Type-level (affects all instances)

### Best Practices:

- ✅ Use `Object.create()` for inheritance
- ✅ Use `Object.getPrototypeOf()` instead of `__proto__`
- ❌ Don't modify built-in prototypes
- ⚠️ Be careful with global modifications

### Remember:

> **Prototypal inheritance is the foundation of JavaScript's object system.**
> 
> Understanding `__proto__` and `.prototype` is essential for mastering JavaScript's object-oriented features.

---

## Next topic: [[Map, Filter and Reduce]]