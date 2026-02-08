# Modern React Complete Guide 🚀
> A compact, interview-ready guide to master React in 2026

---

## Table of Contents
1. [What is React?](#1-what-is-react)
2. [Setting Up Your Environment](#2-setting-up-your-environment)
3. [JSX - JavaScript XML](#3-jsx---javascript-xml)
4. [Components](#4-components)
5. [Props](#5-props)
6. [State with useState](#6-state-with-usestate)
7. [Event Handling](#7-event-handling)
8. [Conditional Rendering](#8-conditional-rendering)
9. [Lists and Keys](#9-lists-and-keys)
10. [useEffect Hook](#10-useeffect-hook)
11. [useRef Hook](#11-useref-hook)
12. [useContext Hook](#12-usecontext-hook)
13. [useReducer Hook](#13-usereducer-hook)
14. [useMemo and useCallback](#14-usememo-and-usecallback)
15. [Custom Hooks](#15-custom-hooks)
16. [React Router](#16-react-router)
17. [Forms in React](#17-forms-in-react)
18. [API Calls & Data Fetching](#18-api-calls--data-fetching)
19. [Error Boundaries](#19-error-boundaries)
20. [React Performance Optimization](#20-react-performance-optimization)
21. [Testing React Components](#21-testing-react-components)
22. [Common Interview Questions](#22-common-interview-questions)

---

## 1. What is React?

React is a **JavaScript library** for building user interfaces, created by Facebook (Meta). It uses a **component-based architecture** where you build UIs from small, reusable pieces.

### Key Concepts:
- **Virtual DOM**: React creates a lightweight copy of the actual DOM. When state changes, React compares the virtual DOM with the real DOM and updates only what changed (reconciliation).
- **Declarative**: You describe WHAT you want, not HOW to do it. React handles the DOM manipulation.
- **Component-Based**: Everything is a component - reusable, self-contained pieces of UI.
- **Unidirectional Data Flow**: Data flows from parent to child via props.

```jsx
// This is a React component - simple, declarative, reusable
function Welcome() {
  return <h1>Hello, React!</h1>;
}
```

---

## 2. Setting Up Your Environment

### Option 1: Vite (Recommended - Fast!)
```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

### Option 2: Create React App (Legacy, but still works)
```bash
npx create-react-app my-react-app
cd my-react-app
npm start
```

### Option 3: Next.js (For production apps with SSR)
```bash
npx create-next-app@latest my-next-app
cd my-next-app
npm run dev
```

### Project Structure (Vite):
```
my-react-app/
├── src/
│   ├── App.jsx        # Main component
│   ├── main.jsx       # Entry point
│   ├── components/    # Your components
│   └── assets/        # Images, styles
├── public/            # Static files
├── index.html
├── package.json
└── vite.config.js
```

---

## 3. JSX - JavaScript XML

JSX is a syntax extension that lets you write HTML-like code in JavaScript. It gets compiled to regular JavaScript function calls.

### JSX Rules:
```jsx
function JsxExamples() {
  const name = "React Developer";
  const isLoggedIn = true;

  return (
    // Rule 1: Must return a single parent element
    <div>
      {/* Rule 2: Use className instead of class */}
      <h1 className="title">Welcome!</h1>
      
      {/* Rule 3: Use curly braces {} for JavaScript expressions */}
      <p>Hello, {name}</p>
      <p>2 + 2 = {2 + 2}</p>
      
      {/* Rule 4: Self-closing tags must end with /> */}
      <img src="logo.png" alt="Logo" />
      <input type="text" />
      
      {/* Rule 5: Use camelCase for attributes */}
      <button onClick={() => alert('Clicked!')}>Click Me</button>
      <label htmlFor="email">Email:</label>
      
      {/* Rule 6: Inline styles use objects with camelCase */}
      <p style={{ color: 'blue', fontSize: '18px' }}>Styled text</p>
      
      {/* Rule 7: Conditional content */}
      {isLoggedIn && <p>You are logged in!</p>}
      {isLoggedIn ? <p>Welcome back!</p> : <p>Please log in</p>}
    </div>
  );
}
```

### Fragments - Avoid Extra DOM Nodes:
```jsx
// Instead of wrapping in a div, use Fragment
function FragmentExample() {
  return (
    <>
      <h1>Title</h1>
      <p>Paragraph</p>
    </>
  );
}

// Or with key (for lists)
import { Fragment } from 'react';
function ListItem({ items }) {
  return items.map(item => (
    <Fragment key={item.id}>
      <dt>{item.term}</dt>
      <dd>{item.description}</dd>
    </Fragment>
  ));
}
```

---

## 4. Components

Components are the building blocks of React apps. Modern React uses **functional components** with hooks.

### Functional Components:
```jsx
// Simple component
function Greeting() {
  return <h1>Hello World!</h1>;
}

// Arrow function syntax (equally valid)
const Greeting = () => {
  return <h1>Hello World!</h1>;
};

// Implicit return for simple components
const Greeting = () => <h1>Hello World!</h1>;
```

### Component Composition:
```jsx
// Header.jsx
function Header() {
  return (
    <header>
      <Logo />
      <Navigation />
    </header>
  );
}

// App.jsx - Composing components together
function App() {
  return (
    <div className="app">
      <Header />
      <Main />
      <Footer />
    </div>
  );
}
```

### Exporting Components:
```jsx
// Named export
export function Button() {
  return <button>Click me</button>;
}
// Import: import { Button } from './Button';

// Default export
export default function Button() {
  return <button>Click me</button>;
}
// Import: import Button from './Button';
```

---

## 5. Props

Props (properties) are how you pass data from parent to child components. They are **read-only** - a child cannot modify its props.

### Basic Props:
```jsx
// Parent passes props
function App() {
  return (
    <UserCard 
      name="John Doe" 
      age={25} 
      isAdmin={true}
      hobbies={['reading', 'gaming']}
    />
  );
}

// Child receives props
function UserCard(props) {
  return (
    <div className="user-card">
      <h2>{props.name}</h2>
      <p>Age: {props.age}</p>
      <p>Admin: {props.isAdmin ? 'Yes' : 'No'}</p>
      <p>Hobbies: {props.hobbies.join(', ')}</p>
    </div>
  );
}
```

### Destructuring Props (Preferred):
```jsx
function UserCard({ name, age, isAdmin, hobbies }) {
  return (
    <div className="user-card">
      <h2>{name}</h2>
      <p>Age: {age}</p>
      <p>Admin: {isAdmin ? 'Yes' : 'No'}</p>
      <p>Hobbies: {hobbies.join(', ')}</p>
    </div>
  );
}
```

### Default Props:
```jsx
function Button({ text = "Click me", color = "blue", size = "medium" }) {
  return (
    <button className={`btn btn-${color} btn-${size}`}>
      {text}
    </button>
  );
}

// Usage
<Button />                          // Uses all defaults
<Button text="Submit" />            // Custom text, default color & size
<Button text="Delete" color="red" /> // Custom text & color
```

### Children Prop:
```jsx
// Wrapper component that accepts children
function Card({ title, children }) {
  return (
    <div className="card">
      <h3 className="card-title">{title}</h3>
      <div className="card-body">
        {children}  {/* Whatever you put between <Card>...</Card> */}
      </div>
    </div>
  );
}

// Usage
function App() {
  return (
    <Card title="User Profile">
      <p>Name: John Doe</p>
      <p>Email: john@example.com</p>
      <button>Edit Profile</button>
    </Card>
  );
}
```

### Spreading Props:
```jsx
function App() {
  const buttonProps = {
    text: "Submit",
    color: "green",
    size: "large",
    onClick: () => console.log('Clicked!')
  };

  return <Button {...buttonProps} />;
}
```

---

## 6. State with useState

State is data that changes over time. When state changes, React re-renders the component to reflect the new data.

### Basic useState:
```jsx
import { useState } from 'react';

function Counter() {
  // useState returns [currentValue, setterFunction]
  const [count, setCount] = useState(0);  // 0 is the initial value

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setCount(count - 1)}>Decrement</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

### Multiple State Variables:
```jsx
function UserForm() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [age, setAge] = useState(0);

  return (
    <form>
      <input 
        value={name} 
        onChange={(e) => setName(e.target.value)} 
        placeholder="Name"
      />
      <input 
        value={email} 
        onChange={(e) => setEmail(e.target.value)} 
        placeholder="Email"
      />
      <input 
        type="number"
        value={age} 
        onChange={(e) => setAge(Number(e.target.value))} 
        placeholder="Age"
      />
    </form>
  );
}
```

### State with Objects:
```jsx
function UserProfile() {
  const [user, setUser] = useState({
    name: 'John',
    email: 'john@example.com',
    age: 25
  });

  // ⚠️ IMPORTANT: Never mutate state directly!
  // ❌ Wrong: user.name = 'Jane';
  
  // ✅ Correct: Create a new object with spread operator
  const updateName = (newName) => {
    setUser({ ...user, name: newName });
  };

  // Or using functional update for safety
  const updateEmail = (newEmail) => {
    setUser(prevUser => ({ ...prevUser, email: newEmail }));
  };

  return (
    <div>
      <p>Name: {user.name}</p>
      <p>Email: {user.email}</p>
      <button onClick={() => updateName('Jane')}>Change Name</button>
    </div>
  );
}
```

### State with Arrays:
```jsx
function TodoList() {
  const [todos, setTodos] = useState([
    { id: 1, text: 'Learn React', done: false },
    { id: 2, text: 'Build a project', done: false }
  ]);

  // Add item
  const addTodo = (text) => {
    setTodos([...todos, { id: Date.now(), text, done: false }]);
  };

  // Remove item
  const removeTodo = (id) => {
    setTodos(todos.filter(todo => todo.id !== id));
  };

  // Update item
  const toggleTodo = (id) => {
    setTodos(todos.map(todo => 
      todo.id === id ? { ...todo, done: !todo.done } : todo
    ));
  };

  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>
          <span style={{ textDecoration: todo.done ? 'line-through' : 'none' }}>
            {todo.text}
          </span>
          <button onClick={() => toggleTodo(todo.id)}>Toggle</button>
          <button onClick={() => removeTodo(todo.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

### Functional Updates (When new state depends on previous):
```jsx
function Counter() {
  const [count, setCount] = useState(0);

  // ⚠️ This can be problematic with async updates
  const incrementWrong = () => {
    setCount(count + 1);
    setCount(count + 1);  // Still uses old count value!
  };

  // ✅ Correct: Use functional update
  const incrementRight = () => {
    setCount(prev => prev + 1);
    setCount(prev => prev + 1);  // Correctly increments twice
  };

  return <button onClick={incrementRight}>Count: {count}</button>;
}
```

---

## 7. Event Handling

React uses camelCase event names and passes functions, not strings.

### Common Events:
```jsx
function EventExamples() {
  // Click events
  const handleClick = () => {
    console.log('Button clicked!');
  };

  // Event with parameter
  const handleItemClick = (id) => {
    console.log(`Item ${id} clicked`);
  };

  // Event object
  const handleInputChange = (event) => {
    console.log('Input value:', event.target.value);
  };

  // Form submit
  const handleSubmit = (event) => {
    event.preventDefault();  // Prevent page reload
    console.log('Form submitted!');
  };

  // Keyboard events
  const handleKeyDown = (event) => {
    if (event.key === 'Enter') {
      console.log('Enter pressed!');
    }
  };

  return (
    <div>
      {/* Basic click */}
      <button onClick={handleClick}>Click Me</button>
      
      {/* Click with parameter - use arrow function */}
      <button onClick={() => handleItemClick(123)}>Item 123</button>
      
      {/* Input change */}
      <input onChange={handleInputChange} onKeyDown={handleKeyDown} />
      
      {/* Form submit */}
      <form onSubmit={handleSubmit}>
        <button type="submit">Submit</button>
      </form>
      
      {/* Mouse events */}
      <div 
        onMouseEnter={() => console.log('Mouse entered')}
        onMouseLeave={() => console.log('Mouse left')}
      >
        Hover me
      </div>
      
      {/* Focus events */}
      <input 
        onFocus={() => console.log('Focused')}
        onBlur={() => console.log('Blurred')}
      />
    </div>
  );
}
```

### Common Event Types:
| Event | Description |
|-------|-------------|
| `onClick` | Mouse click |
| `onChange` | Input value change |
| `onSubmit` | Form submission |
| `onKeyDown/onKeyUp` | Keyboard events |
| `onFocus/onBlur` | Focus events |
| `onMouseEnter/onMouseLeave` | Mouse hover |
| `onScroll` | Scroll events |

---

## 8. Conditional Rendering

Showing different UI based on conditions.

### Methods:
```jsx
function ConditionalExamples({ isLoggedIn, user, notifications, status }) {
  
  // Method 1: If/else (outside JSX)
  if (!isLoggedIn) {
    return <LoginButton />;
  }

  // Method 2: Ternary operator (inline)
  return (
    <div>
      {isLoggedIn ? <UserDashboard /> : <LoginPrompt />}
      
      {/* Method 3: Logical AND (&&) - show if true */}
      {isLoggedIn && <WelcomeMessage user={user} />}
      
      {/* Method 4: Logical OR (||) - fallback value */}
      <p>Welcome, {user.name || 'Guest'}</p>
      
      {/* Method 5: Nullish coalescing (??) - fallback for null/undefined */}
      <p>Notifications: {notifications ?? 'None'}</p>
      
      {/* Method 6: Multiple conditions */}
      {status === 'loading' && <Spinner />}
      {status === 'error' && <ErrorMessage />}
      {status === 'success' && <SuccessMessage />}
    </div>
  );
}
```

### Rendering Nothing:
```jsx
function Notification({ message, show }) {
  // Return null to render nothing
  if (!show) {
    return null;
  }
  
  return <div className="notification">{message}</div>;
}
```

### Early Return Pattern:
```jsx
function UserProfile({ user, isLoading, error }) {
  // Handle edge cases first
  if (isLoading) return <Spinner />;
  if (error) return <ErrorMessage error={error} />;
  if (!user) return <p>No user found</p>;

  // Main render
  return (
    <div className="profile">
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

---

## 9. Lists and Keys

Rendering arrays of data with the `map()` function.

### Basic List Rendering:
```jsx
function FruitList() {
  const fruits = ['Apple', 'Banana', 'Orange', 'Mango'];

  return (
    <ul>
      {fruits.map((fruit, index) => (
        // ⚠️ Using index as key is not ideal, but works for static lists
        <li key={index}>{fruit}</li>
      ))}
    </ul>
  );
}
```

### List with Unique IDs (Preferred):
```jsx
function UserList() {
  const users = [
    { id: 1, name: 'Alice', email: 'alice@example.com' },
    { id: 2, name: 'Bob', email: 'bob@example.com' },
    { id: 3, name: 'Charlie', email: 'charlie@example.com' }
  ];

  return (
    <div className="user-list">
      {users.map(user => (
        // ✅ Always use unique, stable IDs as keys
        <div key={user.id} className="user-card">
          <h3>{user.name}</h3>
          <p>{user.email}</p>
        </div>
      ))}
    </div>
  );
}
```

### Why Keys Matter:
```jsx
/*
Keys help React identify which items have changed, been added, or removed.
Without keys, React may re-render items incorrectly, causing:
- Performance issues
- State bugs (wrong item gets updated)
- Animation glitches

Key Rules:
1. Must be unique among siblings
2. Should be stable (don't use Math.random())
3. Use item IDs from your data, not array index (when possible)
*/

// ❌ Bad: Using index (problematic if list reorders)
{items.map((item, index) => <Item key={index} {...item} />)}

// ✅ Good: Using unique ID
{items.map(item => <Item key={item.id} {...item} />)}
```

### Extracting List Items to Components:
```jsx
// Separate component for list items
function TodoItem({ todo, onToggle, onDelete }) {
  return (
    <li className={todo.done ? 'completed' : ''}>
      <span onClick={() => onToggle(todo.id)}>{todo.text}</span>
      <button onClick={() => onDelete(todo.id)}>Delete</button>
    </li>
  );
}

// Parent component
function TodoList({ todos, onToggle, onDelete }) {
  return (
    <ul>
      {todos.map(todo => (
        <TodoItem 
          key={todo.id}
          todo={todo}
          onToggle={onToggle}
          onDelete={onDelete}
        />
      ))}
    </ul>
  );
}
```

---

## 10. useEffect Hook

`useEffect` handles side effects: data fetching, subscriptions, DOM manipulation, timers, etc.

### Basic Syntax:
```jsx
import { useEffect, useState } from 'react';

function Component() {
  useEffect(() => {
    // Side effect code here
    console.log('Effect ran!');

    // Optional cleanup function
    return () => {
      console.log('Cleanup ran!');
    };
  }, [/* dependencies */]);
}
```

### Dependency Array Patterns:
```jsx
function EffectPatterns({ userId, searchTerm }) {
  // Pattern 1: Run on EVERY render (rarely needed)
  useEffect(() => {
    console.log('Runs after every render');
  }); // No dependency array

  // Pattern 2: Run ONCE on mount (empty array)
  useEffect(() => {
    console.log('Runs only once when component mounts');
    fetchInitialData();
  }, []);

  // Pattern 3: Run when specific values change
  useEffect(() => {
    console.log('Runs when userId changes');
    fetchUserData(userId);
  }, [userId]);

  // Pattern 4: Run when ANY listed dependency changes
  useEffect(() => {
    console.log('Runs when userId OR searchTerm changes');
    searchUsers(userId, searchTerm);
  }, [userId, searchTerm]);
}
```

### Data Fetching Example:
```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    // Reset state when userId changes
    setLoading(true);
    setError(null);

    // Fetch data
    fetch(`https://api.example.com/users/${userId}`)
      .then(response => {
        if (!response.ok) throw new Error('User not found');
        return response.json();
      })
      .then(data => {
        setUser(data);
        setLoading(false);
      })
      .catch(err => {
        setError(err.message);
        setLoading(false);
      });
  }, [userId]); // Re-fetch when userId changes

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;
  return <div>{user.name}</div>;
}
```

### Cleanup Function (Important!):
```jsx
function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    // Set up interval
    const intervalId = setInterval(() => {
      setSeconds(prev => prev + 1);
    }, 1000);

    // Cleanup: Clear interval when component unmounts
    return () => {
      clearInterval(intervalId);
    };
  }, []);

  return <p>Seconds: {seconds}</p>;
}

// Event listener cleanup
function WindowSize() {
  const [size, setSize] = useState(window.innerWidth);

  useEffect(() => {
    const handleResize = () => setSize(window.innerWidth);
    
    window.addEventListener('resize', handleResize);
    
    // Cleanup
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  return <p>Window width: {size}px</p>;
}
```

### Common useEffect Mistakes:
```jsx
// ❌ Mistake 1: Missing dependency
const [count, setCount] = useState(0);
useEffect(() => {
  document.title = `Count: ${count}`;
}, []); // Bug: count is not in dependencies!

// ✅ Fix: Include all dependencies
useEffect(() => {
  document.title = `Count: ${count}`;
}, [count]);

// ❌ Mistake 2: Object/array as dependency (causes infinite loop)
const options = { page: 1 }; // New object every render!
useEffect(() => {
  fetchData(options);
}, [options]); // Infinite loop!

// ✅ Fix: Use primitive values or useMemo
useEffect(() => {
  fetchData({ page: 1 });
}, [page]); // Use the primitive value
```

---

## 11. useRef Hook

`useRef` creates a mutable reference that persists across renders without causing re-renders.

### Accessing DOM Elements:
```jsx
import { useRef, useEffect } from 'react';

function TextInput() {
  const inputRef = useRef(null);

  // Focus input on mount
  useEffect(() => {
    inputRef.current.focus();
  }, []);

  const handleClick = () => {
    // Access DOM element directly
    inputRef.current.select();
  };

  return (
    <div>
      <input ref={inputRef} type="text" placeholder="Type here..." />
      <button onClick={handleClick}>Select All</button>
    </div>
  );
}
```

### Storing Mutable Values:
```jsx
function Stopwatch() {
  const [time, setTime] = useState(0);
  const [isRunning, setIsRunning] = useState(false);
  const intervalRef = useRef(null); // Stores interval ID

  const start = () => {
    setIsRunning(true);
    intervalRef.current = setInterval(() => {
      setTime(prev => prev + 1);
    }, 1000);
  };

  const stop = () => {
    setIsRunning(false);
    clearInterval(intervalRef.current);
  };

  const reset = () => {
    stop();
    setTime(0);
  };

  // Cleanup on unmount
  useEffect(() => {
    return () => clearInterval(intervalRef.current);
  }, []);

  return (
    <div>
      <p>Time: {time}s</p>
      <button onClick={start} disabled={isRunning}>Start</button>
      <button onClick={stop} disabled={!isRunning}>Stop</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}
```

### Tracking Previous Value:
```jsx
function Counter() {
  const [count, setCount] = useState(0);
  const prevCountRef = useRef();

  useEffect(() => {
    prevCountRef.current = count; // Update after render
  });

  const prevCount = prevCountRef.current;

  return (
    <div>
      <p>Current: {count}, Previous: {prevCount}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

### Key Differences: useState vs useRef
| Feature | useState | useRef |
|---------|----------|--------|
| Triggers re-render | Yes | No |
| Persists across renders | Yes | Yes |
| Use for | UI state | DOM access, timers, previous values |

---

## 12. useContext Hook

Context provides a way to pass data through the component tree without prop drilling.

### Creating and Using Context:
```jsx
import { createContext, useContext, useState } from 'react';

// Step 1: Create Context
const ThemeContext = createContext();

// Step 2: Create Provider Component
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');

  const toggleTheme = () => {
    setTheme(prev => prev === 'light' ? 'dark' : 'light');
  };

  // Value to be shared
  const value = { theme, toggleTheme };

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}

// Step 3: Create custom hook for easy access
function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
}

// Step 4: Wrap app with Provider
function App() {
  return (
    <ThemeProvider>
      <Header />
      <Main />
      <Footer />
    </ThemeProvider>
  );
}

// Step 5: Use context in any child component
function Header() {
  const { theme, toggleTheme } = useTheme();

  return (
    <header className={theme}>
      <h1>My App</h1>
      <button onClick={toggleTheme}>
        Switch to {theme === 'light' ? 'dark' : 'light'} mode
      </button>
    </header>
  );
}
```

### Real-World Example: Auth Context
```jsx
import { createContext, useContext, useState, useEffect } from 'react';

const AuthContext = createContext();

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Check if user is logged in on mount
    const savedUser = localStorage.getItem('user');
    if (savedUser) {
      setUser(JSON.parse(savedUser));
    }
    setLoading(false);
  }, []);

  const login = async (email, password) => {
    const response = await fetch('/api/login', {
      method: 'POST',
      body: JSON.stringify({ email, password })
    });
    const userData = await response.json();
    setUser(userData);
    localStorage.setItem('user', JSON.stringify(userData));
  };

  const logout = () => {
    setUser(null);
    localStorage.removeItem('user');
  };

  return (
    <AuthContext.Provider value={{ user, login, logout, loading }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  return useContext(AuthContext);
}

// Usage in components
function ProfilePage() {
  const { user, logout } = useAuth();

  if (!user) return <Navigate to="/login" />;

  return (
    <div>
      <h1>Welcome, {user.name}</h1>
      <button onClick={logout}>Logout</button>
    </div>
  );
}
```

---

## 13. useReducer Hook

`useReducer` is an alternative to `useState` for complex state logic. It's like having a mini Redux in your component.

### Basic Pattern:
```jsx
import { useReducer } from 'react';

// Step 1: Define initial state
const initialState = { count: 0 };

// Step 2: Define reducer function
function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    case 'reset':
      return { count: 0 };
    case 'set':
      return { count: action.payload };
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

// Step 3: Use in component
function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
      <button onClick={() => dispatch({ type: 'set', payload: 100 })}>
        Set to 100
      </button>
    </div>
  );
}
```

### Complex Example: Todo App
```jsx
const initialState = {
  todos: [],
  filter: 'all', // 'all', 'active', 'completed'
  loading: false
};

function todoReducer(state, action) {
  switch (action.type) {
    case 'ADD_TODO':
      return {
        ...state,
        todos: [...state.todos, {
          id: Date.now(),
          text: action.payload,
          completed: false
        }]
      };
    case 'TOGGLE_TODO':
      return {
        ...state,
        todos: state.todos.map(todo =>
          todo.id === action.payload
            ? { ...todo, completed: !todo.completed }
            : todo
        )
      };
    case 'DELETE_TODO':
      return {
        ...state,
        todos: state.todos.filter(todo => todo.id !== action.payload)
      };
    case 'SET_FILTER':
      return { ...state, filter: action.payload };
    case 'CLEAR_COMPLETED':
      return {
        ...state,
        todos: state.todos.filter(todo => !todo.completed)
      };
    default:
      return state;
  }
}

function TodoApp() {
  const [state, dispatch] = useReducer(todoReducer, initialState);
  const [text, setText] = useState('');

  const filteredTodos = state.todos.filter(todo => {
    if (state.filter === 'active') return !todo.completed;
    if (state.filter === 'completed') return todo.completed;
    return true;
  });

  const handleSubmit = (e) => {
    e.preventDefault();
    if (text.trim()) {
      dispatch({ type: 'ADD_TODO', payload: text });
      setText('');
    }
  };

  return (
    <div>
      <form onSubmit={handleSubmit}>
        <input value={text} onChange={e => setText(e.target.value)} />
        <button type="submit">Add</button>
      </form>

      <div>
        <button onClick={() => dispatch({ type: 'SET_FILTER', payload: 'all' })}>
          All
        </button>
        <button onClick={() => dispatch({ type: 'SET_FILTER', payload: 'active' })}>
          Active
        </button>
        <button onClick={() => dispatch({ type: 'SET_FILTER', payload: 'completed' })}>
          Completed
        </button>
      </div>

      <ul>
        {filteredTodos.map(todo => (
          <li key={todo.id}>
            <span 
              onClick={() => dispatch({ type: 'TOGGLE_TODO', payload: todo.id })}
              style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}
            >
              {todo.text}
            </span>
            <button onClick={() => dispatch({ type: 'DELETE_TODO', payload: todo.id })}>
              Delete
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### When to Use useReducer vs useState:
| Use useState | Use useReducer |
|--------------|----------------|
| Simple primitive values | Complex state objects |
| Independent state pieces | Related state that updates together |
| Few state transitions | Many state transitions |
| Simple update logic | Complex update logic |

---

## 14. useMemo and useCallback

Performance optimization hooks that memoize values and functions.

### useMemo - Memoize Expensive Calculations:
```jsx
import { useMemo, useState } from 'react';

function ExpensiveComponent({ items, filter }) {
  // Without useMemo: runs on EVERY render
  // const filteredItems = items.filter(item => item.includes(filter));

  // With useMemo: only recalculates when items or filter changes
  const filteredItems = useMemo(() => {
    console.log('Filtering items...');
    return items.filter(item => item.name.includes(filter));
  }, [items, filter]);

  // Another example: sorting
  const sortedItems = useMemo(() => {
    console.log('Sorting items...');
    return [...filteredItems].sort((a, b) => a.name.localeCompare(b.name));
  }, [filteredItems]);

  return (
    <ul>
      {sortedItems.map(item => <li key={item.id}>{item.name}</li>)}
    </ul>
  );
}
```

### useCallback - Memoize Functions:
```jsx
import { useCallback, useState, memo } from 'react';

// Child component wrapped in memo
const Button = memo(function Button({ onClick, children }) {
  console.log(`Rendering: ${children}`);
  return <button onClick={onClick}>{children}</button>;
});

function Parent() {
  const [count, setCount] = useState(0);
  const [text, setText] = useState('');

  // Without useCallback: new function every render
  // const handleClick = () => setCount(c => c + 1);

  // With useCallback: same function reference
  const handleIncrement = useCallback(() => {
    setCount(c => c + 1);
  }, []); // Empty deps = never changes

  const handleDecrement = useCallback(() => {
    setCount(c => c - 1);
  }, []);

  return (
    <div>
      <p>Count: {count}</p>
      <input value={text} onChange={e => setText(e.target.value)} />
      
      {/* These buttons won't re-render when text changes */}
      <Button onClick={handleIncrement}>Increment</Button>
      <Button onClick={handleDecrement}>Decrement</Button>
    </div>
  );
}
```

### When to Use:
```jsx
/*
⚠️ Don't overuse! These hooks have overhead. Use when:

useMemo:
- Expensive calculations (filtering large arrays, complex math)
- Creating objects/arrays passed as deps to other hooks
- Values passed to memoized child components

useCallback:
- Functions passed to memoized child components (React.memo)
- Functions used in useEffect dependencies
- Functions passed to custom hooks

❌ Don't use for:
- Simple calculations
- Premature optimization
- Every function/value "just in case"
*/
```

### React.memo - Memoize Components:
```jsx
import { memo } from 'react';

// Only re-renders if props change
const UserCard = memo(function UserCard({ user, onSelect }) {
  console.log('UserCard rendered');
  return (
    <div onClick={() => onSelect(user.id)}>
      <h3>{user.name}</h3>
      <p>{user.email}</p>
    </div>
  );
});

// Custom comparison function
const UserCard = memo(
  function UserCard({ user }) {
    return <div>{user.name}</div>;
  },
  (prevProps, nextProps) => {
    // Return true if props are equal (skip re-render)
    return prevProps.user.id === nextProps.user.id;
  }
);
```

---

## 15. Custom Hooks

Custom hooks let you extract and reuse stateful logic between components.

### Rules of Hooks:
1. Only call hooks at the top level (not in loops, conditions, or nested functions)
2. Only call hooks from React functions (components or other hooks)
3. Custom hook names must start with "use"

### Example: useLocalStorage
```jsx
import { useState, useEffect } from 'react';

function useLocalStorage(key, initialValue) {
  // Get stored value or use initial
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });

  // Update localStorage when value changes
  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

// Usage
function Settings() {
  const [theme, setTheme] = useLocalStorage('theme', 'light');
  const [fontSize, setFontSize] = useLocalStorage('fontSize', 16);

  return (
    <div>
      <select value={theme} onChange={e => setTheme(e.target.value)}>
        <option value="light">Light</option>
        <option value="dark">Dark</option>
      </select>
      <input 
        type="range" 
        value={fontSize} 
        onChange={e => setFontSize(Number(e.target.value))}
        min="12" max="24"
      />
    </div>
  );
}
```

### Example: useFetch
```jsx
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let cancelled = false;

    async function fetchData() {
      try {
        setLoading(true);
        setError(null);
        const response = await fetch(url);
        if (!response.ok) throw new Error('Failed to fetch');
        const json = await response.json();
        if (!cancelled) {
          setData(json);
        }
      } catch (err) {
        if (!cancelled) {
          setError(err.message);
        }
      } finally {
        if (!cancelled) {
          setLoading(false);
        }
      }
    }

    fetchData();

    return () => {
      cancelled = true;
    };
  }, [url]);

  return { data, loading, error };
}

// Usage
function UserList() {
  const { data: users, loading, error } = useFetch('/api/users');

  if (loading) return <Spinner />;
  if (error) return <Error message={error} />;
  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

### Example: useDebounce
```jsx
function useDebounce(value, delay = 500) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

// Usage - Search with debounce
function SearchBox() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);
  const { data } = useFetch(`/api/search?q=${debouncedQuery}`);

  return (
    <div>
      <input 
        value={query}
        onChange={e => setQuery(e.target.value)}
        placeholder="Search..."
      />
      <SearchResults results={data} />
    </div>
  );
}
```

### Example: useToggle
```jsx
function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);
  
  const toggle = useCallback(() => setValue(v => !v), []);
  const setTrue = useCallback(() => setValue(true), []);
  const setFalse = useCallback(() => setValue(false), []);

  return { value, toggle, setTrue, setFalse };
}

// Usage
function Modal() {
  const { value: isOpen, toggle, setFalse: close } = useToggle();

  return (
    <>
      <button onClick={toggle}>Open Modal</button>
      {isOpen && (
        <div className="modal">
          <p>Modal Content</p>
          <button onClick={close}>Close</button>
        </div>
      )}
    </>
  );
}
```

---

## 16. React Router

React Router is the standard library for navigation in React apps.

### Installation:
```bash
npm install react-router-dom
```

### Basic Setup:
```jsx
import { BrowserRouter, Routes, Route, Link, NavLink } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      {/* Navigation */}
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
        <Link to="/users">Users</Link>
        
        {/* NavLink - adds 'active' class when route matches */}
        <NavLink 
          to="/contact"
          className={({ isActive }) => isActive ? 'active' : ''}
        >
          Contact
        </NavLink>
      </nav>

      {/* Route definitions */}
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/users" element={<Users />} />
        <Route path="/contact" element={<Contact />} />
        <Route path="*" element={<NotFound />} /> {/* 404 */}
      </Routes>
    </BrowserRouter>
  );
}
```

### Dynamic Routes & useParams:
```jsx
import { useParams } from 'react-router-dom';

// Route definition
<Route path="/users/:userId" element={<UserProfile />} />
<Route path="/posts/:postId/comments/:commentId" element={<Comment />} />

// Component
function UserProfile() {
  const { userId } = useParams();
  
  return <h1>User ID: {userId}</h1>;
}
```

### Programmatic Navigation:
```jsx
import { useNavigate } from 'react-router-dom';

function LoginForm() {
  const navigate = useNavigate();

  const handleSubmit = async (e) => {
    e.preventDefault();
    await login();
    
    // Navigate after action
    navigate('/dashboard');
    
    // Navigate with replace (no back button)
    navigate('/dashboard', { replace: true });
    
    // Go back
    navigate(-1);
  };

  return <form onSubmit={handleSubmit}>...</form>;
}
```

### Nested Routes & Outlet:
```jsx
import { Outlet } from 'react-router-dom';

// Parent route component
function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <nav>
        <Link to="profile">Profile</Link>
        <Link to="settings">Settings</Link>
      </nav>
      
      {/* Child routes render here */}
      <Outlet />
    </div>
  );
}

// Route configuration
<Route path="/dashboard" element={<Dashboard />}>
  <Route index element={<DashboardHome />} />
  <Route path="profile" element={<Profile />} />
  <Route path="settings" element={<Settings />} />
</Route>
```

### Protected Routes:
```jsx
import { Navigate, useLocation } from 'react-router-dom';
import { useAuth } from './AuthContext';

function ProtectedRoute({ children }) {
  const { user } = useAuth();
  const location = useLocation();

  if (!user) {
    // Redirect to login, save intended destination
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return children;
}

// Usage
<Route 
  path="/dashboard" 
  element={
    <ProtectedRoute>
      <Dashboard />
    </ProtectedRoute>
  } 
/>
```

### useSearchParams (Query Strings):
```jsx
import { useSearchParams } from 'react-router-dom';

function SearchPage() {
  const [searchParams, setSearchParams] = useSearchParams();
  
  const query = searchParams.get('q') || '';
  const page = parseInt(searchParams.get('page')) || 1;

  const handleSearch = (newQuery) => {
    setSearchParams({ q: newQuery, page: 1 });
  };

  return (
    <div>
      <input 
        value={query}
        onChange={e => handleSearch(e.target.value)}
      />
      <p>Page: {page}</p>
      <button onClick={() => setSearchParams({ q: query, page: page + 1 })}>
        Next Page
      </button>
    </div>
  );
}
```

---

## 17. Forms in React

### Controlled Components:
```jsx
function ControlledForm() {
  const [formData, setFormData] = useState({
    username: '',
    email: '',
    password: '',
    role: 'user',
    newsletter: false
  });

  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: type === 'checkbox' ? checked : value
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log('Form data:', formData);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        name="username"
        value={formData.username}
        onChange={handleChange}
        placeholder="Username"
      />
      
      <input
        type="email"
        name="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="Email"
      />
      
      <input
        type="password"
        name="password"
        value={formData.password}
        onChange={handleChange}
        placeholder="Password"
      />
      
      <select name="role" value={formData.role} onChange={handleChange}>
        <option value="user">User</option>
        <option value="admin">Admin</option>
      </select>
      
      <label>
        <input
          type="checkbox"
          name="newsletter"
          checked={formData.newsletter}
          onChange={handleChange}
        />
        Subscribe to newsletter
      </label>
      
      <button type="submit">Register</button>
    </form>
  );
}
```

### Form Validation:
```jsx
function ValidatedForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});

  const validate = () => {
    const newErrors = {};
    
    if (!email) {
      newErrors.email = 'Email is required';
    } else if (!/\S+@\S+\.\S+/.test(email)) {
      newErrors.email = 'Email is invalid';
    }
    
    if (!password) {
      newErrors.password = 'Password is required';
    } else if (password.length < 8) {
      newErrors.password = 'Password must be at least 8 characters';
    }
    
    return newErrors;
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const validationErrors = validate();
    setErrors(validationErrors);
    
    if (Object.keys(validationErrors).length === 0) {
      // Form is valid, submit!
      console.log('Submitting:', { email, password });
    }
  };

  const handleBlur = (field) => {
    setTouched(prev => ({ ...prev, [field]: true }));
    setErrors(validate());
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <input
          type="email"
          value={email}
          onChange={e => setEmail(e.target.value)}
          onBlur={() => handleBlur('email')}
          className={touched.email && errors.email ? 'error' : ''}
        />
        {touched.email && errors.email && (
          <span className="error-message">{errors.email}</span>
        )}
      </div>
      
      <div>
        <input
          type="password"
          value={password}
          onChange={e => setPassword(e.target.value)}
          onBlur={() => handleBlur('password')}
          className={touched.password && errors.password ? 'error' : ''}
        />
        {touched.password && errors.password && (
          <span className="error-message">{errors.password}</span>
        )}
      </div>
      
      <button type="submit">Submit</button>
    </form>
  );
}
```

### Using React Hook Form (Popular Library):
```bash
npm install react-hook-form
```

```jsx
import { useForm } from 'react-hook-form';

function HookForm() {
  const { 
    register, 
    handleSubmit, 
    formState: { errors, isSubmitting } 
  } = useForm();

  const onSubmit = async (data) => {
    await new Promise(r => setTimeout(r, 1000)); // Simulate API
    console.log(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input
        {...register('email', { 
          required: 'Email is required',
          pattern: {
            value: /\S+@\S+\.\S+/,
            message: 'Invalid email'
          }
        })}
        placeholder="Email"
      />
      {errors.email && <span>{errors.email.message}</span>}

      <input
        {...register('password', { 
          required: 'Password is required',
          minLength: {
            value: 8,
            message: 'Must be at least 8 characters'
          }
        })}
        type="password"
        placeholder="Password"
      />
      {errors.password && <span>{errors.password.message}</span>}

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Submitting...' : 'Submit'}
      </button>
    </form>
  );
}
```

---

## 18. API Calls & Data Fetching

### Using fetch:
```jsx
function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchUsers = async () => {
      try {
        const response = await fetch('https://api.example.com/users');
        if (!response.ok) throw new Error('Failed to fetch');
        const data = await response.json();
        setUsers(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };

    fetchUsers();
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;
  
  return (
    <ul>
      {users.map(user => <li key={user.id}>{user.name}</li>)}
    </ul>
  );
}
```

### POST Request:
```jsx
function CreateUser() {
  const [name, setName] = useState('');
  const [submitting, setSubmitting] = useState(false);

  const handleSubmit = async (e) => {
    e.preventDefault();
    setSubmitting(true);

    try {
      const response = await fetch('https://api.example.com/users', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({ name }),
      });

      if (!response.ok) throw new Error('Failed to create user');
      
      const newUser = await response.json();
      console.log('Created:', newUser);
      setName('');
    } catch (err) {
      console.error(err);
    } finally {
      setSubmitting(false);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={name} onChange={e => setName(e.target.value)} />
      <button disabled={submitting}>
        {submitting ? 'Creating...' : 'Create User'}
      </button>
    </form>
  );
}
```

### Using TanStack Query (React Query):
```bash
npm install @tanstack/react-query
```

```jsx
import { QueryClient, QueryClientProvider, useQuery, useMutation } from '@tanstack/react-query';

const queryClient = new QueryClient();

// Wrap app with provider
function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <UserList />
    </QueryClientProvider>
  );
}

// Fetching data
function UserList() {
  const { data: users, isLoading, error } = useQuery({
    queryKey: ['users'],
    queryFn: () => fetch('/api/users').then(res => res.json()),
  });

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error: {error.message}</p>;

  return (
    <ul>
      {users.map(user => <li key={user.id}>{user.name}</li>)}
    </ul>
  );
}

// Mutations (POST, PUT, DELETE)
function CreateUser() {
  const mutation = useMutation({
    mutationFn: (newUser) => {
      return fetch('/api/users', {
        method: 'POST',
        body: JSON.stringify(newUser),
      });
    },
    onSuccess: () => {
      // Invalidate and refetch
      queryClient.invalidateQueries({ queryKey: ['users'] });
    },
  });

  return (
    <button 
      onClick={() => mutation.mutate({ name: 'New User' })}
      disabled={mutation.isPending}
    >
      {mutation.isPending ? 'Creating...' : 'Add User'}
    </button>
  );
}
```

---

## 19. Error Boundaries

Error boundaries catch JavaScript errors in child components and display fallback UI.

```jsx
import { Component } from 'react';

// Must be a class component
class ErrorBoundary extends Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error:', error);
    console.error('Error Info:', errorInfo);
    // Log to error reporting service
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="error-fallback">
          <h2>Something went wrong</h2>
          <details>
            <summary>Error details</summary>
            <pre>{this.state.error?.message}</pre>
          </details>
          <button onClick={() => this.setState({ hasError: false })}>
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}

// Usage
function App() {
  return (
    <ErrorBoundary>
      <Header />
      <ErrorBoundary>
        {/* Nested boundary for specific sections */}
        <MainContent />
      </ErrorBoundary>
      <Footer />
    </ErrorBoundary>
  );
}
```

### Using react-error-boundary Library:
```bash
npm install react-error-boundary
```

```jsx
import { ErrorBoundary } from 'react-error-boundary';

function ErrorFallback({ error, resetErrorBoundary }) {
  return (
    <div role="alert">
      <p>Something went wrong:</p>
      <pre>{error.message}</pre>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}

function App() {
  return (
    <ErrorBoundary
      FallbackComponent={ErrorFallback}
      onReset={() => {
        // Reset app state
      }}
    >
      <MyComponent />
    </ErrorBoundary>
  );
}
```

---

## 20. React Performance Optimization

### 1. Avoid Unnecessary Re-renders:
```jsx
// Use React.memo for pure components
const ExpensiveComponent = React.memo(function ExpensiveComponent({ data }) {
  return <div>{/* Expensive rendering */}</div>;
});

// Use useCallback for event handlers
const handleClick = useCallback(() => {
  doSomething();
}, []);

// Use useMemo for expensive calculations
const sortedList = useMemo(() => {
  return [...list].sort((a, b) => a.name.localeCompare(b.name));
}, [list]);
```

### 2. Code Splitting with lazy():
```jsx
import { lazy, Suspense } from 'react';

// Lazy load components
const Dashboard = lazy(() => import('./Dashboard'));
const Settings = lazy(() => import('./Settings'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings" element={<Settings />} />
      </Routes>
    </Suspense>
  );
}
```

### 3. Virtualize Long Lists:
```bash
npm install @tanstack/react-virtual
```

```jsx
import { useVirtualizer } from '@tanstack/react-virtual';

function VirtualList({ items }) {
  const parentRef = useRef(null);

  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 50,
  });

  return (
    <div ref={parentRef} style={{ height: '400px', overflow: 'auto' }}>
      <div style={{ height: virtualizer.getTotalSize() }}>
        {virtualizer.getVirtualItems().map(virtualItem => (
          <div
            key={virtualItem.key}
            style={{
              position: 'absolute',
              top: virtualItem.start,
              height: virtualItem.size,
            }}
          >
            {items[virtualItem.index].name}
          </div>
        ))}
      </div>
    </div>
  );
}
```

### 4. Debounce/Throttle Events:
```jsx
function SearchInput() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);

  useEffect(() => {
    if (debouncedQuery) {
      searchAPI(debouncedQuery);
    }
  }, [debouncedQuery]);

  return <input value={query} onChange={e => setQuery(e.target.value)} />;
}
```

### 5. Optimize Images:
```jsx
// Use loading="lazy" for images below the fold
<img src="image.jpg" loading="lazy" alt="Description" />

// Use srcset for responsive images
<img
  src="small.jpg"
  srcSet="small.jpg 500w, medium.jpg 1000w, large.jpg 1500w"
  sizes="(max-width: 600px) 500px, (max-width: 1200px) 1000px, 1500px"
  alt="Description"
/>
```

---

## 21. Testing React Components

### Setting Up (with Vitest):
```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom
```

```js
// vite.config.js
export default defineConfig({
  test: {
    environment: 'jsdom',
    setupFiles: './src/test/setup.js',
  },
});

// src/test/setup.js
import '@testing-library/jest-dom';
```

### Basic Component Test:
```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';
import Counter from './Counter';

describe('Counter', () => {
  it('renders initial count', () => {
    render(<Counter initialCount={0} />);
    expect(screen.getByText('Count: 0')).toBeInTheDocument();
  });

  it('increments count when button clicked', async () => {
    const user = userEvent.setup();
    render(<Counter initialCount={0} />);
    
    await user.click(screen.getByRole('button', { name: /increment/i }));
    
    expect(screen.getByText('Count: 1')).toBeInTheDocument();
  });

  it('calls onChange when count changes', async () => {
    const handleChange = vi.fn();
    const user = userEvent.setup();
    
    render(<Counter initialCount={0} onChange={handleChange} />);
    await user.click(screen.getByRole('button', { name: /increment/i }));
    
    expect(handleChange).toHaveBeenCalledWith(1);
  });
});
```

### Testing Async Components:
```jsx
import { render, screen, waitFor } from '@testing-library/react';

// Mock fetch
global.fetch = vi.fn();

describe('UserProfile', () => {
  it('displays user after loading', async () => {
    fetch.mockResolvedValueOnce({
      ok: true,
      json: async () => ({ name: 'John Doe' }),
    });

    render(<UserProfile userId="1" />);
    
    // Check loading state
    expect(screen.getByText(/loading/i)).toBeInTheDocument();
    
    // Wait for data
    await waitFor(() => {
      expect(screen.getByText('John Doe')).toBeInTheDocument();
    });
  });

  it('displays error on fetch failure', async () => {
    fetch.mockRejectedValueOnce(new Error('Failed'));

    render(<UserProfile userId="1" />);
    
    await waitFor(() => {
      expect(screen.getByText(/error/i)).toBeInTheDocument();
    });
  });
});
```

### Common Queries:
```jsx
// By Role (preferred)
screen.getByRole('button', { name: /submit/i })
screen.getByRole('textbox', { name: /email/i })
screen.getByRole('heading', { level: 1 })

// By Text
screen.getByText('Hello World')
screen.getByText(/hello/i)  // regex, case insensitive

// By Label
screen.getByLabelText('Email')

// By Placeholder
screen.getByPlaceholderText('Enter email...')

// By Test ID (last resort)
screen.getByTestId('submit-button')

// Query variants:
// getBy... - throws if not found
// queryBy... - returns null if not found
// findBy... - async, waits for element
// getAllBy... - returns array
```

---

## 22. Common Interview Questions

### Q1: What is Virtual DOM?
**Answer:** The Virtual DOM is a lightweight JavaScript representation of the actual DOM. When state changes, React creates a new Virtual DOM tree, compares it with the previous one (diffing), and updates only the changed parts in the real DOM (reconciliation). This makes updates efficient.

### Q2: What's the difference between state and props?
**Answer:**
- **Props**: Passed from parent, read-only, controlled by parent
- **State**: Managed within component, mutable via setState, triggers re-render

### Q3: What are React Hooks?
**Answer:** Hooks are functions that let you use state and lifecycle features in functional components. Common hooks: `useState`, `useEffect`, `useContext`, `useRef`, `useMemo`, `useCallback`, `useReducer`.

### Q4: What is useEffect cleanup function?
**Answer:** The cleanup function runs before the component unmounts and before each re-execution of the effect. It's used to clean up subscriptions, timers, or event listeners to prevent memory leaks.

```jsx
useEffect(() => {
  const subscription = subscribe();
  return () => subscription.unsubscribe(); // Cleanup
}, []);
```

### Q5: What is the difference between useCallback and useMemo?
**Answer:**
- `useMemo`: Memoizes a **value/result** of a computation
- `useCallback`: Memoizes a **function** reference

```jsx
const memoizedValue = useMemo(() => expensiveCalculation(a, b), [a, b]);
const memoizedFn = useCallback(() => doSomething(a, b), [a, b]);
```

### Q6: What are controlled vs uncontrolled components?
**Answer:**
- **Controlled**: Form data handled by React state (value + onChange)
- **Uncontrolled**: Form data handled by DOM (using refs)

### Q7: What is prop drilling and how to avoid it?
**Answer:** Prop drilling is passing props through multiple levels of components. Solutions:
1. Context API
2. State management (Redux, Zustand)
3. Component composition

### Q8: What is React.memo()?
**Answer:** A higher-order component that memoizes a component, preventing re-renders if props haven't changed.

### Q9: What are keys in React and why are they important?
**Answer:** Keys help React identify which items changed in a list. They should be unique and stable. Without proper keys, React may incorrectly reuse DOM elements, causing bugs.

### Q10: What is the difference between useEffect and useLayoutEffect?
**Answer:**
- `useEffect`: Runs **after** paint (async, doesn't block rendering)
- `useLayoutEffect`: Runs **before** paint (sync, can block rendering)

Use `useLayoutEffect` for DOM measurements or mutations that need to happen before the user sees the update.

### Q11: How do you optimize React performance?
**Answer:**
1. Use `React.memo()` for pure components
2. Use `useMemo` and `useCallback` appropriately
3. Code splitting with `lazy()` and `Suspense`
4. Virtualize long lists
5. Avoid inline functions in render
6. Use proper keys in lists

### Q12: What is the React component lifecycle?
**Answer:** In functional components with hooks:
- **Mount**: Component renders, `useEffect` runs
- **Update**: State/props change, component re-renders, `useEffect` runs if deps changed
- **Unmount**: Cleanup functions run

### Q13: What is Context API?
**Answer:** Context provides a way to pass data through the component tree without prop drilling. Create context with `createContext`, provide with `Provider`, consume with `useContext`.

### Q14: What's the difference between useRef and useState?
**Answer:**
- `useState`: Changing value triggers re-render
- `useRef`: Changing `.current` does NOT trigger re-render

### Q15: What are Error Boundaries?
**Answer:** Error Boundaries are React components that catch JavaScript errors in child components, log them, and display a fallback UI. They must be class components using `componentDidCatch` and `getDerivedStateFromError`.

---

## Quick Reference Cheat Sheet

```jsx
// useState
const [state, setState] = useState(initialValue);
setState(newValue);
setState(prev => prev + 1);

// useEffect
useEffect(() => { /* effect */ }, [deps]);
useEffect(() => { return () => { /* cleanup */ } }, []);

// useContext
const value = useContext(MyContext);

// useRef
const ref = useRef(initialValue);
ref.current = newValue;
<input ref={ref} />

// useMemo
const memoized = useMemo(() => compute(a, b), [a, b]);

// useCallback
const fn = useCallback(() => doSomething(a), [a]);

// useReducer
const [state, dispatch] = useReducer(reducer, initialState);
dispatch({ type: 'ACTION', payload: data });

// Custom Hook
function useCustomHook() {
  const [state, setState] = useState();
  useEffect(() => {}, []);
  return { state };
}
```

---

## Next Steps

1. **Build Projects**: Todo app, Weather app, E-commerce site
2. **Learn State Management**: Zustand, Redux Toolkit
3. **Explore Full-stack**: Next.js, Remix
4. **Practice**: LeetCode React problems, build portfolio

---

*Created: February 2026 | Modern React 19+ Guide*
