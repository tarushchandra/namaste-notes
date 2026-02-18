## Overview

Classes in JavaScript provide a template for creating objects with shared properties and methods. They use prototype-based inheritance internally but offer a cleaner, more intuitive syntax.

## Basic Class Structure

### Class Declaration

```javascript
class ClassName {
  // Properties
  propertyName;
  
  // Constructor
  constructor(parameters) {
    this.propertyName = parameters;
  }
  
  // Methods
  methodName() {
    // method body
  }
}
```

### Key Components

#### 1. Properties

- Declared at the top of the class
- Store data specific to each instance
- Can be initialized in the constructor

#### 2. Constructor

- Special method called when creating a new instance
- Uses the `constructor` keyword
- Initializes object properties
- Only one constructor per class

#### 3. Methods

- Functions defined inside the class
- Automatically added to the prototype
- Accessible by all instances

## Creating Instances

```javascript
const instance = new ClassName(arguments);
```

The `new` keyword:

- Creates a new empty object
- Sets the prototype
- Calls the constructor
- Returns the new object

## Inheritance with `extends`

### Parent Class (Base/Super Class)

```javascript
class Vehicle {
  wheels;
  
  constructor(numberOfWheels) {
    this.wheels = numberOfWheels;
  }
  
  getWheels() {
    return this.wheels;
  }
}
```

### Child Class (Derived/Sub Class)

```javascript
class Car extends Vehicle {
  isEngineOnFront;
  
  constructor(numberOfWheels, isEngineOnFront) {
    super(numberOfWheels);  // Call parent constructor
    this.isEngineOnFront = isEngineOnFront;
  }
  
  getEngineInfo() {
    return `Engine is ${this.isEngineOnFront ? 'front' : 'rear'}`;
  }
}
```

## The `super` Keyword

### Purpose

- Calls the parent class constructor
- Access parent class methods

### Rules

- **Must** be called before using `this` in child constructor
- Passes arguments to parent constructor
- Required when child class has a constructor

### Example

```javascript
class Lamborghini extends Car {
  constructor(numberOfWheels, isEngineOnFront) {
    super(numberOfWheels, isEngineOnFront);  // Pass to Car
    // Now can use 'this'
    this.brand = "Lamborghini";
  }
}
```

## Method Overriding

Child classes can override parent methods:

```javascript
class Vehicle {
  getInfo() {
    return "This is a vehicle";
  }
}

class Car extends Vehicle {
  getInfo() {
    return "This is a car";  // Overrides parent method
  }
}
```

To call the parent's version:

```javascript
class Car extends Vehicle {
  getInfo() {
    return super.getInfo() + " - specifically a car";
  }
}
```

## Inheritance Chain

```
Vehicle (base class)
   ↓
Car (extends Vehicle)
   ↓
Lamborghini (extends Car)
```

- Lamborghini inherits from Car
- Lamborghini also inherits from Vehicle (through Car)
- Each child has access to all parent properties and methods

## Key Concepts from Example

### 1. Property Inheritance

```javascript
// Vehicle has 'wheels'
// Car inherits 'wheels' and adds 'isEngineOnFront'
// Lamborghini inherits both properties
```

### 2. Method Access

```javascript
let gallardo = new Lamborghini(4, false);
gallardo.getWheelsInfo();  // From Vehicle (grandparent)
gallardo.getEngineInfo();   // From Car (parent)
```

### 3. Constructor Chaining

```javascript
// Lamborghini constructor calls super()
// → Car constructor calls super()
// → Vehicle constructor executes
// Then flow returns back up the chain
```

## Best Practices

1. **Use meaningful names**: Classes should be nouns (Vehicle, Car)
2. **Keep constructors simple**: Just initialize properties
3. **Call super() first**: Before accessing `this` in child classes
4. **One responsibility**: Each class should have a clear purpose
5. **Avoid deep inheritance**: Usually 2-3 levels max

## Common Patterns

### Adding New Properties in Child

```javascript
class Car extends Vehicle {
  constructor(wheels, color) {
    super(wheels);
    this.color = color;  // New property
  }
}
```

### Extending Functionality

```javascript
class Car extends Vehicle {
  getWheelsInfo() {
    return super.getWheelsInfo() + ` and it's a car`;
  }
}
```

### Complete Override

```javascript
class Motorcycle extends Vehicle {
  getWheelsInfo() {
    return `This motorcycle has ${this.wheels} wheels`;
  }
}
```

## Memory and Performance

- Methods are stored on the prototype (shared)
- Properties are stored on each instance (unique)
- Inheritance creates a prototype chain
- Method lookup follows the chain until found

## Comparison: With vs Without Classes

### Without Classes (Old Style)

```javascript
function Vehicle(wheels) {
  this.wheels = wheels;
}
Vehicle.prototype.getWheels = function() {
  return this.wheels;
};
```

### With Classes (Modern)

```javascript
class Vehicle {
  constructor(wheels) {
    this.wheels = wheels;
  }
  getWheels() {
    return this.wheels;
  }
}
```

Both produce the same result, but classes are cleaner and more intuitive.

