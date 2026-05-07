# 10 — Interview Questions & Patterns (80+ Questions with Deep Answers)

---

## SECTION A: Fundamentals (Questions 1–20)

### Q1: What is React? Why use it?
**Answer:** React is a JavaScript library for building user interfaces. You use it because:
- **Declarative:** You describe what the UI should look like, React handles DOM updates
- **Component-based:** Reusable pieces of UI with encapsulated logic
- **Virtual DOM:** Efficient updates by diffing in memory before touching the real DOM
- **Ecosystem:** Massive community, libraries, and tooling

### Q2: What is the Virtual DOM and how does it work?
**Answer:** The Virtual DOM is a lightweight JavaScript object representation of the real DOM. When state changes:
1. React creates a new Virtual DOM tree
2. Diffs it against the previous tree (reconciliation)
3. Calculates the minimum set of real DOM changes
4. Applies them in a single batch

This is faster because JS object comparisons are cheap, while DOM operations are expensive.

### Q3: What is JSX? Can React work without it?
**Answer:** JSX is a syntax extension that lets you write HTML-like code in JavaScript. It compiles to `React.createElement()` calls via Babel. Yes, React works without JSX — you'd just write `createElement` calls directly, but it's much less readable.

### Q4: Why can't browsers read JSX directly?
**Answer:** JSX is not valid JavaScript. Browsers only understand JS. A build tool (Babel) must transform JSX into valid `React.createElement()` calls before the browser can execute it.

### Q5: What is the difference between a React Element and a Component?
**Answer:**
- **Element:** A plain JavaScript object describing what to render: `{ type: 'div', props: { children: 'Hello' } }`. Created by JSX or `createElement()`. Immutable.
- **Component:** A function (or class) that accepts props and returns elements. It's a blueprint/factory.

### Q6: What are Pure Components?
**Answer:** Components that always return the same output for the same input, with no side effects during rendering. They don't modify external variables, don't mutate their inputs, and don't read from changing external sources during render.

### Q7: What is the significance of keys in React?
**Answer:** Keys help React identify which list items changed, were added, or removed. Without stable keys, React uses position-based comparison which can cause:
- Wrong state attached to wrong elements
- Unnecessary DOM updates
- Input values appearing in wrong positions

Keys must be **unique among siblings** and **stable across renders**.

### Q8: What happens if you use array index as key?
**Answer:** It works fine for **static lists that never reorder**. But if items can be added, removed, or reordered:
- React matches by position, not identity
- State gets mixed up between elements
- Inputs show wrong values
- Performance degrades (unnecessary DOM updates)

### Q9: What is the difference between state and props?
**Answer:**
| Props | State |
|-------|-------|
| Passed from parent | Managed within the component |
| Read-only (immutable) | Can be updated via setter |
| Controlled by parent | Controlled by the component itself |

Both trigger re-renders when they change.

### Q10: Why should we not update state directly?
**Answer:** `state.count = 5` doesn't trigger a re-render because React doesn't know the value changed. React uses the setter function to:
1. Schedule a re-render
2. Compare old vs new state (by reference for objects)
3. Only update the DOM if state actually changed

### Q11: What is "lifting state up"?
**Answer:** Moving state to the nearest common ancestor of components that need it. Child components receive the state as props and communicate changes via callback props. This maintains React's one-way data flow.

### Q12: What is the difference between controlled and uncontrolled components?
**Answer:**
- **Controlled:** React state is the source of truth. Input value is set by state, changes go through an onChange handler that updates state.
- **Uncontrolled:** The DOM is the source of truth. You read values from the DOM via refs when needed.

### Q13: What are React Fragments? Why use them?
**Answer:** `<React.Fragment>` (or `<>`) lets you return multiple elements without adding an extra DOM node. Use them to avoid unnecessary wrapper `<div>`s that break CSS layouts or add meaningless HTML structure.

