# 06 — Advanced Patterns (Design Patterns in React)

---

## 6.1 Higher-Order Components (HOC)

### What is an HOC?

An HOC is a **function that takes a component and returns a new enhanced component**. It's a pattern, not a React API.

```jsx
// HOC: adds authentication check to any component
function withAuth(WrappedComponent) {
  return function AuthenticatedComponent(props) {
    const { user } = useAuth();
    
    if (!user) {
      return <Navigate to="/login" />;
    }
    
    return <WrappedComponent {...props} user={user} />;
  };
}

// Usage
function Dashboard({ user }) {
  return <h1>Welcome, {user.name}</h1>;
}

const ProtectedDashboard = withAuth(Dashboard);
// Now <ProtectedDashboard /> automatically redirects if not logged in
```

### HOC Conventions

```jsx
// 1. Don't mutate the original component
// ❌ Bad
function withLog(Component) {
  Component.prototype.render = /* ... */; // Mutating!
}

// ✅ Good — create a new component
function withLog(Component) {
  return function WithLog(props) {
    useEffect(() => console.log('Rendered:', Component.name), []);
    return <Component {...props} />;
  };
}

// 2. Pass through unrelated props
function withTheme(Component) {
  return function ThemedComponent(props) {
    const theme = useTheme();
    return <Component {...props} theme={theme} />;
    //                ↑ pass ALL original props through
  };
}

// 3. Display name for debugging
function withAuth(Component) {
  function WithAuth(props) { /* ... */ }
  WithAuth.displayName = `WithAuth(${Component.displayName || Component.name})`;
  return WithAuth;
}
```

### Why HOCs Are Less Common Now

Custom hooks solve the same problem more cleanly:

```jsx
// HOC approach (wrapper component in the tree)
const EnhancedComponent = withAuth(withTheme(withLogger(MyComponent)));

// Hook approach (no wrappers)
function MyComponent() {
  const auth = useAuth();
  const theme = useTheme();
  useLogger();
  // ... use them directly
}
```

---

## 6.2 Render Props Pattern

### What is a Render Prop?

A component that takes a **function as a prop** (or as children) and calls that function to determine what to render.

```jsx
// Mouse position tracker using render prop
function MouseTracker({ render }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  useEffect(() => {
    const handleMove = (e) => setPosition({ x: e.clientX, y: e.clientY });
    window.addEventListener('mousemove', handleMove);
    return () => window.removeEventListener('mousemove', handleMove);
  }, []);

  return render(position);  // Caller decides what to render with the data
}

// Usage
<MouseTracker render={({ x, y }) => (
  <div>Mouse is at ({x}, {y})</div>
)} />

// Children as render prop (more common)
function MouseTracker({ children }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  // ... same logic
  return children(position);
}

<MouseTracker>
  {({ x, y }) => <div>Mouse at ({x}, {y})</div>}
</MouseTracker>
```

### Why Render Props Are Less Common Now

Again, custom hooks are cleaner:

```jsx
function useMousePosition() {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  useEffect(() => {
    const handler = (e) => setPosition({ x: e.clientX, y: e.clientY });
    window.addEventListener('mousemove', handler);
    return () => window.removeEventListener('mousemove', handler);
  }, []);
  return position;
}

// Usage — no wrapper component needed
function MyComponent() {
  const { x, y } = useMousePosition();
  return <div>Mouse at ({x}, {y})</div>;
}
```

---

## 6.3 Compound Components Pattern

Components that work together to form a complete UI, sharing implicit state.

```jsx
// The Compound Component
function Tabs({ children, defaultTab }) {
  const [activeTab, setActiveTab] = useState(defaultTab);

  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      <div className="tabs">{children}</div>
    </TabsContext.Provider>
  );
}

function TabList({ children }) {
  return <div className="tab-list" role="tablist">{children}</div>;
}

function Tab({ value, children }) {
  const { activeTab, setActiveTab } = useContext(TabsContext);
  return (
    <button
      className={`tab ${activeTab === value ? 'active' : ''}`}
      onClick={() => setActiveTab(value)}
    >
      {children}
    </button>
  );
}

function TabPanel({ value, children }) {
  const { activeTab } = useContext(TabsContext);
  if (activeTab !== value) return null;
  return <div className="tab-panel">{children}</div>;
}

// Attach sub-components to parent
Tabs.List = TabList;
Tabs.Tab = Tab;
Tabs.Panel = TabPanel;

// Usage — clean, readable API
<Tabs defaultTab="profile">
  <Tabs.List>
    <Tabs.Tab value="profile">Profile</Tabs.Tab>
    <Tabs.Tab value="settings">Settings</Tabs.Tab>
    <Tabs.Tab value="billing">Billing</Tabs.Tab>
  </Tabs.List>
  
  <Tabs.Panel value="profile"><ProfileForm /></Tabs.Panel>
  <Tabs.Panel value="settings"><SettingsForm /></Tabs.Panel>
  <Tabs.Panel value="billing"><BillingInfo /></Tabs.Panel>
</Tabs>
```

**Why this pattern?** The consumer doesn't need to manage state. They just compose the pieces. The `Tabs` component internally manages which tab is active.

---

## 6.4 Error Boundaries

