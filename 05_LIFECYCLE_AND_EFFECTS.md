# 05 — Lifecycle & Effects (Side Effects in React)

---

## 5.1 What is a Side Effect?

A **pure** component function does ONE thing: takes props/state → returns JSX. Anything else is a **side effect**.

**Common side effects:**
- Fetching data from an API
- Setting up a subscription (WebSocket, event listener)
- Manually changing the DOM (`document.title`)
- Setting timers (`setTimeout`, `setInterval`)
- Reading from localStorage
- Logging

**Why can't we do side effects directly in the component body?**

```jsx
// ❌ WRONG — side effect during render
function UserProfile({ userId }) {
  // This runs on EVERY render, including re-renders from unrelated state changes
  // It also runs DURING rendering, before React has finished updating the DOM
  fetch(`/api/users/${userId}`)
    .then(res => res.json())
    .then(data => setUser(data));  // This causes ANOTHER render → infinite loop!

  return <div>...</div>;
}
```

---

## 5.2 useEffect — The Complete Mental Model

### Syntax

```jsx
useEffect(() => {
  // EFFECT: runs after render
  
  return () => {
    // CLEANUP: runs before next effect or unmount
  };
}, [dependencies]);
```

### When Does useEffect Run?

```jsx
// 1. Every render (no dependency array)
useEffect(() => {
  console.log('Runs after EVERY render');
});

// 2. Only on mount (empty dependency array)
useEffect(() => {
  console.log('Runs ONCE after first render');
  return () => console.log('Runs on unmount');
}, []);

// 3. When specific values change
useEffect(() => {
  console.log(`roomId changed to ${roomId}`);
  return () => console.log(`Cleanup for roomId: ${roomId}`);
}, [roomId]);
```

### The Execution Timeline

```
Component mounts:
1. React calls component function
2. React updates the DOM
3. Browser paints the screen ← User sees the update
4. React runs useEffect ← Effect runs AFTER paint

State changes (re-render):
1. React calls component function again
2. React updates the DOM (diffing)
3. Browser paints the screen
4. React runs CLEANUP from the PREVIOUS effect
5. React runs the NEW effect

Component unmounts:
1. React runs CLEANUP from the last effect
2. React removes component from DOM
```

**Key insight:** Effects run AFTER the browser has painted. This means the user sees the initial render before the effect runs. This is why you might see a flash of "loading" state.

---

## 5.3 The Dependency Array — Most Misunderstood Feature

### What Goes in Dependencies?

**Every reactive value used inside the effect MUST be in the dependency array.**

Reactive values are: **props, state, and any variables/functions defined inside the component.**

```jsx
function ChatRoom({ roomId }) {            // roomId is a prop (reactive)
  const [message, setMessage] = useState(''); // message is state (reactive)
  const serverUrl = 'https://chat.example.com'; // constant (NOT reactive)

  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]);  // serverUrl is constant, doesn't need to be a dep
                 // roomId is reactive, MUST be a dep
}
```

### What Happens When Dependencies Change

```jsx
useEffect(() => {
  const id = subscribe(roomId);
  return () => unsubscribe(id);
}, [roomId]);
```

```
Render 1 (roomId = "general"):
  → Effect runs: subscribe("general")

Render 2 (roomId = "random"):
  → Cleanup runs: unsubscribe("general")   ← Cleans up previous
  → Effect runs: subscribe("random")       ← Sets up new

Render 3 (roomId = "random"):  ← Same roomId, no change
  → Nothing happens! Effect doesn't re-run.
```

### Common Dependency Array Mistakes

#### Mistake 1: Missing Dependencies

```jsx
// ❌ Bug: effect uses count but doesn't list it as dependency
useEffect(() => {
  const id = setInterval(() => {
    setCount(count + 1);  // Uses stale count! Always adds 1 to the initial value
  }, 1000);
  return () => clearInterval(id);
}, []);  // Empty deps = effect never re-runs

// ✅ Fix 1: add count to deps (but effect re-runs every second)
useEffect(() => {
  const id = setInterval(() => {
    setCount(count + 1);
  }, 1000);
  return () => clearInterval(id);
}, [count]);

// ✅ Fix 2: use functional update (no dependency needed)
useEffect(() => {
  const id = setInterval(() => {
    setCount(prev => prev + 1);  // Doesn't read count, so no dependency needed
  }, 1000);
  return () => clearInterval(id);
}, []);
```