### Q14: What is the children prop?
**Answer:** A special prop that contains whatever JSX you put between a component's opening and closing tags. It enables composition — wrapping components around arbitrary content.

### Q15: What is prop drilling? How do you solve it?
**Answer:** Passing props through many intermediate components that don't use them. Solutions:
1. **Component composition** (restructure to avoid intermediaries)
2. **Context API** (provide data at a high level, consume anywhere below)
3. **State management library** (Redux, Zustand)

### Q16: What is React.StrictMode?
**Answer:** A development-only wrapper that helps find bugs by:
- Double-invoking component functions to detect impure rendering
- Double-invoking effects to detect missing cleanup
- Warning about deprecated APIs

Has zero effect in production builds.

### Q17: What is the difference between createElement and JSX?
**Answer:** JSX is syntactic sugar. `<div className="x">Hello</div>` compiles to `React.createElement('div', { className: 'x' }, 'Hello')`. They produce the same React element object.

### Q18: Why className instead of class in JSX?
**Answer:** Because `class` is a reserved keyword in JavaScript (used for ES6 classes). JSX compiles to JS, so it uses `className` to avoid conflicts.

### Q19: What is Synthetic Event?
**Answer:** React's cross-browser wrapper around native DOM events. Benefits:
- Consistent API across all browsers
- Event delegation (one listener on root)
- Integration with React's batching system

### Q20: What is the purpose of `e.preventDefault()` in React?
**Answer:** Prevents the browser's default action for an event (e.g., form submission causing page reload, link navigation). Unlike vanilla HTML, you can't return `false` from a React event handler — you must call `e.preventDefault()` explicitly.

---

## SECTION B: Hooks (Questions 21–40)

### Q21: What are Hooks? Why were they introduced?
**Answer:** Functions that let functional components use React features (state, lifecycle, context). Introduced to solve:
- **Logic reuse** without HOCs/render props
- **Collocated logic** (related code in one place, not split across lifecycle methods)
- **No `this` confusion** from class components

### Q22: What are the rules of Hooks?
**Answer:**
1. **Only call at the top level** — not inside conditions, loops, or nested functions
2. **Only call from React functions** — components or custom hooks

**Why:** React identifies hooks by call order. Conditional calls break the order.

### Q23: Explain useState in depth.
**Answer:** Creates a state variable that persists across re-renders:
```jsx
const [value, setValue] = useState(initialValue);
```
- `value`: current state
- `setValue`: function to update state and trigger re-render
- `initialValue`: used only on first render (can be a function for lazy initialization)
- State updates are **batched** and **asynchronous**
- For objects/arrays, you must create new references (spread operator)

### Q24: What is the difference between `setState(newValue)` and `setState(prev => newValue)`?
**Answer:** 
- `setState(newValue)`: Uses the current closure value. If called multiple times in one handler, all calls use the same stale value.
- `setState(prev => newValue)`: Receives the latest pending state. Multiple calls chain correctly.

### Q25: What is useEffect? When does it run?
**Answer:** Performs side effects after render:
- No deps: runs after every render
- `[]`: runs once after mount, cleanup on unmount
- `[a, b]`: runs when `a` or `b` changes, cleanup before re-run and on unmount

Runs AFTER browser paint (non-blocking).

### Q26: What is the cleanup function in useEffect?
**Answer:** The function returned from useEffect. Runs:
1. Before the effect re-runs (when dependencies change)
2. When the component unmounts

Used to prevent memory leaks (removing listeners, cancelling subscriptions, aborting fetches).

### Q27: Why can't useEffect callback be async?
**Answer:** useEffect expects either `undefined` or a cleanup function as the return value. An `async` function returns a `Promise`, which React can't use for cleanup. Solution: define an async function inside and call it.

### Q28: What is useContext?
**Answer:** Reads a value from the nearest matching Context Provider above in the tree. The component re-renders whenever the context value changes.

