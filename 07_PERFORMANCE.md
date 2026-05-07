# 07 — Performance (Making React Apps Fast)

---

## 7.1 Understanding Re-renders

### When Does a Component Re-render?

1. **Its state changes** (useState setter or useReducer dispatch)
2. **Its parent re-renders** (ALL children re-render by default)
3. **A consumed context value changes**

### The Cascade Problem

```
App (state changes here)
  └── Header         ← re-renders (child of App)
  └── Sidebar        ← re-renders (child of App)
       └── NavItem   ← re-renders (child of Sidebar)
       └── NavItem   ← re-renders (child of Sidebar)
  └── MainContent    ← re-renders (child of App)
       └── ArticleList ← re-renders (child of MainContent)
            └── Article × 100  ← ALL 100 re-render!
```

Even if only the Header needed to update, everything re-renders. Most of the time this is fine (React is fast), but for large lists or complex components, it matters.

---

## 7.2 React.memo — Preventing Unnecessary Re-renders

### What It Does

`React.memo` wraps a component and **skips re-rendering if its props haven't changed**.

```jsx
// Without memo: re-renders every time parent re-renders
function ExpensiveChart({ data, title }) {
  console.log('Chart rendering...');  // Logs on every parent re-render
  // ... expensive rendering logic
  return <canvas>{/* chart */}</canvas>;
}

// With memo: only re-renders when data or title actually change
const ExpensiveChart = React.memo(function ExpensiveChart({ data, title }) {
  console.log('Chart rendering...');  // Only logs when props change
  return <canvas>{/* chart */}</canvas>;
});
```

### How It Works

React.memo does a **shallow comparison** of old props vs new props:

```javascript
// Shallow comparison:
oldProps.data === newProps.data     // Reference check for objects/arrays
oldProps.title === newProps.title   // Value check for primitives

// If ALL props are the same → skip re-render
// If ANY prop changed → re-render
```

### The Gotcha — Object and Function Props

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  // ❌ New object every render → memo is useless!
  const style = { color: 'red', fontSize: 16 };

  // ❌ New function every render → memo is useless!
  const handleClick = () => console.log('clicked');

  return (
    <MemoizedChild style={style} onClick={handleClick} />
    // Props are "different" every render because of new references
  );
}

// Fix: useMemo for objects, useCallback for functions
function Parent() {
  const [count, setCount] = useState(0);

  const style = useMemo(() => ({ color: 'red', fontSize: 16 }), []);
  const handleClick = useCallback(() => console.log('clicked'), []);

  return (
    <MemoizedChild style={style} onClick={handleClick} />
    // Now props have stable references → memo works!
  );
}
```

### Custom Comparison Function

```jsx
const MemoizedComponent = React.memo(MyComponent, (prevProps, nextProps) => {
  // Return true to SKIP re-render (props are equal)
  // Return false to RE-RENDER (props changed)
  return prevProps.id === nextProps.id && prevProps.name === nextProps.name;
  // Ignores other props for comparison purposes
});
```

### When to Use React.memo

| ✅ Use memo when... | ❌ Don't use memo when... |
|---|---|
| Component renders often with same props | Component usually gets new props each time |
| Component's render is expensive | Component is simple (a few divs) |
| Component is a leaf node (no children) | Component has many children that change often |
| Component is in a large list | You haven't measured a performance problem |

---

## 7.3 Code Splitting with React.lazy and Suspense

### The Problem

By default, your entire React app is bundled into one JavaScript file. Users download ALL the code upfront, even for pages they never visit.

### The Solution — Lazy Loading

```jsx
import { lazy, Suspense } from 'react';

// Instead of static import (included in main bundle):
// import Dashboard from './pages/Dashboard';

// Lazy import (loaded on demand):
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Settings = lazy(() => import('./pages/Settings'));
const Analytics = lazy(() => import('./pages/Analytics'));

function App() {
  return (
    <Suspense fallback={<div className="spinner">Loading...</div>}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings" element={<Settings />} />
        <Route path="/analytics" element={<Analytics />} />
      </Routes>
    </Suspense>
  );
}
```

### How It Works

1. `React.lazy()` takes a function that returns a dynamic `import()`
2. The first time the component is needed, React calls the import function
3. While loading, the nearest `Suspense` boundary shows its `fallback`
4. Once loaded, the component renders normally
5. Subsequent renders use the cached module (no re-download)

### Suspense Placement Strategies

```jsx
// Strategy 1: One Suspense for the entire app (simple, but shows spinner for ANY lazy component)
<Suspense fallback={<FullPageSpinner />}>
  <App />
