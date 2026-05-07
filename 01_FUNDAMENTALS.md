# 01 — React Fundamentals (The Foundation of Everything)

---

## 1.1 What is React — Really?

React is a **JavaScript library** for building **user interfaces**. But what does that actually mean?

### The Core Problem React Solves

Before React, developers built UIs by **directly manipulating the DOM** (Document Object Model):

```javascript
// Vanilla JS approach — manual DOM manipulation
const counter = document.getElementById('counter');
let count = 0;

function increment() {
  count++;
  counter.textContent = count;      // YOU manually update the DOM
  counter.style.color = count > 10 ? 'red' : 'black'; // YOU manage every visual change
}
```

**Problem:** As your app grows, you have **hundreds of elements** that depend on **dozens of state values**. Manually keeping the DOM in sync with your data becomes a nightmare. You end up with spaghetti code where:
- Changing one value requires updating 15 different DOM elements
- You forget to update something → **bugs**
- No clear structure → **unmaintainable**

### React's Big Idea: Declarative UI

React flips the model. Instead of telling the browser *how* to update the DOM step-by-step (imperative), you **describe what the UI should look like** for any given state (declarative):

```jsx
// React approach — declarative
function Counter() {
  const [count, setCount] = useState(0);
  
  // You DESCRIBE the UI. React figures out HOW to update the DOM.
  return (
    <p style={{ color: count > 10 ? 'red' : 'black' }}>
      {count}
    </p>
  );
}
```

**You write a function that returns what the UI should look like. React calls this function, compares the result to what's currently on screen, and makes the minimum necessary DOM changes.**

This is the entire mental model of React. Everything else is details.

---

## 1.2 The Virtual DOM — Why React is Fast

### What is the DOM?

The DOM is the browser's internal representation of your HTML. It's a tree of objects:

```
document
  └── html
       ├── head
       │    └── title
       └── body
            ├── div#app
            │    ├── h1
            │    └── p
            └── footer
```

**Key fact:** DOM operations are **expensive**. Every time you change the DOM:
1. Browser recalculates styles (CSS)
2. Browser recalculates layout (positions & sizes)
3. Browser repaints pixels on screen

Changing 100 DOM nodes individually = 100 recalculations. This is slow.

### What is the Virtual DOM?

The Virtual DOM is a **plain JavaScript object** that mirrors the structure of the real DOM:

```javascript
// This is roughly what a Virtual DOM node looks like
const vNode = {
  type: 'div',
  props: { className: 'container' },
  children: [
    {
      type: 'h1',
      props: {},
      children: ['Hello World']
    },
    {
      type: 'p',
      props: { style: { color: 'red' } },
      children: ['Welcome']
    }
  ]
};
```

**Why?** Because JavaScript objects are **cheap** to create and compare. DOM nodes are **expensive** to create and modify.

### How the Virtual DOM Works (The Diffing Process)

```
Step 1: State changes (e.g., user clicks a button)
            ↓
Step 2: React calls your component function again
            ↓
Step 3: React creates a NEW Virtual DOM tree from the return value
            ↓
Step 4: React COMPARES (diffs) the new tree with the old tree
            ↓
Step 5: React calculates the MINIMUM set of real DOM changes needed
            ↓
Step 6: React applies those changes to the real DOM in ONE batch
```

**The key insight:** Instead of making 100 individual DOM updates, React:
1. Does all the comparison work in fast JavaScript-land
2. Batches the real DOM changes into as few operations as possible
3. The browser only recalculates layout/paint ONCE

### Why Not Just Replace the Entire DOM?

You might think: "Why not just wipe the DOM and rebuild it?" Because:
- You'd lose focus state (which input is focused)
- You'd lose scroll position
- You'd lose animations mid-flight
- You'd lose form input values
- It would be slow for large pages

React's diffing is smart enough to say: "Only this one `<p>` tag's text changed — update just that."

---

## 1.3 JSX — Deep Dive

### What is JSX?

JSX looks like HTML inside JavaScript, but **it is NOT HTML**. It's a syntax extension that gets **compiled** to regular JavaScript function calls.

```jsx
// What you write (JSX):
const element = <h1 className="title">Hello, {name}!</h1>;

// What Babel compiles it to (JavaScript):
const element = React.createElement('h1', { className: 'title' }, 'Hello, ' + name + '!');

// In React 17+, Babel uses a different transform:
const element = _jsx('h1', { className: 'title', children: 'Hello, ' + name + '!' });
```