#### Mistake 2: Object/Array Dependencies

```jsx
// ❌ Infinite loop! options is a new object every render
function Chat({ roomId }) {
  const options = { roomId, serverUrl: 'https://...' };  // New object every render!

  useEffect(() => {
    connect(options);
  }, [options]);  // options is always "different" (new reference) → infinite loop
}

// ✅ Fix 1: move object creation inside the effect
useEffect(() => {
  const options = { roomId, serverUrl: 'https://...' };
  connect(options);
}, [roomId]);  // Depend on primitive values

// ✅ Fix 2: useMemo the object
const options = useMemo(() => ({ roomId, serverUrl: 'https://...' }), [roomId]);
useEffect(() => {
  connect(options);
}, [options]);
```

#### Mistake 3: Function Dependencies

```jsx
// ❌ Infinite loop! fetchData is recreated every render
function UserList() {
  const fetchData = () => fetch('/api/users');  // New function every render!

  useEffect(() => {
    fetchData();
  }, [fetchData]);  // Always "different" → infinite loop
}

// ✅ Fix 1: move function inside the effect
useEffect(() => {
  const fetchData = () => fetch('/api/users');
  fetchData();
}, []);

// ✅ Fix 2: useCallback
const fetchData = useCallback(() => fetch('/api/users'), []);
useEffect(() => {
  fetchData();
}, [fetchData]);
```

---

## 5.4 useEffect Patterns

### Pattern 1: Data Fetching

```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    let cancelled = false;  // Flag to prevent setting state on unmounted component

    async function fetchUser() {
      setLoading(true);
      try {
        const res = await fetch(`/api/users/${userId}`);
        const data = await res.json();
        if (!cancelled) {    // Only set state if component is still mounted
          setUser(data);
          setLoading(false);
        }
      } catch (err) {
        if (!cancelled) {
          setLoading(false);
        }
      }
    }

    fetchUser();

    return () => { cancelled = true; };  // Cleanup: mark as cancelled
  }, [userId]);
}
```

**Why the `cancelled` flag?** If the user navigates away before the fetch completes, the component unmounts. Without the flag, `setUser(data)` would try to update state on an unmounted component.

### Pattern 2: AbortController (Better for Fetch)

```jsx
useEffect(() => {
  const controller = new AbortController();

  fetch(`/api/users/${userId}`, { signal: controller.signal })
    .then(res => res.json())
    .then(data => setUser(data))
    .catch(err => {
      if (err.name !== 'AbortError') {
        setError(err.message);
      }
    });

  return () => controller.abort();  // Actually cancels the HTTP request!
}, [userId]);
```

### Pattern 3: Event Listeners

```jsx
useEffect(() => {
  const handleResize = () => {
    setWindowWidth(window.innerWidth);
  };

  window.addEventListener('resize', handleResize);

  return () => window.removeEventListener('resize', handleResize);
  // MUST remove the listener or it leaks memory!
}, []);
```

### Pattern 4: Document Title

```jsx
useEffect(() => {
  document.title = `${unreadCount} new messages`;
}, [unreadCount]);
```

### Pattern 5: Debounced Search

```jsx
useEffect(() => {
  if (!searchTerm) return;

  const timer = setTimeout(() => {
    fetchResults(searchTerm);
  }, 300);

  return () => clearTimeout(timer);
  // Every keystroke clears the previous timer and starts a new one
  // Only the LAST keystroke's timer actually fires
}, [searchTerm]);
```

---

## 5.5 useLayoutEffect — Before the Paint

### useEffect vs useLayoutEffect

