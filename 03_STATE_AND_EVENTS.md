# 03 — State & Events (Making Things Interactive)

---

## 3.1 What is State?

State is **data that changes over time** and, when it changes, the component should **re-render** to reflect the new data.

**Props vs State — The Critical Difference:**

| | Props | State |
|---|---|---|
| **Who controls it?** | Parent component | The component itself |
| **Can the component change it?** | ❌ No (read-only) | ✅ Yes (via setter) |
| **Purpose** | Configure a component from outside | Track changing data inside |
| **Triggers re-render?** | Yes (when parent passes new props) | Yes (when setter is called) |

**Mental model:** Props are like function arguments. State is like local variables that persist between function calls.

---

## 3.2 useState — Deep Dive

### Basic Usage

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  //      ↑        ↑              ↑
  //   current   setter       initial
  //   value     function     value

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

### How useState Works Internally

When you call `useState(0)`, React:

1. **First render:** Creates a "slot" in memory for this component. Stores `0` in it. Returns `[0, setter]`.
2. **Re-render:** Reads the stored value from the slot. Returns `[currentValue, setter]`.

React uses the **order of hook calls** to match each `useState` to its slot. This is why hooks can't be inside conditions or loops.

```javascript
// Simplified internal representation
const fiber = {
  hooks: [
    { state: 0 },        // First useState call → count
    { state: '' },       // Second useState call → name
    { state: false },    // Third useState call → isOpen
  ],
  hookIndex: 0  // Reset to 0 on each render
};
```

Each time `useState` is called during a render, React reads `hooks[hookIndex]` and increments `hookIndex`. This is why **the order of hooks must be the same on every render**.

### Why State Updates Don't Immediately Reflect

```jsx
function Example() {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    setCount(count + 1);
    console.log(count);  // Still 0! Not 1!
    
    setCount(count + 1);
    console.log(count);  // Still 0!
    // Both setCount calls use count = 0, so result is 1, not 2
  };
}
```

**Why?** `count` is a **closure variable**. It captured the value `0` when the component rendered. Calling `setCount` doesn't change the variable — it tells React to **schedule a re-render** with the new value. The new value won't be available until the next render.

### Functional Updates — The Solution

```jsx
const handleClick = () => {
  setCount(prev => prev + 1);  // prev = 0 → result = 1
  setCount(prev => prev + 1);  // prev = 1 → result = 2
  setCount(prev => prev + 1);  // prev = 2 → result = 3
  // Final count: 3 ✅
};
```

**Why this works:** When you pass a function to `setCount`, React **queues** the updates. Each function receives the **latest pending value**, not the stale closure value.

```
Queue: [prev => prev + 1, prev => prev + 1, prev => prev + 1]
Process: 0 → 1 → 2 → 3
Final state: 3
```

**Rule of thumb:** Use functional updates whenever the new state depends on the previous state.

### State Batching

React **batches** multiple state updates into a single re-render:

```jsx
function Example() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');
  const [isOpen, setIsOpen] = useState(false);

  const handleClick = () => {
    setCount(1);         // Queued
    setName('Rahul');    // Queued
    setIsOpen(true);     // Queued
    // React does NOT re-render 3 times!
    // It batches all three and re-renders ONCE
  };
}
```

**Why batch?** Performance. Re-rendering is the most expensive operation in React. Batching ensures that even if you update 10 state variables in one event handler, the component only re-renders once.

**React 18+ batches ALL updates automatically** — in event handlers, timeouts, promises, and native events. (React 17 only batched inside React event handlers.)

### Lazy Initialization

```jsx
// ❌ This runs the expensive function on EVERY render
const [data, setData] = useState(expensiveComputation());

// ✅ This runs the expensive function only on the FIRST render
const [data, setData] = useState(() => expensiveComputation());
```

**Why?** When you pass a value, it's evaluated before being passed. When you pass a function, React only calls it during the first render and ignores it on subsequent renders.

---

## 3.3 State with Objects and Arrays

### Updating Objects — Always Create a New Object