### Why className Instead of class?

Because JSX compiles to JavaScript, and `class` is a **reserved keyword** in JavaScript (used for ES6 classes). So React uses `className` instead. Same reason `htmlFor` instead of `for`.

```jsx
// ❌ This would conflict with JavaScript's class keyword
<div class="container">

// ✅ React uses className
<div className="container">
```

### JSX Expressions — The Curly Braces `{}`

Curly braces let you embed **any JavaScript expression** inside JSX:

```jsx
// Variables
<p>{userName}</p>

// Function calls
<p>{getFullName(user)}</p>

// Ternary (conditional expression)
<p>{isLoggedIn ? 'Welcome!' : 'Please sign in'}</p>

// Math
<p>{price * quantity}</p>

// Array methods
<ul>{items.map(item => <li key={item.id}>{item.name}</li>)}</ul>
```

**Critical rule:** Only **expressions** work inside `{}`. Not **statements**.

```jsx
// ✅ Expression — produces a value
{isLoggedIn ? 'Yes' : 'No'}

// ❌ Statement — does NOT produce a value
{if (isLoggedIn) { return 'Yes' }}  // SYNTAX ERROR!

// ❌ Statement
{for (let i = 0; i < 5; i++) { ... }}  // SYNTAX ERROR!
```

**Why?** Because JSX compiles to function arguments. You can't put an `if` statement inside a function argument:
```javascript
// This makes no sense in JavaScript:
React.createElement('p', null, if (x) { 'hello' })
```

### JSX Must Return ONE Root Element

```jsx
// ❌ Error — two root elements
return (
  <h1>Title</h1>
  <p>Content</p>
);

// ✅ Wrap in a single parent
return (
  <div>
    <h1>Title</h1>
    <p>Content</p>
  </div>
);

// ✅ Or use a Fragment to avoid extra DOM nodes
return (
  <>
    <h1>Title</h1>
    <p>Content</p>
  </>
);
```

**Why?** Because your component returns the result of `React.createElement()`, which creates ONE node. You can't return two things from a function without wrapping them.

```javascript
// This is what JSX compiles to — ONE createElement call:
return React.createElement('div', null,
  React.createElement('h1', null, 'Title'),
  React.createElement('p', null, 'Content')
);
```

### React Fragment `<>...</>` vs `<React.Fragment>`

```jsx
// Short syntax — no extra DOM node, but can't pass keys
<>
  <li>Item 1</li>
  <li>Item 2</li>
</>

// Full syntax — can pass a key (needed in lists)
<React.Fragment key={item.id}>
  <dt>{item.term}</dt>
  <dd>{item.definition}</dd>
</React.Fragment>
```

### JSX is Type-Safe

JSX prevents **XSS (Cross-Site Scripting)** attacks by default:

```jsx
const userInput = '<script>alert("hacked!")</script>';

// React automatically ESCAPES this — it renders as plain text, not as a script
<p>{userInput}</p>
// Renders: <script>alert("hacked!")</script>  (visible text, not executed)
```

**Why?** React converts everything inside `{}` to a string before inserting it into the DOM. It never uses `innerHTML`.

If you genuinely need to render raw HTML (dangerous!):
```jsx
<div dangerouslySetInnerHTML={{ __html: trustedHtml }} />
```

---

## 1.4 How React Renders — The Full Picture

### Initial Render

```
1. ReactDOM.createRoot(document.getElementById('root'))
   → React takes control of the #root div

2. root.render(<App />)
   → React calls the App function
   → App returns JSX
   → JSX is compiled to React.createElement() calls
   → These create Virtual DOM nodes
   → React converts Virtual DOM to real DOM nodes
   → React inserts them into #root
```

### Re-render (Update)

```
1. Something triggers a state change (setState, useState setter)
2. React marks the component as "needs re-render"
3. React calls the component function AGAIN
4. Gets a NEW Virtual DOM tree
5. Diffs new tree vs old tree
6. Applies minimum DOM changes
```

**Critical understanding:** When a component re-renders, **React calls the entire function again.** Every variable, every function inside it is re-created. This is important for understanding hooks.

### What Triggers a Re-render?

