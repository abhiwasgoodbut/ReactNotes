# 08 — React Internals (How React Works Under the Hood)

---

## 8.1 The Reconciliation Algorithm

Reconciliation is the process of comparing two trees (old Virtual DOM vs new Virtual DOM) and determining the minimum set of changes to apply to the real DOM.

### The Naive Approach (Why React Doesn't Use It)

Comparing two arbitrary trees has O(n³) complexity. For 1,000 elements, that's **1 billion** comparisons. Completely unusable.

### React's Heuristic Approach — O(n) Diffing

React makes two assumptions to reduce complexity to O(n):

**Assumption 1: Different element types produce entirely different trees**

```jsx
// Old                        New
<div>                         <span>
  <Counter />         →        <Counter />
</div>                        </span>

// React doesn't try to reuse Counter.
// It DESTROYS the entire old tree and BUILDS a new one from scratch.
// Counter's state is LOST.
```

**Assumption 2: Keys identify which children are the same across renders**

```jsx
// Without keys — React compares by position
// Old:           New (prepended item):
<ul>              <ul>
  <li>A</li>        <li>C</li>   ← React: "A changed to C"
  <li>B</li>        <li>A</li>   ← React: "B changed to A"
</ul>               <li>B</li>   ← React: "new item, insert B"
                  </ul>
// Result: React updates 2 items and inserts 1 = 3 DOM operations

// With keys — React matches by key
// Old:                    New:
<ul>                       <ul>
  <li key="a">A</li>        <li key="c">C</li>  ← New! Insert C
  <li key="b">B</li>        <li key="a">A</li>  ← Same key, move A
</ul>                        <li key="b">B</li>  ← Same key, move B
                           </ul>
// Result: React inserts 1 item and moves 2 = cheaper
```

### The Diffing Process Step by Step

```
1. Compare root elements
   - Same type? → Update attributes, recurse into children
   - Different type? → Destroy old tree, build new tree

2. Compare children (of same-type parent)
   - With keys: match old and new children by key
   - Without keys: compare by position (index)

3. For each matched pair:
   - Same type? → Update (recurse)
   - Different type? → Replace

4. Collect all DOM operations (insertions, deletions, updates)

5. Apply them to the real DOM in one batch
```

---

## 8.2 Fiber Architecture (React 16+)

### The Problem with the Old Architecture (Stack Reconciler)

Before React 16, reconciliation was **synchronous and recursive**:

```
Start diffing → process component A → process component B → ... → Done
               ←─────────── Can't be interrupted! ──────────────→
```

If diffing took 50ms, the main thread was blocked for 50ms. No user input, no animations — everything freezes. For complex apps, this caused visible jank.

### The Solution — Fiber

Fiber breaks rendering work into small **units of work** that can be:
- **Paused** (to let the browser handle user input)
- **Resumed** (pick up where you left off)
- **Aborted** (throw away work if something more urgent comes in)
- **Prioritized** (user interactions > data fetching > off-screen rendering)

### What is a Fiber (the data structure)?

Each React element gets a corresponding **Fiber node** — a JavaScript object that contains:

```javascript
{
  // Identity
  type: 'div',            // or MyComponent
  key: null,
  
  // Relationships (linked list, not tree — for efficient traversal)
  child: fiberNode,       // First child
  sibling: fiberNode,     // Next sibling
  return: fiberNode,      // Parent
  
  // State
  memoizedState: {},      // Hooks linked list for functional components
  memoizedProps: {},      // Props from last render
  pendingProps: {},       // New props for this render
  
  // Work
  effectTag: 'UPDATE',   // What needs to happen (PLACEMENT, UPDATE, DELETION)
  
  // Priority
  lanes: 0b0001,         // Priority bitmask
}
```

### The Two-Phase Process

```
PHASE 1: RENDER (can be interrupted)
─────────────────────────────────────
  - React walks the fiber tree
  - Calls component functions
  - Diffs old vs new
  - Marks fibers with effects (what DOM changes are needed)
  - This is all in-memory, no DOM changes yet
  - Can be paused and resumed!

PHASE 2: COMMIT (cannot be interrupted)
─────────────────────────────────────
  - React applies all DOM changes in one synchronous batch
  - Runs useLayoutEffect
  - Browser paints
  - Runs useEffect
  - This is fast because all the "thinking" was done in Phase 1
```

### Double Buffering

React maintains TWO fiber trees:

```
Current Tree (what's on screen)    Work-In-Progress Tree (being built)
        ┌──App──┐                         ┌──App──┐
        │       │                         │       │
     Header   Content                  Header   Content
                │                                 │
            ArticleList                       ArticleList
                                              (updated!)
```