### Q29: What is useReducer? When to use it over useState?
**Answer:** Like useState but for complex state logic. Takes a reducer function `(state, action) => newState`. Use when:
- State has multiple sub-values
- Next state depends on previous state in complex ways
- You want centralized, predictable state transitions

### Q30: What is useRef?
**Answer:** Returns a mutable object `{ current: value }` that:
- Persists across re-renders
- Does NOT trigger re-render when changed
- Can hold DOM references or any mutable value

### Q31: What is useMemo?
**Answer:** Caches the result of an expensive computation. Only recomputes when dependencies change. Prevents unnecessary recalculations on every render.

### Q32: What is useCallback?
**Answer:** Caches a function reference. Same as `useMemo(() => fn, deps)`. Primary use: preventing unnecessary re-renders of memoized children that receive the function as a prop.

### Q33: What is the difference between useMemo and useCallback?
**Answer:**
- `useMemo(() => computeValue(), [deps])` — caches the **return value**
- `useCallback(fn, [deps])` — caches the **function itself**

### Q34: What is useLayoutEffect?
**Answer:** Same as useEffect, but fires **synchronously after DOM mutation, before browser paint**. Use for DOM measurements that must happen before the user sees anything (prevents flicker).

### Q35: What are Custom Hooks?
**Answer:** Functions starting with `use` that compose built-in hooks to extract reusable stateful logic. They're not a React API — just a convention that enables hook rules enforcement.

### Q36: Can you use hooks inside a regular JavaScript function?
**Answer:** No. Hooks can only be called inside React component functions or custom hooks. This is enforced by the Rules of Hooks.

### Q37: What happens if you call useState inside an if statement?
**Answer:** React crashes or produces wrong results. Hooks are identified by call order. If a condition changes which hooks run, the order shifts, and React maps the wrong state to the wrong hook.

### Q38: How does React know which state belongs to which useState?
**Answer:** By call order. React maintains an internal array/linked list of hook states per component. First `useState` call maps to index 0, second to index 1, etc. This is why hooks must always be called in the same order.

### Q39: What is the stale closure problem?
**Answer:** When a function captures a state value from a previous render and uses it later. The value is "stale" because state has since changed. Solution: use functional updates `setState(prev => ...)` or add the value to useEffect dependencies.

### Q40: How do you share logic between two components?
**Answer:** Create a custom hook. Before hooks: HOCs or render props. Custom hooks are simpler, don't add wrapper components to the tree, and compose naturally.

---

## SECTION C: Advanced Concepts (Questions 41–60)

### Q41: What is the reconciliation algorithm?
**Answer:** React's O(n) diffing algorithm based on two heuristics:
1. Different element types produce different trees (destroy and rebuild)
2. Keys identify which children are stable across renders

### Q42: What is the Fiber architecture?
**Answer:** React's internal engine (since v16) that enables:
- **Incremental rendering** (break work into chunks)
- **Prioritization** (urgent updates first)
- **Pause/resume** (yield to browser for responsiveness)

Each element becomes a "fiber" node in a linked list with child/sibling/return pointers.

### Q43: What are the two phases of React rendering?
**Answer:**
1. **Render phase** (interruptible): React calls components, diffs trees, computes changes
2. **Commit phase** (synchronous): React applies DOM changes, runs layout effects, browser paints, runs effects

### Q44: What is React.memo?
**Answer:** A higher-order component that memoizes a functional component. Skips re-rendering if props haven't changed (shallow comparison). Only effective if the component is expensive and receives stable props.

### Q45: What is an Error Boundary?
**Answer:** A class component that catches JavaScript errors in its child tree during rendering, lifecycle methods, and constructors. Shows fallback UI instead of crashing the app. Cannot be written as a functional component (no hook equivalent for componentDidCatch).

### Q46: What are Portals?
**Answer:** `createPortal(child, domNode)` renders children into a DOM node outside the parent hierarchy. Used for modals, tooltips, dropdowns that need to escape parent CSS constraints. Events still bubble through the React tree.