```
useEffect:
  Render → DOM update → Browser PAINTS → useEffect runs
  (User sees the intermediate state)

useLayoutEffect:
  Render → DOM update → useLayoutEffect runs → Browser PAINTS
  (User does NOT see the intermediate state)
```

### When to Use useLayoutEffect

```jsx
// Measuring DOM elements (need measurement before paint to prevent flicker)
function Tooltip({ targetRef, children }) {
  const tooltipRef = useRef(null);
  const [position, setPosition] = useState({ top: 0, left: 0 });

  useLayoutEffect(() => {
    const targetRect = targetRef.current.getBoundingClientRect();
    const tooltipRect = tooltipRef.current.getBoundingClientRect();
    
    setPosition({
      top: targetRect.top - tooltipRect.height,
      left: targetRect.left
    });
  }, []);

  return (
    <div ref={tooltipRef} style={{ position: 'absolute', ...position }}>
      {children}
    </div>
  );
}
```

**If you used useEffect here,** the tooltip would first appear at (0,0), then jump to the correct position — a visible flicker. useLayoutEffect prevents this by running before the browser paints.

**Rule:** Use `useLayoutEffect` only when you need to **read layout from the DOM and synchronously re-render before the user sees the change.** In all other cases, use `useEffect`.

---

## 5.6 Class Component Lifecycles (Legacy Reference)

If you encounter class components, here's the mapping:

```
CLASS LIFECYCLE              →    HOOKS EQUIVALENT
──────────────────────────────────────────────────
constructor()                →    useState(initialValue)
                                  or useState(() => computeInitial())

componentDidMount()          →    useEffect(() => { ... }, [])

componentDidUpdate()         →    useEffect(() => { ... })
                                  or useEffect(() => { ... }, [deps])

componentWillUnmount()       →    useEffect(() => { return () => cleanup }, [])

shouldComponentUpdate()      →    React.memo()

getDerivedStateFromProps()   →    Update state during render (rare)

componentDidCatch()          →    No hook equivalent
getSnapshotBeforeUpdate()   →    No hook equivalent (use useLayoutEffect)
```

### Full Class Lifecycle Order

```
MOUNTING:
  constructor() → getDerivedStateFromProps() → render() → componentDidMount()

UPDATING:
  getDerivedStateFromProps() → shouldComponentUpdate() → render() 
  → getSnapshotBeforeUpdate() → componentDidUpdate()

UNMOUNTING:
  componentWillUnmount()

ERROR HANDLING:
  getDerivedStateFromProps() → componentDidCatch()
```

---

## 5.7 Common useEffect Mistakes

### Mistake: Infinite Loop

```jsx
// ❌ Infinite loop — setData triggers re-render, which runs effect, which calls setData...
useEffect(() => {
  setData(transformData(rawData));  // Triggers re-render
});  // No deps = runs every render = INFINITE LOOP!

// ✅ Fix: add dependency array
useEffect(() => {
  setData(transformData(rawData));
}, [rawData]);  // Only runs when rawData changes
```

### Mistake: Forgetting Cleanup

```jsx
// ❌ Memory leak — listener accumulates on each re-render
useEffect(() => {
  window.addEventListener('scroll', handleScroll);
  // No cleanup! Each render adds ANOTHER listener!
}, []);

// ✅ Always clean up
useEffect(() => {
  window.addEventListener('scroll', handleScroll);
  return () => window.removeEventListener('scroll', handleScroll);
}, []);
```

### Mistake: Using async directly in useEffect

```jsx
// ❌ useEffect callback can't be async
useEffect(async () => {           // Returns a Promise, not a cleanup function!
  const data = await fetchData();
  setData(data);
}, []);

// ✅ Define async function inside and call it
useEffect(() => {
  async function loadData() {
    const data = await fetchData();
    setData(data);
  }
  loadData();
}, []);
```

**Why?** useEffect expects the return value to be either `undefined` or a cleanup function. An async function returns a `Promise`, which React can't use for cleanup.

---

> **Next:** [06 — Advanced Patterns](./06_ADVANCED_PATTERNS.md) — HOCs, Render Props, Portals, Error Boundaries.