</Suspense>

// Strategy 2: Suspense per route (each page loads independently)
<Routes>
  <Route path="/dashboard" element={
    <Suspense fallback={<PageSkeleton />}>
      <Dashboard />
    </Suspense>
  } />
</Routes>

// Strategy 3: Nested Suspense (granular loading states)
<Suspense fallback={<PageSkeleton />}>
  <Dashboard>
    <Suspense fallback={<ChartSkeleton />}>
      <HeavyChart />
    </Suspense>
  </Dashboard>
</Suspense>
```

---

## 7.4 Performance Optimization Checklist

### Measuring First (Don't Optimize Blindly)

```jsx
// React DevTools Profiler (browser extension)
// 1. Open React DevTools → Profiler tab
// 2. Click Record
// 3. Interact with your app
// 4. Stop recording
// 5. See which components rendered, why, and how long
```

### Quick Wins

```
1. Move state DOWN — keep state as close to where it's used as possible
   (fewer components re-render when state changes)

2. Lift content UP — pass children as props instead of rendering them inside
   (children don't re-render if their parent's state changes)

3. Use keys properly — unique, stable keys for lists

4. Avoid inline objects/functions in JSX — they create new references every render

5. Lazy load routes and heavy components

6. Use React.memo sparingly — only for genuinely expensive components
```

### Move State Down Example

```jsx
// ❌ Bad: state in App re-renders everything
function App() {
  const [isOpen, setIsOpen] = useState(false);
  return (
    <div>
      <Header />                          {/* Re-renders unnecessarily */}
      <ExpensiveComponent />              {/* Re-renders unnecessarily */}
      <Modal isOpen={isOpen} onClose={() => setIsOpen(false)} />
    </div>
  );
}

// ✅ Good: state moved to ModalContainer, only it re-renders
function App() {
  return (
    <div>
      <Header />                          {/* Not affected */}
      <ExpensiveComponent />              {/* Not affected */}
      <ModalContainer />
    </div>
  );
}

function ModalContainer() {
  const [isOpen, setIsOpen] = useState(false);
  return <Modal isOpen={isOpen} onClose={() => setIsOpen(false)} />;
}
```

### Lift Content Up Example

```jsx
// ❌ Bad: ScrollTracker re-renders ExpensiveChild on every scroll
function ScrollTracker() {
  const [scrollY, setScrollY] = useState(0);
  useEffect(() => {
    const handler = () => setScrollY(window.scrollY);
    window.addEventListener('scroll', handler);
    return () => window.removeEventListener('scroll', handler);
  }, []);

  return (
    <div>
      <p>Scroll: {scrollY}</p>
      <ExpensiveChild />  {/* Re-renders on every scroll! */}
    </div>
  );
}

// ✅ Good: ExpensiveChild passed as children, doesn't re-render
function ScrollTracker({ children }) {
  const [scrollY, setScrollY] = useState(0);
  useEffect(() => {
    const handler = () => setScrollY(window.scrollY);
    window.addEventListener('scroll', handler);
    return () => window.removeEventListener('scroll', handler);
  }, []);

  return (
    <div>
      <p>Scroll: {scrollY}</p>
      {children}  {/* Same reference, doesn't re-render! */}
    </div>
  );
}

// Usage
<ScrollTracker>
  <ExpensiveChild />
</ScrollTracker>
```

**Why does this work?** `children` is a prop passed by the parent. When `ScrollTracker` re-renders, `children` is the same React element (same reference), so React skips re-rendering it.

---

## 7.5 Virtualization (Windowing)

For very long lists (thousands of items), don't render them all:

```jsx
// Using react-window library
import { FixedSizeList } from 'react-window';

function LongList({ items }) {
  return (
    <FixedSizeList
      height={500}        // Visible area height
      width="100%"
      itemCount={items.length}
      itemSize={50}        // Height of each row
    >
      {({ index, style }) => (
        <div style={style}>
          {items[index].name}
        </div>
      )}
    </FixedSizeList>
  );
  // Only renders ~10-15 items at a time, regardless of list size!
}
```

---

> **Next:** [08 — React Internals](./08_REACT_INTERNALS.md) — How React works under the hood.