### Q47: What is forwardRef?
**Answer:** Lets a component receive a `ref` and forward it to a child DOM element. Necessary because `ref` is not a regular prop — React handles it specially.

### Q48: What is useImperativeHandle?
**Answer:** Used with `forwardRef` to customize the ref value exposed to parent components. Instead of exposing the entire DOM node, you expose a limited API.

### Q49: What is React.lazy?
**Answer:** Enables code splitting by lazy-loading components. Takes a function that returns a dynamic `import()`. The component is loaded only when first rendered. Must be wrapped in `Suspense`.

### Q50: What is Suspense?
**Answer:** A component that shows fallback content while waiting for lazy-loaded children or (in newer React) asynchronous data. Acts as a boundary for loading states.

### Q51: What is useTransition?
**Answer:** Marks a state update as non-urgent (transition). React keeps the UI responsive by prioritizing urgent updates (typing) over transitions (filtering results). Returns `[isPending, startTransition]`.

### Q52: What is useDeferredValue?
**Answer:** Returns a deferred version of a value that lags behind the actual value. React updates the deferred value when it has spare time. Useful for keeping the UI responsive while computing expensive derived state.

### Q53: What is the difference between useTransition and useDeferredValue?
**Answer:**
- `useTransition`: You control WHEN to mark an update as non-urgent (wrap the setState call)
- `useDeferredValue`: React controls WHEN to update (you give it a value, React defers it)

Use `useTransition` when you control the state update. Use `useDeferredValue` when you receive the value as a prop.

### Q54: What is prop immutability and why does React enforce it?
**Answer:** Props are read-only. Children cannot modify props because:
- It breaks one-way data flow (parent → child)
- React compares props by reference to detect changes
- Mutating props would make behavior unpredictable

### Q55: What is the significance of `$$typeof` in React elements?
**Answer:** It's a `Symbol` (Symbol.for('react.element')). Since Symbols can't be serialized to JSON, a malicious server cannot inject fake React elements through JSON responses, preventing a class of XSS attacks.

### Q56: Can you explain event delegation in React?
**Answer:** React attaches a single event listener to the root DOM container (in v17+). When any event fires, React:
1. Catches it at the root
2. Determines which fiber node it belongs to
3. Creates a SyntheticEvent
4. Simulates bubbling through the React tree

### Q57: What is state batching?
**Answer:** React groups multiple state updates into a single re-render. In React 18+, ALL state updates are batched (event handlers, timeouts, promises, native events). This prevents unnecessary intermediate renders.

### Q58: What is a Higher-Order Component (HOC)?
**Answer:** A function that takes a component and returns an enhanced component. Pattern for reusing component logic (e.g., adding auth checks, theming). Less common now that custom hooks exist.

### Q59: What is the Render Props pattern?
**Answer:** A component takes a function prop that it calls with some data, letting the caller decide how to render. Replaced by custom hooks in most cases.

### Q60: What is the Compound Component pattern?
**Answer:** Related components that share implicit state through context. The parent manages state, children consume it. Results in a clean, declarative API (e.g., `<Tabs><Tab>...</Tab></Tabs>`).

---

## SECTION D: Practical & Tricky (Questions 61–80+)

### Q61: How would you optimize a React app that's slow?
**Answer:**
1. **Profile first** — use React DevTools Profiler to find bottlenecks
2. **Move state down** — keep state near where it's used
3. **Lift content up** — pass children as props
4. **Memoize** — React.memo, useMemo, useCallback (only for proven bottlenecks)
5. **Virtualize lists** — react-window for 1000+ items
6. **Code split** — React.lazy for route-based splitting
7. **Debounce** — delay expensive operations

### Q62: What causes infinite loops in useEffect?
**Answer:**
- Setting state without dependencies: `useEffect(() => setX(1))` — no deps, runs every render, sets state, triggers render...
- Object/array/function in deps: new reference every render
- Missing cleanup for subscriptions