### The Problem

If a component throws an error during rendering, the **entire React app crashes** and shows a white screen.

### The Solution — Error Boundaries

Error boundaries are components that **catch JavaScript errors in their child component tree** and display a fallback UI.

```jsx
// Error Boundaries MUST be class components (no hook equivalent yet)
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  // Called when a child throws during rendering
  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  // Called after an error — good for logging
  componentDidCatch(error, errorInfo) {
    console.error('Error caught by boundary:', error);
    console.error('Component stack:', errorInfo.componentStack);
    // Send to error tracking service (Sentry, etc.)
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div>
          <h2>Something went wrong.</h2>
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
<ErrorBoundary fallback={<p>Something went wrong</p>}>
  <UserProfile />  {/* If this crashes, fallback is shown */}
</ErrorBoundary>
```

### What Error Boundaries DON'T Catch

- Event handlers (use try/catch inside them)
- Async code (setTimeout, fetch, etc.)
- Server-side rendering
- Errors in the boundary itself

```jsx
// For event handler errors, use try/catch:
function Button() {
  const handleClick = () => {
    try {
      riskyOperation();
    } catch (error) {
      setError(error.message);  // Handle locally
    }
  };
  return <button onClick={handleClick}>Click</button>;
}
```

---

## 6.5 Portals — Rendering Outside the DOM Hierarchy

### What is a Portal?

A portal lets you render a component's children into a **different DOM node** outside the parent component's DOM hierarchy.

```jsx
import { createPortal } from 'react-dom';

function Modal({ isOpen, children, onClose }) {
  if (!isOpen) return null;

  return createPortal(
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal-content" onClick={e => e.stopPropagation()}>
        {children}
      </div>
    </div>,
    document.getElementById('modal-root')  // Render here, not in parent's DOM
  );
}
```

```html
<!-- In index.html -->
<body>
  <div id="root"></div>        <!-- Normal React app renders here -->
  <div id="modal-root"></div>  <!-- Portals render here -->
</body>
```

### Why Portals?

**CSS problem:** If a parent has `overflow: hidden`, `z-index` constraints, or `position: relative`, a modal/tooltip rendered as a child would be clipped or hidden.

**Portal solution:** Render the modal at the top level of the DOM where no parent CSS can affect it, but it still behaves like a React child (events bubble up through the React tree, not the DOM tree).

### Key Insight: Event Bubbling Through Portals

Even though the modal is in a different DOM tree, events still bubble through the **React component tree**:

```jsx
function Parent() {
  return (
    <div onClick={() => console.log('Parent clicked!')}>
      <Modal>
        <button>Click me</button>  {/* Click bubbles to Parent in React */}
      </Modal>
    </div>
  );
}
```

---

## 6.6 Forwarding Refs

### The Problem

```jsx
// Custom input component
function CustomInput({ label, ...props }) {
  return (
    <div>
      <label>{label}</label>
      <input {...props} />
    </div>
  );
}

// Parent wants to focus the input
function Parent() {
  const inputRef = useRef(null);
  
  // ❌ This doesn't work! ref goes to CustomInput, not the inner <input>
  return <CustomInput ref={inputRef} label="Name" />;
}
```

### The Solution — forwardRef

```jsx
import { forwardRef } from 'react';

const CustomInput = forwardRef(function CustomInput({ label, ...props }, ref) {
  return (
    <div>
      <label>{label}</label>
      <input ref={ref} {...props} />  {/* Forward ref to the actual input */}
    </div>
  );
});

// Now it works!
function Parent() {
  const inputRef = useRef(null);

  const handleClick = () => {
    inputRef.current.focus();  // Works! Directly accesses the DOM input
  };

  return (
    <>
      <CustomInput ref={inputRef} label="Name" />
      <button onClick={handleClick}>Focus Input</button>
    </>
  );
}
```

### useImperativeHandle — Controlling What Ref Exposes

```jsx
const CustomInput = forwardRef(function CustomInput({ label }, ref) {
  const inputRef = useRef(null);

  // Only expose specific methods, not the entire DOM node
  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current.focus(),
    clear: () => { inputRef.current.value = ''; },
    getValue: () => inputRef.current.value,
    // The parent CANNOT access any other DOM properties
  }));

  return (
    <div>
      <label>{label}</label>
      <input ref={inputRef} />
    </div>
  );
});
```

---

## 6.7 Context Best Practices

### Pattern: Separate State and Dispatch

```jsx
const StateContext = createContext(null);
const DispatchContext = createContext(null);

function AppProvider({ children }) {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <StateContext.Provider value={state}>
      <DispatchContext.Provider value={dispatch}>
        {children}
      </DispatchContext.Provider>
    </StateContext.Provider>
  );
}

// Components that only dispatch don't re-render when state changes
function AddButton() {
  const dispatch = useContext(DispatchContext);  // Stable reference
  return <button onClick={() => dispatch({ type: 'ADD' })}>Add</button>;
}

// Components that read state re-render when it changes
function ItemCount() {
  const state = useContext(StateContext);
  return <span>{state.items.length} items</span>;
}
```

---

> **Next:** [07 — Performance](./07_PERFORMANCE.md) — Making React apps fast.