```jsx
const [user, setUser] = useState({ name: 'Rahul', age: 25, city: 'Delhi' });

// ❌ WRONG — mutating the existing object
const handleChange = () => {
  user.name = 'Amit';  // Mutation!
  setUser(user);       // Same reference → React thinks nothing changed!
};

// ✅ CORRECT — create a new object with the spread operator
const handleChange = () => {
  setUser({ ...user, name: 'Amit' });
  // Creates: { name: 'Amit', age: 25, city: 'Delhi' }
};
```

**Why?** React uses `Object.is()` (reference comparison) to check if state changed:
```javascript
const oldState = { name: 'Rahul' };
oldState.name = 'Amit';
Object.is(oldState, oldState);  // true — same reference! React skips re-render!

const newState = { ...oldState, name: 'Amit' };
Object.is(oldState, newState);  // false — different reference! React re-renders!
```

### Updating Nested Objects

```jsx
const [profile, setProfile] = useState({
  name: 'Rahul',
  address: {
    city: 'Delhi',
    pin: '110001'
  }
});

// ❌ WRONG — only copies the top level, address is still the same reference
setProfile({ ...profile, address: { city: 'Mumbai' } });
// This LOSES the pin code!

// ✅ CORRECT — spread at each level of nesting
setProfile({
  ...profile,
  address: {
    ...profile.address,
    city: 'Mumbai'    // Only change city, keep pin
  }
});
```

### Updating Arrays

```jsx
const [items, setItems] = useState(['Apple', 'Banana', 'Cherry']);

// ADD an item
setItems([...items, 'Date']);                          // Append
setItems(['Elderberry', ...items]);                    // Prepend

// REMOVE an item
setItems(items.filter(item => item !== 'Banana'));      // Remove by value
setItems(items.filter((_, index) => index !== 1));      // Remove by index

// UPDATE an item
setItems(items.map(item => 
  item === 'Banana' ? 'Blueberry' : item
));

// INSERT at specific position
const newItems = [...items.slice(0, 2), 'Coconut', ...items.slice(2)];
setItems(newItems);
```

**Methods that MUTATE (never use directly on state):** `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`

**Methods that return NEW arrays (safe to use):** `map`, `filter`, `slice`, `concat`, `[...spread]`

```jsx
// If you need to sort, create a copy first
setItems([...items].sort());  // [...items] creates a copy, then .sort() mutates the copy
```

---

## 3.4 Events in React — Synthetic Events

### What Are Synthetic Events?

React wraps the browser's native events in its own **SyntheticEvent** system:

```jsx
function Button() {
  const handleClick = (e) => {
    // e is a SyntheticEvent, not a native browser event
    console.log(e);              // SyntheticEvent
    console.log(e.nativeEvent);  // The actual browser MouseEvent
  };

  return <button onClick={handleClick}>Click</button>;
}
```

**Why?** 
1. **Cross-browser consistency** — events work the same in all browsers
2. **Performance** — React uses event delegation (one listener on root, not one per element)
3. **Pooling** (React 16) — events were recycled for performance (removed in React 17+)

### Event Naming Convention

```jsx
// HTML (lowercase)
<button onclick="handleClick()">

// React (camelCase, function reference not string)
<button onClick={handleClick}>
```

### Passing Arguments to Event Handlers

```jsx
// ❌ WRONG — calls the function immediately during render!
<button onClick={deleteItem(id)}>Delete</button>

// ✅ Wrap in arrow function
<button onClick={() => deleteItem(id)}>Delete</button>

// ✅ Or use a handler that returns a function
const handleDelete = (id) => () => {
  // Delete logic here
};
<button onClick={handleDelete(id)}>Delete</button>
```

### Common Events

```jsx
// Mouse
<button onClick={handler}>Click</button>
<div onMouseEnter={handler}>Hover me</div>
<div onMouseLeave={handler}>Leave me</div>

// Keyboard
<input onKeyDown={handler} />    // Key pressed down
<input onKeyUp={handler} />      // Key released
<input onKeyPress={handler} />   // Deprecated! Use onKeyDown

// Form
<input onChange={handler} />      // Value changed
<form onSubmit={handler}>        // Form submitted
<input onFocus={handler} />      // Input focused
<input onBlur={handler} />       // Input lost focus

// Scroll
<div onScroll={handler}>Scroll me</div>
```

