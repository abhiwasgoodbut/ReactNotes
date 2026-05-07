# 04 — Hooks Deep Dive (The Heart of Modern React)

---

## 4.1 What Are Hooks and WHY Do They Exist?

Hooks are **functions that let functional components use React features** (state, lifecycle, context, etc.) that were previously only available in class components.

### The Problems Hooks Solved

**Problem 1: Sharing stateful logic was painful**
```jsx
// Before hooks: needed Higher-Order Components or Render Props
// Wrapper hell:
export default withAuth(withTheme(withRouter(withLocale(MyComponent))));
```

```jsx
// After hooks: just call a function
function MyComponent() {
  const user = useAuth();
  const theme = useTheme();
  const navigate = useNavigate();
  const locale = useLocale();
}
```

**Problem 2: Related logic was split across lifecycle methods**
```jsx
// Class component: subscription setup is in componentDidMount,
// cleanup is in componentWillUnmount — logic is scattered
class ChatRoom extends React.Component {
  componentDidMount() {
    this.subscribe(this.props.roomId);      // Setup
    document.title = this.props.roomId;     // Unrelated logic mixed in
  }
  componentWillUnmount() {
    this.unsubscribe(this.props.roomId);    // Cleanup
  }
}
```

```jsx
// Hooks: related logic stays together
function ChatRoom({ roomId }) {
  useEffect(() => {
    subscribe(roomId);
    return () => unsubscribe(roomId);  // Setup + cleanup together!
  }, [roomId]);

  useEffect(() => {
    document.title = roomId;           // Separate concern = separate effect
  }, [roomId]);
}
```

---

## 4.2 Rules of Hooks — And WHY These Rules Exist

### Rule 1: Only Call Hooks at the Top Level

```jsx
// ❌ NEVER inside conditions
if (isLoggedIn) {
  const [name, setName] = useState(''); // BREAKS!
}

// ❌ NEVER inside loops
for (let i = 0; i < 5; i++) {
  useEffect(() => {}); // BREAKS!
}

// ❌ NEVER inside nested functions
function handleClick() {
  const [x, setX] = useState(0); // BREAKS!
}

// ✅ ALWAYS at the top level of the component
function MyComponent() {
  const [name, setName] = useState('');
  const [age, setAge] = useState(0);
  useEffect(() => {}, []);
  // ... rest of component
}
```

**WHY?** React identifies hooks by their **call order**, not by name. On every render, React expects the same hooks to be called in the same order.

```
Render 1:           Render 2 (if condition was true, now false):
Hook 0 → useState   Hook 0 → useState   ✅ Match
Hook 1 → useState   Hook 1 → useEffect  ❌ MISMATCH! Everything shifts!
Hook 2 → useEffect  Hook 2 → ???
```

### Rule 2: Only Call Hooks from React Functions

```jsx
// ✅ In a React component
function MyComponent() {
  const [x, setX] = useState(0);
}

// ✅ In a custom hook
function useCounter() {
  const [count, setCount] = useState(0);
  return { count, increment: () => setCount(c => c + 1) };
}

// ❌ In a regular function
function calculateTotal() {
  const [x, setX] = useState(0);  // Not a component or hook!
}
```

---

## 4.3 useReducer — Complex State Logic

### When useState Isn't Enough

```jsx
// Multiple related state values that change together
const [items, setItems] = useState([]);
const [loading, setLoading] = useState(false);
const [error, setError] = useState(null);

// In your fetch function, you update all three:
const fetchData = async () => {
  setLoading(true);
  setError(null);
  try {
    const data = await fetch('/api/items');
    setItems(data);
    setLoading(false);
  } catch (err) {
    setError(err.message);
    setLoading(false);
  }
};
```

This works, but state transitions are scattered. What if you miss one? What if loading should always be false when there's an error?

### useReducer Centralizes State Logic

```jsx
// 1. Define your state shape
const initialState = {
  items: [],
  loading: false,
  error: null
};

// 2. Define a reducer — a PURE function that takes state + action → new state
function reducer(state, action) {
  switch (action.type) {
    case 'FETCH_START':
      return { ...state, loading: true, error: null };
    
    case 'FETCH_SUCCESS':
      return { ...state, loading: false, items: action.payload };
    
    case 'FETCH_ERROR':
      return { ...state, loading: false, error: action.payload };
    
    case 'ADD_ITEM':
      return { ...state, items: [...state.items, action.payload] };
    
    case 'REMOVE_ITEM':
      return { 
        ...state, 
        items: state.items.filter(item => item.id !== action.payload) 
      };
    
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

// 3. Use in component
function ItemList() {
  const [state, dispatch] = useReducer(reducer, initialState);

  const fetchItems = async () => {
    dispatch({ type: 'FETCH_START' });
    try {
      const data = await api.getItems();
      dispatch({ type: 'FETCH_SUCCESS', payload: data });
    } catch (err) {
      dispatch({ type: 'FETCH_ERROR', payload: err.message });
    }
  };

  return (
    <div>
      {state.loading && <Spinner />}
      {state.error && <Error message={state.error} />}
      {state.items.map(item => (
        <Item 
          key={item.id} 
          {...item} 
          onDelete={() => dispatch({ type: 'REMOVE_ITEM', payload: item.id })}
        />
      ))}
    </div>
  );
}
```