1. **State change** — `setState()` or `useState` setter
2. **Parent re-renders** — if parent re-renders, all children re-render too (by default)
3. **Context change** — if a consumed context value changes

**What does NOT trigger a re-render:**
- Changing a regular variable (`let x = 5; x = 10;` — React doesn't know about this)
- Mutating state directly (`state.push(item)` — React can't detect mutations)
- Changing a ref (`ref.current = newValue` — intentionally no re-render)

---

## 1.5 Babel and the Build Process

### Why Do We Need a Build Step?

Browsers don't understand JSX. The code you write:

```jsx
function App() {
  return <div className="app"><h1>Hello</h1></div>;
}
```

Must be transformed into valid JavaScript before the browser can run it:

```javascript
function App() {
  return React.createElement('div', { className: 'app' },
    React.createElement('h1', null, 'Hello')
  );
}
```

### The Build Pipeline

```
Your Code (JSX + modern JS)
        ↓
    Babel (transpiler)
    - Converts JSX → createElement calls
    - Converts modern JS → older JS for compatibility
        ↓
    Bundler (Vite / Webpack)
    - Combines all files into bundles
    - Handles imports/exports
    - Optimizes code (minification, tree-shaking)
        ↓
    Output (browser-ready JS, CSS, HTML)
```

### Vite vs Webpack

| Feature | Vite | Webpack |
|---------|------|---------|
| Dev server startup | Instant (uses native ES modules) | Slow (bundles everything first) |
| Hot Module Replacement | Lightning fast | Slower |
| Build for production | Uses Rollup | Uses Webpack |
| Configuration | Minimal | Verbose |
| Modern projects | ✅ Recommended | Legacy projects |

**Why Vite is faster:** Instead of bundling your entire app before serving it (Webpack), Vite serves your source files directly using browser-native ES modules. It only transforms files when the browser requests them.

---

## 1.6 React.createElement — Under the Hood

Every JSX element becomes a `React.createElement` call. Understanding this is key:

```javascript
React.createElement(
  type,       // 'div', 'span', MyComponent, etc.
  props,      // { className: 'foo', onClick: handler } or null
  ...children // child elements, strings, numbers
);
```

It returns a **React Element** — a plain JavaScript object:

```javascript
// <div className="greeting"><h1>Hello</h1></div>
// becomes this object:
{
  $$typeof: Symbol.for('react.element'), // Security: prevents JSON injection
  type: 'div',
  props: {
    className: 'greeting',
    children: {
      $$typeof: Symbol.for('react.element'),
      type: 'h1',
      props: {
        children: 'Hello'
      }
    }
  },
  key: null,
  ref: null
}
```

**The `$$typeof` symbol is a security feature.** Since `Symbol` cannot be serialized to JSON, a malicious server cannot inject fake React elements through a JSON response.

---

## 1.7 Strict Mode

```jsx
// In main.jsx / index.jsx
createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

**What Strict Mode does (development only — zero effect in production):**

1. **Double-invokes** component functions, effects, and reducers to catch impure rendering
2. **Warns about deprecated** lifecycle methods and APIs
3. **Checks for unexpected side effects**

**Why double-invocation?** React calls your component function twice to verify it produces the same result both times. If it doesn't, your component has a **side effect** during rendering, which is a bug.

```jsx
// ❌ This would be caught by Strict Mode
let callCount = 0;
function Bad() {
  callCount++; // Side effect during render!
  return <p>{callCount}</p>; // Returns different values on each call
}

// ✅ Pure component — same input always gives same output
function Good({ name }) {
  return <p>Hello, {name}</p>;
}
```

---

## 1.8 Key Concepts Summary

| Concept | One-Line Explanation |
|---------|---------------------|
| **React** | A library that lets you describe UI as a function of state |
| **Virtual DOM** | A JavaScript copy of the DOM used for fast diffing |
| **JSX** | Syntax sugar that compiles to `React.createElement()` calls |
| **Reconciliation** | The process of diffing old and new Virtual DOM trees |
| **Declarative** | You describe WHAT the UI looks like, not HOW to update it |
| **Component** | A function that takes props and returns JSX |
| **Element** | A plain object describing what to render (returned by createElement) |
| **Strict Mode** | Development tool that double-renders to catch bugs |

---

> **Next:** [02 — Components & Props](./02_COMPONENTS_AND_PROPS.md) — How to structure your UI into reusable pieces.