### Preventing Default Behavior

```jsx
function LoginForm() {
  const handleSubmit = (e) => {
    e.preventDefault();  // Prevents page reload on form submit
    // Handle form data...
  };

  return <form onSubmit={handleSubmit}>...</form>;
}
```

### Event Propagation (Bubbling)

```jsx
function App() {
  return (
    <div onClick={() => console.log('div clicked')}>
      <button onClick={(e) => {
        e.stopPropagation();  // Prevents the click from reaching the div
        console.log('button clicked');
      }}>
        Click me
      </button>
    </div>
  );
}
// Without stopPropagation: logs "button clicked" then "div clicked"
// With stopPropagation: logs only "button clicked"
```

---

## 3.5 Controlled vs Uncontrolled Components

### Controlled Component (React Manages the Value)

```jsx
function SearchBar() {
  const [query, setQuery] = useState('');

  return (
    <input
      type="text"
      value={query}              // React controls the value
      onChange={(e) => setQuery(e.target.value)}  // Every keystroke updates state
    />
  );
}
```

**How it works:**
1. User types "a"
2. Browser fires onChange event
3. `setQuery('a')` is called
4. Component re-renders
5. Input displays "a" because `value={query}` and `query` is now "a"

**The input CANNOT show anything other than what's in state.** React is the "single source of truth."

### Uncontrolled Component (DOM Manages the Value)

```jsx
function SearchBar() {
  const inputRef = useRef(null);

  const handleSubmit = () => {
    console.log(inputRef.current.value);  // Read directly from DOM
  };

  return (
    <input
      type="text"
      ref={inputRef}
      defaultValue="initial text"  // Note: defaultValue, not value
    />
  );
}
```

### When to Use Which?

| Use Case | Controlled | Uncontrolled |
|----------|-----------|-------------|
| Form validation on every keystroke | ✅ | ❌ |
| Conditionally disabling submit | ✅ | ❌ |
| Enforcing input format (e.g., phone number) | ✅ | ❌ |
| Simple form, just need value on submit | Overkill | ✅ |
| File input (`<input type="file">`) | ❌ Can't set | ✅ Always uncontrolled |
| Integration with non-React code | ❌ | ✅ |

---

## 3.6 Forms — Complete Patterns

### Single Form with Multiple Fields

```jsx
function RegistrationForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    password: '',
    role: 'user'
  });

  // ONE handler for ALL inputs using computed property names
  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: type === 'checkbox' ? checked : value
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log(formData);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" value={formData.name} onChange={handleChange} />
      <input name="email" value={formData.email} onChange={handleChange} />
      <input name="password" type="password" value={formData.password} onChange={handleChange} />
      <select name="role" value={formData.role} onChange={handleChange}>
        <option value="user">User</option>
        <option value="admin">Admin</option>
      </select>
      <button type="submit">Register</button>
    </form>
  );
}
```

**The `[name]` trick:** `[e.target.name]` is a **computed property name** in JavaScript. If `name="email"`, then `[name]: value` becomes `email: value`. This lets one handler work for all inputs.

---

## 3.7 useState vs useReducer — When to Choose

```
useState → Simple, independent state values
useReducer → Complex state with multiple sub-values or related transitions
```

Quick comparison (useReducer details in Chapter 04):

```jsx
// useState — good for simple state
const [count, setCount] = useState(0);
const [name, setName] = useState('');

// useReducer — good when state transitions are complex
const [state, dispatch] = useReducer(reducer, {
  items: [],
  loading: false,
  error: null
});
// dispatch({ type: 'FETCH_START' })
// dispatch({ type: 'FETCH_SUCCESS', payload: data })
// dispatch({ type: 'FETCH_ERROR', payload: error })
```

---

> **Next:** [04 — Hooks Deep Dive](./04_HOOKS_DEEP_DIVE.md) — Every hook explained with WHY it exists.