### useState vs useReducer Decision

| Use useState when... | Use useReducer when... |
|---|---|
| State is a single value | State has multiple sub-values |
| Updates are simple (set to new value) | Updates have complex logic |
| Few state transitions | Many state transitions |
| State changes are independent | State changes are related |

---

## 4.4 useContext — Avoiding Prop Drilling

### The Problem (Recap)

```
App → Layout → Sidebar → UserMenu → Avatar
  ↓       ↓         ↓          ↓         ↓
 user    user      user       user      user   ← Passed through 4 levels!
```

### The Context Solution

```jsx
// 1. CREATE the context
import { createContext, useContext, useState } from 'react';

const AuthContext = createContext(null);
// null is the default value (used when no Provider exists above)

// 2. CREATE a Provider component
function AuthProvider({ children }) {
  const [user, setUser] = useState(null);

  const login = async (credentials) => {
    const userData = await api.login(credentials);
    setUser(userData);
  };

  const logout = () => {
    setUser(null);
  };

  // The value prop is what consumers will receive
  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

// 3. CREATE a custom hook for consuming (best practice)
function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
}

// 4. WRAP your app with the Provider
function App() {
  return (
    <AuthProvider>
      <Layout />
    </AuthProvider>
  );
}

// 5. CONSUME anywhere — no prop drilling!
function Avatar() {
  const { user } = useAuth();  // Directly access user, skipping all intermediate components
  return <img src={user?.avatar} alt={user?.name} />;
}
```

### Context Gotcha — Re-renders

**Every component that consumes a context re-renders when the context value changes.** Even if it only uses part of the value.

```jsx
// ❌ Problem: changing theme re-renders components that only use user
<AppContext.Provider value={{ user, theme, settings }}>

// ✅ Solution: split into separate contexts
<UserContext.Provider value={user}>
  <ThemeContext.Provider value={theme}>
    <SettingsContext.Provider value={settings}>
```

---

## 4.5 useRef — The Escape Hatch

### What is a Ref?

A ref is a **mutable container** whose `.current` property can hold any value. Crucially, **changing a ref does NOT trigger a re-render**.

```jsx
const myRef = useRef(initialValue);
// Returns: { current: initialValue }
```

### Use Case 1: Accessing DOM Elements

```jsx
function TextInput() {
  const inputRef = useRef(null);

  const focusInput = () => {
    inputRef.current.focus();  // Direct DOM manipulation
  };

  return (
    <>
      <input ref={inputRef} />
      <button onClick={focusInput}>Focus the input</button>
    </>
  );
}
```

**How it works:** When you put `ref={inputRef}` on a JSX element, React sets `inputRef.current` to the actual DOM node after the component mounts.

### Use Case 2: Storing Values That Persist Across Renders (Without Triggering Re-render)

```jsx
function StopWatch() {
  const [time, setTime] = useState(0);
  const intervalRef = useRef(null);  // Stores the interval ID

  const start = () => {
    intervalRef.current = setInterval(() => {
      setTime(t => t + 1);
    }, 1000);
  };

  const stop = () => {
    clearInterval(intervalRef.current);  // Access the stored interval ID
  };

  return (
    <div>
      <p>{time} seconds</p>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </div>
  );
}
```

### Use Case 3: Storing Previous Value

```jsx
function usePrevious(value) {
  const ref = useRef();

  useEffect(() => {
    ref.current = value;  // After render, store the current value
  }, [value]);

  return ref.current;  // During render, return the PREVIOUS value
}

// Usage
function Counter() {
  const [count, setCount] = useState(0);
  const prevCount = usePrevious(count);

  return <p>Now: {count}, Before: {prevCount}</p>;
}
```

### Ref vs State — When to Use Which

| | useRef | useState |
|---|---|---|
| Triggers re-render on change? | ❌ No | ✅ Yes |
| Value persists across renders? | ✅ Yes | ✅ Yes |
| Can hold any value? | ✅ Yes | ✅ Yes |
| When to use | DOM access, timers, previous values | Data that affects the UI |

---

## 4.6 useMemo — Memoizing Expensive Computations

### The Problem