### Q63: Can you update state during rendering?
**Answer:** Yes, but only conditionally. React allows it as a pattern to "adjust state during render" without an extra render cycle:
```jsx
function List({ items }) {
  const [prevItems, setPrevItems] = useState(items);
  const [selection, setSelection] = useState(null);
  
  if (items !== prevItems) {
    setPrevItems(items);
    setSelection(null);  // Reset selection when items change
  }
}
```

### Q64: What is the difference between `useEffect(() => {}, [])` and `componentDidMount`?
**Answer:**
- `componentDidMount`: runs synchronously after mount, before paint
- `useEffect(fn, [])`: runs asynchronously after paint

This means `useEffect` may show a brief flash of initial state. For DOM measurements that must happen before paint, use `useLayoutEffect`.

### Q65: Why does React need a root element?
**Answer:** React takes control of one DOM element and manages everything inside it. It needs a single entry point to mount the Virtual DOM tree. Components must return one root element because `createElement` creates one node.

### Q66: What is the difference between `React.createElement` and `cloneElement`?
**Answer:**
- `createElement`: creates a NEW element from scratch
- `cloneElement`: copies an existing element and merges new props into it. Used to inject props into children you don't control.

### Q67: How does React handle forms differently from HTML?
**Answer:**
- `value` instead of DOM property (controlled inputs)
- `onChange` fires on every keystroke (HTML's `onchange` fires on blur)
- `defaultValue` for uncontrolled default values
- `htmlFor` instead of `for` on labels
- Form submission handled with `onSubmit` + `e.preventDefault()`

### Q68: What is the significance of `Object.is` in React?
**Answer:** React uses `Object.is()` to compare old and new state/props values. If they're the same, React bails out of re-rendering. This is why:
- Mutating objects doesn't trigger re-renders (same reference)
- New objects always trigger re-renders (different reference)
- `NaN === NaN` is true with `Object.is` (unlike `===`)

### Q69: Can a child component modify its parent's state?
**Answer:** Not directly. The parent passes a callback function as a prop. The child calls this function, which triggers a state update in the parent. Data flows down, events flow up.

### Q70: What happens when you call setState in render?
**Answer:** If unconditional, it causes an infinite loop (render → setState → render → ...). If conditional (e.g., `if (props !== prevProps)`), React allows it as a way to synchronize derived state.

### Q71: How do you handle errors in event handlers?
**Answer:** Error Boundaries don't catch event handler errors. Use try/catch inside the handler:
```jsx
const handleClick = () => {
  try { riskyOperation(); } 
  catch (err) { setError(err.message); }
};
```

### Q72: What is the key difference between `map()` and `forEach()` in React?
**Answer:** `map()` returns a new array (needed for rendering lists in JSX). `forEach()` returns `undefined`. JSX expressions must evaluate to a value, so only `map()` works inside JSX.

### Q73: What is hydration?
**Answer:** The process of attaching React's event handlers and state to server-rendered HTML. The server sends pre-rendered HTML (fast initial load), then React "hydrates" it by making it interactive without re-rendering the DOM.

### Q74: What is `dangerouslySetInnerHTML`?
**Answer:** React's replacement for `innerHTML`. Takes an object `{{ __html: string }}`. Bypasses React's XSS protection. The cumbersome API is intentional — to remind you it's dangerous.

### Q75: What is a controlled component's main advantage?
**Answer:** Single source of truth. The React state always matches what the user sees. You can:
- Validate on every keystroke
- Format input (e.g., phone numbers)
- Conditionally enable/disable submit
- Enforce character limits
- Transform values in real-time

### Q76: Why does React re-render children when parent re-renders?
**Answer:** By default, React re-renders all children to be safe — it can't know if children depend on parent's state. This is intentional: correctness over performance. Use `React.memo` to opt out.

### Q77: What is the difference between `useRef` and `createRef`?
**Answer:**
- `useRef`: returns the SAME ref object across re-renders (for functional components)
- `createRef`: creates a NEW ref object every time it's called (for class components, or one-time use)

### Q78: Explain the React component rendering lifecycle in order.
**Answer:**
```
1. Trigger (state change, parent re-render, context change)
2. Render phase: React calls component function, creates new elements
3. Reconciliation: diff old tree vs new tree
4. Commit phase: apply DOM changes
5. useLayoutEffect runs (synchronous, before paint)
6. Browser paints
7. useEffect runs (asynchronous, after paint)
```

### Q79: What is the difference between `null`, `undefined`, `false`, and `0` in JSX?
**Answer:**
- `null` → renders nothing
- `undefined` → renders nothing
- `false` → renders nothing
- `0` → renders the text "0" ← **This is the gotcha!**
- `""` (empty string) → renders nothing

This is why `{count && <Component />}` renders "0" when count is 0.

### Q80: What design pattern does `useReducer` + `Context` implement?
**Answer:** The Flux/Redux pattern — centralized state management with unidirectional data flow:
- State lives in one place (reducer)
- Components dispatch actions (events describing what happened)
- Reducer processes actions and returns new state
- State flows down via context

---

## SECTION E: Coding Patterns (Interview Favorites)

### Pattern 1: Debounced Search Input

```jsx
function useDebounce(value, delay) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debounced;
}
```

### Pattern 2: Previous Value Hook

```jsx
function usePrevious(value) {
  const ref = useRef();
  useEffect(() => { ref.current = value; });
  return ref.current;
}
```

### Pattern 3: Click Outside Hook

```jsx
function useClickOutside(ref, callback) {
  useEffect(() => {
    const handler = (e) => {
      if (ref.current && !ref.current.contains(e.target)) {
        callback();
      }
    };
    document.addEventListener('mousedown', handler);
    return () => document.removeEventListener('mousedown', handler);
  }, [ref, callback]);
}
```

### Pattern 4: Window Size Hook

```jsx
function useWindowSize() {
  const [size, setSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight,
  });
  useEffect(() => {
    const handler = () => setSize({ 
      width: window.innerWidth, 
      height: window.innerHeight 
    });
    window.addEventListener('resize', handler);
    return () => window.removeEventListener('resize', handler);
  }, []);
  return size;
}
```

### Pattern 5: Intersection Observer Hook

```jsx
function useOnScreen(ref, threshold = 0) {
  const [isVisible, setIsVisible] = useState(false);
  useEffect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => setIsVisible(entry.isIntersecting),
      { threshold }
    );
    if (ref.current) observer.observe(ref.current);
    return () => observer.disconnect();
  }, [ref, threshold]);
  return isVisible;
}
```

---

## Quick Revision Table

| Concept | One-Liner |
|---------|-----------|
| Virtual DOM | JS object mirror of real DOM for efficient diffing |
| JSX | Syntax sugar for `React.createElement()` |
| Fiber | Linked list architecture enabling interruptible rendering |
| Reconciliation | O(n) tree diffing using type + key heuristics |
| useState | State slot identified by call order, triggers re-render |
| useEffect | Side effects after paint, cleanup before re-run/unmount |
| useRef | Mutable container that doesn't trigger re-render |
| useMemo | Cached computation result |
| useCallback | Cached function reference |
| useReducer | Centralized state transitions via action dispatch |
| useContext | Read value from nearest Provider above |
| React.memo | Skip re-render if props unchanged |
| React.lazy | Code-split a component, load on demand |
| Suspense | Show fallback while children are loading |
| Portal | Render into different DOM node, keep React tree |
| Error Boundary | Catch render errors, show fallback UI |
| forwardRef | Pass ref through a component to a child |
| useTransition | Mark updates as non-urgent |
| Batching | Group multiple setState calls into one re-render |

---

> 🎯 **You've reached the end.** Go back to [00_INDEX.md](./00_INDEX.md) for the full table of contents.  
> **Remember:** Understanding WHY > memorizing WHAT. If you understand the mental models, you can derive any answer.
