# React Testing Complete Guide

## 📋 Table of Contents

- [[#Why Testing Matters]]
- [[#Types of Testing]]
- [[#Setup & Configuration]]
- [[#Writing Test Cases]]
- [[#Testing Components]]
- [[#Advanced Testing Patterns]]
- [[#Best Practices]]

---

##  Why Testing Matters

### Benefits of Testing

|Benefit|Description|
|---|---|
|**Confidence**|Deploy with confidence knowing your code works|
|**Regression Prevention**|Catch bugs before they reach production|
|**Documentation**|Tests serve as living documentation|
|**Refactoring Safety**|Refactor fearlessly with test coverage|
|**Faster Development**|Find bugs early, fix them quickly|
|**Better Design**|Writing testable code leads to better architecture|

### The Cost of Not Testing

```
┌─────────────────────────────────────────────────┐
│         TIME TO FIX BUGS BY STAGE               │
├─────────────────────────────────────────────────┤
│  Development (with tests):     Minutes  ✅      │
│  QA/Staging:                   Hours    ⚠️      │
│  Production:                   Days     ❌      │
│  + Lost trust, revenue, users          😱      │
└─────────────────────────────────────────────────┘
```

---

## Types of Testing

### Testing Pyramid

```
                    ╱╲
                   ╱  ╲
                  ╱ E2E╲        ← Few, Slow, Expensive
                 ╱──────╲
                ╱        ╲
               ╱   INT    ╲     ← Some, Medium Speed
              ╱────────────╲
             ╱              ╲
            ╱      UNIT      ╲  ← Many, Fast, Cheap
           ╱──────────────────╲
          ╱____________________╲
```

---

### 1️⃣ Unit Testing

> **Definition**: Testing individual components or functions in isolation.

**Characteristics**:

- ✅ Fast execution (milliseconds)
- ✅ Easy to debug (isolated failures)
- ✅ High coverage possible
- ✅ No external dependencies

**Example Scenarios**:

```javascript
✓ Does the button component render correctly?
✓ Does the utility function calculate tax correctly?
✓ Does the form validation work as expected?
✓ Does the component handle props correctly?
```

**Code Example**:

```javascript
// Function to test
const add = (a, b) => a + b;

// Unit test
test('add function returns sum of two numbers', () => {
  expect(add(2, 3)).toBe(5);
  expect(add(-1, 1)).toBe(0);
  expect(add(0, 0)).toBe(0);
});
```

---

### 2️⃣ Integration Testing

> **Definition**: Testing how multiple components work together.

**Characteristics**:

- ⚡ Moderate speed
- 🔍 Tests component interactions
- 🔗 May involve multiple modules
- 📊 Tests data flow between components

**Example Scenarios**:

```javascript
✓ Does the form submit data to the API correctly?
✓ Do parent and child components communicate properly?
✓ Does the shopping cart update when items are added?
✓ Does Redux state update correctly across components?
```

**Code Example**:

```javascript
// Integration test
test('form submission updates user list', async () => {
  render(<UserManagementPage />);
  
  // User interaction
  fireEvent.change(screen.getByLabelText('Name'), { 
    target: { value: 'John' } 
  });
  fireEvent.click(screen.getByText('Add User'));
  
  // Verify integration
  expect(await screen.findByText('John')).toBeInTheDocument();
});
```

---

### 3️⃣ End-to-End (E2E) Testing

> **Definition**: Testing complete user workflows from start to finish.

**Characteristics**:

- 🐌 Slow execution (seconds to minutes)
- 🌐 Tests entire application stack
- 🔧 Requires full environment setup
- 💰 Expensive to maintain

**Example Scenarios**:

```javascript
✓ User can sign up, log in, and make a purchase
✓ User can browse products, add to cart, and checkout
✓ Admin can create, edit, and delete content
✓ User can upload image, add caption, and share post
```

**Tools**: Cypress, Playwright, Selenium

**Code Example** (Cypress):

```javascript
describe('User checkout flow', () => {
  it('completes full purchase journey', () => {
    cy.visit('/');
    cy.findByText('Products').click();
    cy.findByText('Add to Cart').click();
    cy.findByText('Checkout').click();
    cy.get('input[name="email"]').type('user@example.com');
    cy.findByText('Complete Purchase').click();
    cy.contains('Order Confirmed').should('be.visible');
  });
});
```

---

### Comparison Table

|Aspect|Unit|Integration|E2E|
|---|---|---|---|
|**Speed**|⚡⚡⚡ Fast|⚡⚡ Medium|⚡ Slow|
|**Cost**|💰 Low|💰💰 Medium|💰💰💰 High|
|**Confidence**|🎯 Low|🎯🎯 Medium|🎯🎯🎯 High|
|**Debugging**|✅ Easy|⚠️ Moderate|❌ Hard|
|**Maintenance**|✅ Easy|⚠️ Moderate|❌ Hard|
|**Quantity**|Many|Some|Few|

---

##  Setup & Configuration

### Step-by-Step Setup Guide

#### 1. Install React Testing Library

```bash
npm install --save-dev @testing-library/react
```

**What it does**: Provides utilities to render and test React components.

---

#### 2. Install Jest

```bash
npm install --save-dev jest
```

**What it does**: JavaScript testing framework that runs tests.

---

#### 3. Install Babel Dependencies

```bash
npm install --save-dev @babel/preset-react @babel/preset-env
```

**Why needed**: Transform JSX and modern JavaScript for Jest.

---

#### 4. Configure Babel

Create `babel.config.js`:

```javascript
module.exports = {
  presets: [
    ['@babel/preset-env', { targets: { node: 'current' } }],
    ['@babel/preset-react', { runtime: 'automatic' }]
  ]
};
```

**What it does**: Tells Babel how to transform code for testing.

---

#### 5. Configure Parcel (Important!)

Create `.parcelrc`:

```json
{
  "extends": "@parcel/config-default",
  "transformers": {
    "*.{js,mjs,jsx,cjs,ts,tsx}": [
      "@parcel/transformer-js",
      "@parcel/transformer-react-refresh-wrap"
    ]
  }
}
```

**Why needed**:

- Parcel has built-in transpiler (written in Rust, super fast!)
- Custom Babel config would activate Babel transpiler
- `.parcelrc` tells Parcel to ignore custom Babel config
- Parcel continues using its fast transpiler
- Babel only used for Jest testing

**Without this**:

```
You write Babel config → Babel activates → Slower builds 🐌
```

**With this**:

```
You write Babel config → Parcel ignores it → Fast builds ⚡
                      → Jest uses it → Tests work ✅
```

---

#### 6. Initialize Jest Configuration

```bash
npx jest --init
```

**Interactive prompts**:

```
✔ Would you like to use Jest when running "test" script in package.json? … yes
✔ Would you like to use Typescript for the configuration file? … no
✔ Choose the test environment: › jsdom (browser-like)
✔ Do you want Jest to add coverage collection? … yes
✔ Which provider should be used to instrument code for coverage? › babel
✔ Automatically clear mock calls and instances between every test? … yes
```

**Generates**: `jest.config.js`

---

#### 7. Install jsdom

```bash
npm install --save-dev jest-environment-jsdom
```

**Why needed**:

- Tests run in Node.js (no browser APIs)
- jsdom simulates browser environment
- Provides `document`, `window`, DOM APIs
- **Note**: Jest included jsdom before v28, now separate package

---

#### 8. Install jest-dom

```bash
npm install --save-dev @testing-library/jest-dom
```

**What it provides**: Custom matchers for better assertions

```javascript
// Without jest-dom
expect(element.getAttribute('disabled')).toBe(null);

// With jest-dom ✨
expect(element).not.toBeDisabled();
```

**Setup**: Create `src/setupTests.js`

```javascript
import '@testing-library/jest-dom';
```

Update `jest.config.js`:

```javascript
module.exports = {
  setupFilesAfterEnv: ['<rootDir>/src/setupTests.js'],
  testEnvironment: 'jsdom'
};
```

---

### Final package.json

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  },
  "devDependencies": {
    "@babel/preset-env": "^7.22.0",
    "@babel/preset-react": "^7.22.0",
    "@testing-library/jest-dom": "^6.1.0",
    "@testing-library/react": "^14.0.0",
    "jest": "^29.6.0",
    "jest-environment-jsdom": "^29.6.0"
  }
}
```

---

## Writing Test Cases

### Basic Test Structure

```javascript
// __tests__/example.test.js

// AAA Pattern: Arrange, Act, Assert

test('description of what is being tested', () => {
  // Arrange: Set up test data
  const input = 5;
  
  // Act: Execute the code being tested
  const result = double(input);
  
  // Assert: Verify the result
  expect(result).toBe(10);
});
```

---

### Test Functions: `test` vs `it`

Both are **identical**! Use whichever reads better.

```javascript
// Using 'test'
test('adds two numbers correctly', () => {
  expect(add(2, 3)).toBe(5);
});

// Using 'it' (reads like natural language)
it('adds two numbers correctly', () => {
  expect(add(2, 3)).toBe(5);
});

// Reading: "It adds two numbers correctly"
```

---

### Grouping Tests with `describe`

```javascript
describe('Math Utilities', () => {
  describe('add function', () => {
    test('adds positive numbers', () => {
      expect(add(2, 3)).toBe(5);
    });
    
    test('adds negative numbers', () => {
      expect(add(-2, -3)).toBe(-5);
    });
    
    test('handles zero', () => {
      expect(add(0, 5)).toBe(5);
    });
  });
  
  describe('subtract function', () => {
    test('subtracts positive numbers', () => {
      expect(subtract(5, 3)).toBe(2);
    });
  });
});
```

**Output**:

```
Math Utilities
  add function
    ✓ adds positive numbers
    ✓ adds negative numbers
    ✓ handles zero
  subtract function
    ✓ subtracts positive numbers
```

---

### Common Jest Matchers

```javascript
// Equality
expect(value).toBe(5);                    // Strict equality (===)
expect(value).toEqual({ a: 1 });          // Deep equality (objects/arrays)

// Truthiness
expect(value).toBeTruthy();               // Truthy value
expect(value).toBeFalsy();                // Falsy value
expect(value).toBeNull();                 // Null
expect(value).toBeUndefined();            // Undefined
expect(value).toBeDefined();              // Not undefined

// Numbers
expect(value).toBeGreaterThan(3);
expect(value).toBeGreaterThanOrEqual(3);
expect(value).toBeLessThan(5);
expect(value).toBeCloseTo(0.3);           // Floating point

// Strings
expect(string).toMatch(/pattern/);        // Regex match
expect(string).toContain('substring');

// Arrays/Iterables
expect(array).toContain(item);
expect(array).toHaveLength(3);

// Objects
expect(obj).toHaveProperty('key');
expect(obj).toMatchObject({ a: 1 });

// Functions
expect(fn).toThrow();
expect(fn).toThrow('error message');

// Async
await expect(promise).resolves.toBe(value);
await expect(promise).rejects.toThrow();
```

---

##  Testing Components

### Example 1: Basic Component Test (Contact Component)

#### Component Code

```javascript
// Contact.jsx
const Contact = () => {
  return (
    <div>
      <h1>Contact Us</h1>
      <p>Have questions? Reach out to us!</p>
      <input 
        type="text" 
        placeholder="Your name" 
        data-testid="name-input"
      />
      <button>Submit</button>
    </div>
  );
};

export default Contact;
```

#### Test Code

```javascript
// __tests__/Contact.test.js
import { render, screen } from '@testing-library/react';
import Contact from '../Contact';

describe('Contact Component', () => {
  test('should render contact heading', () => {
    // Arrange & Act
    render(<Contact />);
    
    // Assert
    const heading = screen.getByText('Contact Us');
    expect(heading).toBeInTheDocument();
  });
  
  test('should render input field', () => {
    render(<Contact />);
    
    const input = screen.getByPlaceholderText('Your name');
    expect(input).toBeInTheDocument();
  });
  
  test('should render submit button', () => {
    render(<Contact />);
    
    const button = screen.getByRole('button', { name: 'Submit' });
    expect(button).toBeInTheDocument();
  });
  
  test('should have all contact form elements', () => {
    render(<Contact />);
    
    // Multiple assertions
    expect(screen.getByText('Contact Us')).toBeInTheDocument();
    expect(screen.getByText(/have questions/i)).toBeInTheDocument();
    expect(screen.getByPlaceholderText('Your name')).toBeInTheDocument();
    expect(screen.getByRole('button')).toBeInTheDocument();
  });
});
```

**Key Concepts**:

- `render()`: Renders component in test environment
- `screen`: Query rendered elements
- `getByText()`: Find element by text content
- `getByRole()`: Find by accessibility role
- `/pattern/i`: Case-insensitive regex

---

### Example 2: Component with Redux (Header Component)

#### Component Code

```javascript
// Header.jsx
import { useSelector } from 'react-redux';
import { Link } from 'react-router-dom';

const Header = () => {
  const cartItems = useSelector((store) => store.cart.items);
  
  return (
    <nav>
      <Link to="/">Home</Link>
      <Link to="/cart">Cart ({cartItems.length})</Link>
    </nav>
  );
};

export default Header;
```

#### Test Code

```javascript
// __tests__/Header.test.js
import { render, screen, fireEvent } from '@testing-library/react';
import { Provider } from 'react-redux';
import { BrowserRouter } from 'react-router-dom';
import { configureStore } from '@reduxjs/toolkit';
import Header from '../Header';
import cartReducer from '../store/cartSlice';

// Helper function to render with all providers
const renderWithProviders = (component) => {
  const store = configureStore({
    reducer: {
      cart: cartReducer
    },
    preloadedState: {
      cart: {
        items: [{ id: 1, name: 'Pizza' }]
      }
    }
  });
  
  return render(
    <Provider store={store}>
      <BrowserRouter>
        {component}
      </BrowserRouter>
    </Provider>
  );
};

describe('Header Component', () => {
  test('should render header with navigation links', () => {
    renderWithProviders(<Header />);
    
    expect(screen.getByText('Home')).toBeInTheDocument();
    expect(screen.getByText(/Cart/)).toBeInTheDocument();
  });
  
  test('should display correct cart items count', () => {
    renderWithProviders(<Header />);
    
    // Using regex to match "Cart (1)"
    expect(screen.getByText(/Cart \(1\)/)).toBeInTheDocument();
  });
  
  test('should navigate on link click', () => {
    renderWithProviders(<Header />);
    
    const homeLink = screen.getByText('Home');
    fireEvent.click(homeLink);
    
    // Link should be active
    expect(homeLink).toHaveAttribute('href', '/');
  });
});
```

**Advanced Concepts**:

- **Provider Wrapping**: Redux components need `<Provider>`
- **BrowserRouter**: Components using React Router need router context
- **configureStore**: Create test store with initial state
- **preloadedState**: Set initial state for testing
- **fireEvent**: Simulate user interactions
- **Regex matching**: `/Cart \(1\)/` matches "Cart (1)"

---

### Example 3: Component with Props (RestaurantCard)

#### Component Code

```javascript
// RestaurantCard.jsx
const RestaurantCard = ({ restaurant }) => {
  const { name, cuisine, rating, deliveryTime } = restaurant;
  
  return (
    <div className="restaurant-card">
      <h3>{name}</h3>
      <p>{cuisine}</p>
      <div className="rating">{rating} ⭐</div>
      <span>{deliveryTime} mins</span>
    </div>
  );
};

export default RestaurantCard;
```

#### Test Code

```javascript
// __tests__/RestaurantCard.test.js
import { render, screen } from '@testing-library/react';
import RestaurantCard from '../RestaurantCard';

describe('RestaurantCard Component', () => {
  const mockRestaurant = {
    name: 'Pizza Palace',
    cuisine: 'Italian',
    rating: 4.5,
    deliveryTime: 30
  };
  
  test('should render restaurant name', () => {
    render(<RestaurantCard restaurant={mockRestaurant} />);
    
    expect(screen.getByText('Pizza Palace')).toBeInTheDocument();
  });
  
  test('should render all restaurant details', () => {
    render(<RestaurantCard restaurant={mockRestaurant} />);
    
    expect(screen.getByText('Pizza Palace')).toBeInTheDocument();
    expect(screen.getByText('Italian')).toBeInTheDocument();
    expect(screen.getByText(/4\.5/)).toBeInTheDocument();
    expect(screen.getByText(/30 mins/)).toBeInTheDocument();
  });
  
  test('should handle different restaurant data', () => {
    const differentRestaurant = {
      name: 'Burger Joint',
      cuisine: 'American',
      rating: 4.0,
      deliveryTime: 25
    };
    
    render(<RestaurantCard restaurant={differentRestaurant} />);
    
    expect(screen.getByText('Burger Joint')).toBeInTheDocument();
    expect(screen.getByText('American')).toBeInTheDocument();
  });
  
  test('should display rating with star emoji', () => {
    render(<RestaurantCard restaurant={mockRestaurant} />);
    
    const ratingElement = screen.getByText(/4\.5 ⭐/);
    expect(ratingElement).toBeInTheDocument();
    expect(ratingElement).toHaveClass('rating');
  });
});
```

**Key Concepts**:

- **Mock Data**: Create test data that matches component props
- **Props Testing**: Verify component handles different props correctly
- **Class Testing**: `toHaveClass()` verifies CSS classes
- **Regex Escaping**: `\.` escapes the dot in "4.5"

---

##  Advanced Testing Patterns

### Testing User Interactions

```javascript
import { render, screen, fireEvent } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

test('user can fill and submit form', async () => {
  const handleSubmit = jest.fn();
  render(<ContactForm onSubmit={handleSubmit} />);
  
  // Using fireEvent (synchronous)
  fireEvent.change(screen.getByLabelText('Email'), {
    target: { value: 'test@example.com' }
  });
  
  // Using userEvent (recommended - more realistic)
  await userEvent.type(screen.getByLabelText('Message'), 'Hello!');
  await userEvent.click(screen.getByRole('button', { name: 'Send' }));
  
  expect(handleSubmit).toHaveBeenCalledWith({
    email: 'test@example.com',
    message: 'Hello!'
  });
});
```

---

### Testing Async Operations

```javascript
test('loads and displays user data', async () => {
  // Mock API response
  global.fetch = jest.fn(() =>
    Promise.resolve({
      json: () => Promise.resolve({ name: 'John Doe' })
    })
  );
  
  render(<UserProfile userId="123" />);
  
  // Wait for element to appear
  const userName = await screen.findByText('John Doe');
  expect(userName).toBeInTheDocument();
  
  // Cleanup
  global.fetch.mockRestore();
});
```

---

### Snapshot Testing

```javascript
test('component matches snapshot', () => {
  const { container } = render(<Header />);
  expect(container).toMatchSnapshot();
});

// First run: Creates snapshot file
// Future runs: Compares to saved snapshot
// Update snapshots: npm test -- -u
```

---

##  Best Practices

### 1. Test Behavior, Not Implementation

```javascript
// ❌ Bad: Testing implementation details
test('calls useState hook', () => {
  const { result } = renderHook(() => useState(0));
  expect(result.current).toBeDefined();
});

// ✅ Good: Testing user-facing behavior
test('increments counter when button clicked', () => {
  render(<Counter />);
  fireEvent.click(screen.getByText('Increment'));
  expect(screen.getByText('Count: 1')).toBeInTheDocument();
});
```

---

### 2. Use Accessible Queries (Priority)

```javascript
// ✅ Best: Accessible to everyone (including screen readers)
screen.getByRole('button', { name: 'Submit' })
screen.getByLabelText('Email')
screen.getByPlaceholderText('Enter name')
screen.getByText('Welcome')

// ⚠️ Use sparingly
screen.getByTestId('submit-button')  // Only when necessary

// ❌ Avoid
screen.getByClassName('btn-primary')  // Implementation detail
```

---

### 3. Keep Tests Isolated

```javascript
// ❌ Bad: Tests depend on each other
let user;
test('creates user', () => {
  user = createUser('John');
});
test('updates user', () => {
  updateUser(user, 'Jane');  // Depends on previous test!
});

// ✅ Good: Each test is independent
test('creates user', () => {
  const user = createUser('John');
  expect(user.name).toBe('John');
});
test('updates user', () => {
  const user = createUser('John');
  updateUser(user, 'Jane');
  expect(user.name).toBe('Jane');
});
```

---

### 4. Use Descriptive Test Names

```javascript
// ❌ Bad
test('button test', () => { ... });

// ✅ Good
test('disables submit button when form is invalid', () => { ... });
test('shows error message when email format is incorrect', () => { ... });
```

---

### 5. Don't Test Third-Party Libraries

```javascript
// ❌ Bad: Testing Redux library
test('useSelector returns state', () => {
  const state = useSelector(s => s.user);
  expect(state).toBeDefined();
});

// ✅ Good: Testing your code
test('displays user name from Redux state', () => {
  render(<UserProfile />);
  expect(screen.getByText('John Doe')).toBeInTheDocument();
});
```

---

## 🎓 Testing Checklist

### For Each Component

- [ ] Renders without crashing
- [ ] Displays correct content with default props
- [ ] Handles different prop values correctly
- [ ] Responds to user interactions appropriately
- [ ] Shows correct states (loading, error, success)
- [ ] Integrates correctly with Redux/Context
- [ ] Handles edge cases (empty data, null values)
- [ ] Accessibility requirements met

---

## 📊 Code Coverage

### Running Coverage Reports

```bash
# Generate coverage report
npm test -- --coverage

# Coverage with watch mode
npm test -- --coverage --watchAll
```

### Coverage Metrics

```
-------------|---------|----------|---------|---------|-------------------
File         | % Stmts | % Branch | % Funcs | % Lines | Uncovered Lines
-------------|---------|----------|---------|---------|-------------------
All files    |   85.5  |   78.2   |   90.1  |   85.5  |
 Header.jsx  |   100   |   100    |   100   |   100   |
 Contact.jsx |   80    |   75     |   85    |   80    | 15-18
-------------|---------|----------|---------|---------|-------------------
```

**Metrics Explained**:

- **Statements**: % of code statements executed
- **Branches**: % of if/else paths tested
- **Functions**: % of functions called
- **Lines**: % of code lines executed

### Coverage Goals

- **Minimum**: 80% coverage
- **Good**: 85-90% coverage
- **Excellent**: 90%+ coverage
- **100%**: Not always necessary or practical

---

## 🎯 Common Testing Scenarios

### Testing Forms

```javascript
test('validates email format', async () => {
  render(<LoginForm />);
  
  const emailInput = screen.getByLabelText('Email');
  await userEvent.type(emailInput, 'invalid-email');
  await userEvent.click(screen.getByText('Submit'));
  
  expect(screen.getByText('Invalid email format')).toBeInTheDocument();
});
```

### Testing Conditional Rendering