When the WIP tree is complete, React swaps it with the current tree in one operation. This is called **double buffering** (same technique used in game rendering).

---

## 8.3 Concurrent Features (React 18+)

### What is Concurrent Rendering?

In concurrent mode, React can work on multiple versions of the UI at the same time and choose which one to show:

```
User types "a" → React starts rendering search results for "a"
User types "b" → React PAUSES "a" work, starts rendering for "ab"
                 (doesn't throw away "a" work, might reuse it)
```

### useTransition — Mark Updates as Non-Urgent

```jsx
function SearchResults() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [isPending, startTransition] = useTransition();

  const handleChange = (e) => {
    setQuery(e.target.value);  // URGENT: update the input immediately

    startTransition(() => {
      // NON-URGENT: can be interrupted if user keeps typing
      setResults(filterResults(e.target.value));
    });
  };

  return (
    <div>
      <input value={query} onChange={handleChange} />
      {isPending && <Spinner />}
      <ResultList results={results} />
    </div>
  );
}
```

**How it works:** `startTransition` tells React "this update is less important." React keeps the input responsive and defers the expensive result filtering. If the user types again before filtering finishes, React abandons the old work.

### useDeferredValue — Defer a Value

```jsx
function SearchResults({ query }) {
  // deferredQuery lags behind query — updates when React has time
  const deferredQuery = useDeferredValue(query);
  
  // Expensive computation uses the deferred value
  const results = useMemo(() => 
    filterItems(deferredQuery), 
    [deferredQuery]
  );

  return (
    <div style={{ opacity: query !== deferredQuery ? 0.7 : 1 }}>
      {results.map(item => <Item key={item.id} {...item} />)}
    </div>
  );
}
```

### Suspense for Data Fetching (Emerging Pattern)

```jsx
// With Suspense, components can "suspend" while waiting for data
function ProfilePage({ userId }) {
  return (
    <Suspense fallback={<ProfileSkeleton />}>
      <ProfileDetails userId={userId} />
      <Suspense fallback={<PostsSkeleton />}>
        <ProfilePosts userId={userId} />
      </Suspense>
    </Suspense>
  );
}

// ProfileDetails "suspends" (throws a promise) while fetching
// Suspense catches it and shows the fallback
// When data is ready, ProfileDetails renders normally
```

---

## 8.4 How React Handles State Internally

### The Hooks Linked List

Each fiber has a `memoizedState` that points to a linked list of hook objects:

```javascript
// For a component with: useState(0), useState(''), useEffect(...)
fiber.memoizedState = {
  // First hook: useState(0)
  memoizedState: 0,
  queue: { /* update queue */ },
  next: {
    // Second hook: useState('')
    memoizedState: '',
    queue: { /* update queue */ },
    next: {
      // Third hook: useEffect(...)
      memoizedState: { /* effect object */ },
      next: null
    }
  }
};
```

**This is why hooks must be called in the same order every render** — React walks this linked list sequentially.

### The Update Queue

When you call `setState(newValue)`:

```javascript
// 1. Create an update object
const update = {
  action: newValue,    // or a function for functional updates
  next: null,
  lane: currentLane    // Priority
};

// 2. Add it to the hook's queue (circular linked list)
hook.queue.pending = update;

// 3. Schedule a re-render
scheduleUpdateOnFiber(fiber, lane);

// 4. When React processes this fiber:
//    - It drains the queue
//    - Applies each update to get the new state
//    - Stores it in memoizedState
```

---

## 8.5 React's Event System Internals

### Event Delegation

React doesn't attach event listeners to individual DOM elements. Instead:

```
React 17+: ONE event listener on the ROOT container
            ↓
When any event fires anywhere in the app:
  1. React catches it at the root
  2. Finds which fiber the event target belongs to
  3. Traverses UP the fiber tree (simulating bubbling)
  4. Calls each handler it finds along the way
  5. Uses its own SyntheticEvent wrapper
```

**Why?** Performance. Instead of thousands of listeners, there's just one. Also enables consistent behavior across browsers.

---

## 8.6 Key Takeaways

```
React Internals Summary:
━━━━━━━━━━━━━━━━━━━━━━━
1. Virtual DOM → Plain JS objects representing UI
2. Reconciliation → O(n) diffing with type + key heuristics
3. Fiber → Linked list of work units, interruptible rendering
4. Two phases → Render (interruptible) + Commit (synchronous)
5. Concurrent → Multiple UI versions, priority-based scheduling
6. Hooks → Linked list attached to fiber, order-dependent
7. Events → Delegated to root, synthetic wrappers
```

---

> **Next:** [09 — React Router & State Management](./09_ROUTER_AND_STATE.md) — Navigation and global state.