```jsx
function ProductList({ products, searchTerm }) {
  // This runs on EVERY render, even if products/searchTerm haven't changed
  const filteredProducts = products
    .filter(p => p.name.includes(searchTerm))
    .sort((a, b) => a.price - b.price);

  return <ul>{filteredProducts.map(p => <li key={p.id}>{p.name}</li>)}</ul>;
}
```

If `products` has 10,000 items, filtering + sorting on every render is wasteful.

### The Solution

```jsx
function ProductList({ products, searchTerm }) {
  const filteredProducts = useMemo(() => {
    return products
      .filter(p => p.name.includes(searchTerm))
      .sort((a, b) => a.price - b.price);
  }, [products, searchTerm]);  // Only recompute when these change

  return <ul>{filteredProducts.map(p => <li key={p.id}>{p.name}</li>)}</ul>;
}
```

**How it works:**
1. First render: runs the function, caches the result
2. Next render: checks if `products` or `searchTerm` changed (via `Object.is`)
3. If changed: reruns the function, caches new result
4. If unchanged: returns cached result (skips computation)

### When NOT to Use useMemo

```jsx
// ❌ Don't memoize cheap operations — the overhead of useMemo isn't worth it
const fullName = useMemo(() => `${first} ${last}`, [first, last]);

// ✅ Just compute it directly
const fullName = `${first} ${last}`;
```

**Rule:** Only use `useMemo` when you can **measure** a performance problem. Premature optimization makes code harder to read.

---

## 4.7 useCallback — Memoizing Functions

### The Problem

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  // This function is RE-CREATED on every render
  const handleClick = () => {
    console.log('clicked');
  };

  // ExpensiveChild receives a NEW function reference every render
  // Even though the function body is identical
  return <ExpensiveChild onClick={handleClick} />;
}
```

### The Solution

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  // Same function reference across re-renders (unless dependencies change)
  const handleClick = useCallback(() => {
    console.log('clicked');
  }, []);  // No dependencies → function never changes

  return <ExpensiveChild onClick={handleClick} />;
}

// This only helps if ExpensiveChild is wrapped in React.memo
const ExpensiveChild = React.memo(function ExpensiveChild({ onClick }) {
  console.log('ExpensiveChild rendered');
  // ... expensive rendering
  return <button onClick={onClick}>Click</button>;
});
```

### useCallback is useMemo for Functions

```jsx
// These are equivalent:
const memoizedFn = useCallback(() => doSomething(a, b), [a, b]);
const memoizedFn = useMemo(() => () => doSomething(a, b), [a, b]);
```

### When to Use useCallback

1. **Passing callbacks to memoized children** (`React.memo`)
2. **As a dependency of useEffect** (to prevent infinite loops)
3. **In context values** (to prevent unnecessary re-renders of consumers)

---

## 4.8 Custom Hooks — Reusing Logic

### What is a Custom Hook?

A custom hook is a regular function that:
1. Starts with `use` (naming convention that enables linting)
2. Can call other hooks inside it
3. Extracts reusable stateful logic

```jsx
// Custom hook: useLocalStorage
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

// Usage — drop-in replacement for useState that persists!
function Settings() {
  const [theme, setTheme] = useLocalStorage('theme', 'dark');
  const [fontSize, setFontSize] = useLocalStorage('fontSize', 16);
  // ...
}
```

### Common Custom Hooks You Should Know

```jsx
// useDebounce — delay updates until user stops typing
function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

// Usage
function Search() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);

  useEffect(() => {
    if (debouncedQuery) {
      searchApi(debouncedQuery);
    }
  }, [debouncedQuery]);
}
```

```jsx
// useToggle — boolean state with toggle function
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
  // ...
}
```

```jsx
// useFetch — data fetching with loading/error states
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchData() {
      try {
        setLoading(true);
        setError(null);
        const response = await fetch(url, { signal: controller.signal });
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const json = await response.json();
        setData(json);
      } catch (err) {
        if (err.name !== 'AbortError') {
          setError(err.message);
        }
      } finally {
        setLoading(false);
      }
    }

    fetchData();

    return () => controller.abort();  // Cleanup: cancel fetch on unmount
  }, [url]);

  return { data, loading, error };
}

// Usage
function UserProfile({ userId }) {
  const { data: user, loading, error } = useFetch(`/api/users/${userId}`);

  if (loading) return <Spinner />;
  if (error) return <Error message={error} />;
  return <div>{user.name}</div>;
}
```

### Why Custom Hooks are Powerful

1. **No wrapper hell** — unlike HOCs, no extra components in the tree
2. **Full access to hooks** — can use state, effects, context, refs
3. **Composable** — custom hooks can call other custom hooks
4. **Testable** — they're just functions, easy to unit test

---

> **Next:** [05 — Lifecycle & Effects](./05_LIFECYCLE_AND_EFFECTS.md) — The complete guide to useEffect.
