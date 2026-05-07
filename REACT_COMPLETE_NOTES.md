# ðŸ“˜ Complete React.js Notes â€” Basic â†’ Advanced â†’ Interview Level

> **Author:** Self-study reference  
> **Goal:** Deep understanding of *why* and *how* React works â€” not just syntax.  
> **Philosophy:** After reading these notes, you should never need another source.

---

## ðŸ“‚ File Index

| #  | File | Topics Covered |
|----|------|---------------|
| 01 | [Fundamentals](./01_FUNDAMENTALS.md) | What is React, Virtual DOM, JSX deep dive, Babel, Reconciliation |
| 02 | [Components & Props](./02_COMPONENTS_AND_PROPS.md) | Functional vs Class, Props drilling, children, composition, pure components |
| 03 | [State & Events](./03_STATE_AND_EVENTS.md) | useState internals, batching, synthetic events, controlled vs uncontrolled |
| 04 | [Hooks Deep Dive](./04_HOOKS_DEEP_DIVE.md) | All built-in hooks with WHY they exist, rules of hooks, custom hooks |
| 05 | [Lifecycle & Effects](./05_LIFECYCLE_AND_EFFECTS.md) | useEffect vs useLayoutEffect, cleanup, dependency arrays, class lifecycles |
| 06 | [Advanced Patterns](./06_ADVANCED_PATTERNS.md) | HOC, Render Props, Compound Components, Context, Portals, Error Boundaries |
| 07 | [Performance](./07_PERFORMANCE.md) | memo, useMemo, useCallback, code splitting, lazy loading, profiling |
| 08 | [React Internals](./08_REACT_INTERNALS.md) | Fiber architecture, reconciliation algorithm, concurrent mode, Suspense |
| 09 | [React Router & State Management](./09_ROUTER_AND_STATE.md) | React Router v6, useReducer patterns, Context vs Redux, Zustand |
| 10 | [Interview Questions & Patterns](./10_INTERVIEW.md) | Top 80+ questions with deep explanations, coding patterns, tricky scenarios |

---

> **How to use:** Start from 01 and go sequentially. Each file builds on the previous one.  
> Every concept includes: **WHAT** â†’ **WHY it exists** â†’ **HOW it works internally** â†’ **WHEN to use** â†’ **Common mistakes**
# 01 â€” React Fundamentals (The Foundation of Everything)

---

## 1.1 What is React â€” Really?

React is a **JavaScript library** for building **user interfaces**. But what does that actually mean?

### The Core Problem React Solves

Before React, developers built UIs by **directly manipulating the DOM** (Document Object Model):

```javascript
// Vanilla JS approach â€” manual DOM manipulation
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
- You forget to update something â†’ **bugs**
- No clear structure â†’ **unmaintainable**

### React's Big Idea: Declarative UI

React flips the model. Instead of telling the browser *how* to update the DOM step-by-step (imperative), you **describe what the UI should look like** for any given state (declarative):

```jsx
// React approach â€” declarative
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

## 1.2 The Virtual DOM â€” Why React is Fast

### What is the DOM?

The DOM is the browser's internal representation of your HTML. It's a tree of objects:

```
document
  â””â”€â”€ html
       â”œâ”€â”€ head
       â”‚    â””â”€â”€ title
       â””â”€â”€ body
            â”œâ”€â”€ div#app
            â”‚    â”œâ”€â”€ h1
            â”‚    â””â”€â”€ p
            â””â”€â”€ footer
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
            â†“
Step 2: React calls your component function again
            â†“
Step 3: React creates a NEW Virtual DOM tree from the return value
            â†“
Step 4: React COMPARES (diffs) the new tree with the old tree
            â†“
Step 5: React calculates the MINIMUM set of real DOM changes needed
            â†“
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

React's diffing is smart enough to say: "Only this one `<p>` tag's text changed â€” update just that."

---

## 1.3 JSX â€” Deep Dive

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
// âŒ This would conflict with JavaScript's class keyword
<div class="container">

// âœ… React uses className
<div className="container">
```

### JSX Expressions â€” The Curly Braces `{}`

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
// âœ… Expression â€” produces a value
{isLoggedIn ? 'Yes' : 'No'}

// âŒ Statement â€” does NOT produce a value
{if (isLoggedIn) { return 'Yes' }}  // SYNTAX ERROR!

// âŒ Statement
{for (let i = 0; i < 5; i++) { ... }}  // SYNTAX ERROR!
```

**Why?** Because JSX compiles to function arguments. You can't put an `if` statement inside a function argument:
```javascript
// This makes no sense in JavaScript:
React.createElement('p', null, if (x) { 'hello' })
```

### JSX Must Return ONE Root Element

```jsx
// âŒ Error â€” two root elements
return (
  <h1>Title</h1>
  <p>Content</p>
);

// âœ… Wrap in a single parent
return (
  <div>
    <h1>Title</h1>
    <p>Content</p>
  </div>
);

// âœ… Or use a Fragment to avoid extra DOM nodes
return (
  <>
    <h1>Title</h1>
    <p>Content</p>
  </>
);
```

**Why?** Because your component returns the result of `React.createElement()`, which creates ONE node. You can't return two things from a function without wrapping them.

```javascript
// This is what JSX compiles to â€” ONE createElement call:
return React.createElement('div', null,
  React.createElement('h1', null, 'Title'),
  React.createElement('p', null, 'Content')
);
```

### React Fragment `<>...</>` vs `<React.Fragment>`

```jsx
// Short syntax â€” no extra DOM node, but can't pass keys
<>
  <li>Item 1</li>
  <li>Item 2</li>
</>

// Full syntax â€” can pass a key (needed in lists)
<React.Fragment key={item.id}>
  <dt>{item.term}</dt>
  <dd>{item.definition}</dd>
</React.Fragment>
```

### JSX is Type-Safe

JSX prevents **XSS (Cross-Site Scripting)** attacks by default:

```jsx
const userInput = '<script>alert("hacked!")</script>';

// React automatically ESCAPES this â€” it renders as plain text, not as a script
<p>{userInput}</p>
// Renders: <script>alert("hacked!")</script>  (visible text, not executed)
```

**Why?** React converts everything inside `{}` to a string before inserting it into the DOM. It never uses `innerHTML`.

If you genuinely need to render raw HTML (dangerous!):
```jsx
<div dangerouslySetInnerHTML={{ __html: trustedHtml }} />
```

---

## 1.4 How React Renders â€” The Full Picture

### Initial Render

```
1. ReactDOM.createRoot(document.getElementById('root'))
   â†’ React takes control of the #root div

2. root.render(<App />)
   â†’ React calls the App function
   â†’ App returns JSX
   â†’ JSX is compiled to React.createElement() calls
   â†’ These create Virtual DOM nodes
   â†’ React converts Virtual DOM to real DOM nodes
   â†’ React inserts them into #root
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

1. **State change** â€” `setState()` or `useState` setter
2. **Parent re-renders** â€” if parent re-renders, all children re-render too (by default)
3. **Context change** â€” if a consumed context value changes

**What does NOT trigger a re-render:**
- Changing a regular variable (`let x = 5; x = 10;` â€” React doesn't know about this)
- Mutating state directly (`state.push(item)` â€” React can't detect mutations)
- Changing a ref (`ref.current = newValue` â€” intentionally no re-render)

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
        â†“
    Babel (transpiler)
    - Converts JSX â†’ createElement calls
    - Converts modern JS â†’ older JS for compatibility
        â†“
    Bundler (Vite / Webpack)
    - Combines all files into bundles
    - Handles imports/exports
    - Optimizes code (minification, tree-shaking)
        â†“
    Output (browser-ready JS, CSS, HTML)
```

### Vite vs Webpack

| Feature | Vite | Webpack |
|---------|------|---------|
| Dev server startup | Instant (uses native ES modules) | Slow (bundles everything first) |
| Hot Module Replacement | Lightning fast | Slower |
| Build for production | Uses Rollup | Uses Webpack |
| Configuration | Minimal | Verbose |
| Modern projects | âœ… Recommended | Legacy projects |

**Why Vite is faster:** Instead of bundling your entire app before serving it (Webpack), Vite serves your source files directly using browser-native ES modules. It only transforms files when the browser requests them.

---

## 1.6 React.createElement â€” Under the Hood

Every JSX element becomes a `React.createElement` call. Understanding this is key:

```javascript
React.createElement(
  type,       // 'div', 'span', MyComponent, etc.
  props,      // { className: 'foo', onClick: handler } or null
  ...children // child elements, strings, numbers
);
```

It returns a **React Element** â€” a plain JavaScript object:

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

**What Strict Mode does (development only â€” zero effect in production):**

1. **Double-invokes** component functions, effects, and reducers to catch impure rendering
2. **Warns about deprecated** lifecycle methods and APIs
3. **Checks for unexpected side effects**

**Why double-invocation?** React calls your component function twice to verify it produces the same result both times. If it doesn't, your component has a **side effect** during rendering, which is a bug.

```jsx
// âŒ This would be caught by Strict Mode
let callCount = 0;
function Bad() {
  callCount++; // Side effect during render!
  return <p>{callCount}</p>; // Returns different values on each call
}

// âœ… Pure component â€” same input always gives same output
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

> **Next:** [02 â€” Components & Props](./02_COMPONENTS_AND_PROPS.md) â€” How to structure your UI into reusable pieces.
# 02 â€” Components & Props (Building Blocks of React)

---

## 2.1 What is a Component?

A component is a **JavaScript function that returns JSX**. That's it. It's a function that describes a piece of UI.

```jsx
// The simplest possible component
function Greeting() {
  return <h1>Hello, World!</h1>;
}
```

**Why functions?** Because functions are the most natural way to express the idea: "given some input (props), produce some output (UI)." This is the mathematical concept of a **pure function**.

### Component vs Element â€” Critical Distinction

```jsx
// Component â€” a FUNCTION (a blueprint)
function Button({ label }) {
  return <button>{label}</button>;
}

// Element â€” an OBJECT (an instance, created by invoking the component in JSX)
const element = <Button label="Click me" />;

// Under the hood, element is:
{
  type: Button,           // Reference to the function
  props: { label: 'Click me' },
  $$typeof: Symbol.for('react.element')
}
```

**A component is a factory. An element is the product.**

---

## 2.2 Functional Components vs Class Components

### Functional Components (Modern Standard)

```jsx
function UserCard({ name, email }) {
  return (
    <div className="card">
      <h2>{name}</h2>
      <p>{email}</p>
    </div>
  );
}

// Arrow function variant (identical behavior)
const UserCard = ({ name, email }) => (
  <div className="card">
    <h2>{name}</h2>
    <p>{email}</p>
  </div>
);
```

### Class Components (Legacy â€” But You'll See Them)

```jsx
class UserCard extends React.Component {
  render() {
    return (
      <div className="card">
        <h2>{this.props.name}</h2>
        <p>{this.props.email}</p>
      </div>
    );
  }
}
```

### Why Functional Components Won

| Issue with Classes | How Functions Solve It |
|---|---|
| `this` binding confusion | No `this` at all |
| Lifecycle methods split related logic | Hooks group related logic together |
| Hard to reuse stateful logic (HOC/render props needed) | Custom hooks make reuse trivial |
| Harder to optimize (classes don't minify well) | Functions minify better |
| `this.state`, `this.setState` â€” verbose | `const [x, setX] = useState()` â€” clean |

**The `this` problem in detail:**

```jsx
class Timer extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
    // Without this bind, handleClick's `this` is undefined!
    this.handleClick = this.handleClick.bind(this);
  }

  handleClick() {
    // If you forget to bind, `this` is undefined here
    this.setState({ count: this.state.count + 1 });
  }

  render() {
    return <button onClick={this.handleClick}>{this.state.count}</button>;
  }
}
```

In functional components, there's no `this` to worry about:

```jsx
function Timer() {
  const [count, setCount] = useState(0);
  const handleClick = () => setCount(count + 1);
  return <button onClick={handleClick}>{count}</button>;
}
```

---

## 2.3 Props â€” Deep Understanding

### What Are Props?

Props (properties) are **arguments passed to a component function**. They're how parent components communicate with child components.

```jsx
// Parent passes props
<UserCard name="Rahul" age={25} isAdmin={true} />

// Child receives props as an object
function UserCard(props) {
  // props = { name: "Rahul", age: 25, isAdmin: true }
  return <p>{props.name} is {props.age} years old</p>;
}

// Destructured (cleaner â€” preferred)
function UserCard({ name, age, isAdmin }) {
  return <p>{name} is {age} years old</p>;
}
```

### Props Are READ-ONLY (Immutable)

```jsx
function Broken({ name }) {
  name = "Hacked"; // âŒ NEVER do this! React won't know about the change
  return <p>{name}</p>;
}
```

**Why immutable?** Because React relies on **reference comparison** to know if something changed. If you mutate props, the reference stays the same, and React thinks nothing changed. Also, the parent owns the data â€” the child shouldn't modify it.

### Default Props

```jsx
// Method 1: Default parameters (recommended)
function Button({ label = "Click Me", size = "medium" }) {
  return <button className={`btn btn-${size}`}>{label}</button>;
}

// Method 2: defaultProps (legacy, still works)
Button.defaultProps = {
  label: "Click Me",
  size: "medium"
};
```

### The `children` Prop â€” Composition

`children` is a special prop that contains whatever you put **between** the opening and closing tags:

```jsx
// Parent
<Card>
  <h2>Title</h2>
  <p>Content goes here</p>
</Card>

// Card component
function Card({ children }) {
  return <div className="card">{children}</div>;
  // children = [<h2>Title</h2>, <p>Content goes here</p>]
}
```

**Why `children` matters:** It enables **composition** â€” the ability to wrap components around other components without knowing their content ahead of time. This is React's alternative to template inheritance (like in Angular or Vue slots).

```jsx
// A reusable layout component
function Modal({ title, children }) {
  return (
    <div className="modal-overlay">
      <div className="modal">
        <h2>{title}</h2>
        <div className="modal-body">{children}</div>
      </div>
    </div>
  );
}

// Usage â€” any content can go inside
<Modal title="Delete Account">
  <p>Are you sure? This action cannot be undone.</p>
  <button>Yes, delete</button>
  <button>Cancel</button>
</Modal>
```

### Passing Functions as Props (Lifting State Up)

```jsx
function Parent() {
  const [items, setItems] = useState([]);

  const addItem = (newItem) => {
    setItems([...items, newItem]);
  };

  return <AddItemForm onAdd={addItem} />;
}

function AddItemForm({ onAdd }) {
  const [text, setText] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    onAdd(text);   // Call parent's function
    setText('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <button type="submit">Add</button>
    </form>
  );
}
```

**Why this pattern?** Data flows DOWN via props. Events flow UP via callback functions. This is called **"lifting state up"** â€” the state lives in the nearest common ancestor that needs it.

### Spread Props

```jsx
// When you want to pass all props to a child element
function CustomInput(props) {
  // Spreads ALL props onto the input: value, onChange, placeholder, etc.
  return <input className="custom-input" {...props} />;
}

// Usage
<CustomInput 
  value={search} 
  onChange={handleChange} 
  placeholder="Search..." 
  autoFocus 
/>
```

### Props Destructuring with Rest

```jsx
function Button({ label, variant, ...rest }) {
  // rest contains everything EXCEPT label and variant
  // e.g., onClick, disabled, className, etc.
  return (
    <button className={`btn btn-${variant}`} {...rest}>
      {label}
    </button>
  );
}
```

---

## 2.4 Props Drilling Problem

When data needs to pass through many layers of components that don't use it:

```
App (has user data)
  â””â”€â”€ Layout (passes user down â€” doesn't use it)
       â””â”€â”€ Sidebar (passes user down â€” doesn't use it)
            â””â”€â”€ UserMenu (passes user down â€” doesn't use it)
                 â””â”€â”€ Avatar (finally USES user data!)
```

```jsx
// Every intermediate component must accept and forward the prop
function Layout({ user }) {
  return <Sidebar user={user} />;  // Layout doesn't need user!
}

function Sidebar({ user }) {
  return <UserMenu user={user} />;  // Sidebar doesn't need user!
}
```

**Solutions:**
1. **Context API** (built-in) â€” covered in Chapter 06
2. **Component composition** â€” restructure to avoid drilling
3. **State management library** (Redux, Zustand) â€” covered in Chapter 09

### Composition Solution to Prop Drilling

```jsx
// Instead of drilling, pass the component itself
function App() {
  const user = useUser();
  
  return (
    <Layout>
      <Sidebar>
        <UserMenu>
          <Avatar user={user} />  {/* Avatar gets user directly */}
        </UserMenu>
      </Sidebar>
    </Layout>
  );
}

// Layout, Sidebar, UserMenu just render {children} â€” no prop drilling!
function Layout({ children }) {
  return <div className="layout">{children}</div>;
}
```

---

## 2.5 Component Composition Patterns

### Specialization Pattern

```jsx
// Generic component
function Dialog({ title, message, children }) {
  return (
    <div className="dialog">
      <h2>{title}</h2>
      <p>{message}</p>
      {children}
    </div>
  );
}

// Specialized versions
function WelcomeDialog() {
  return (
    <Dialog title="Welcome!" message="Thank you for visiting!">
      <button>Get Started</button>
    </Dialog>
  );
}

function DeleteConfirmDialog({ onConfirm }) {
  return (
    <Dialog title="Are you sure?" message="This cannot be undone.">
      <button onClick={onConfirm}>Delete</button>
      <button>Cancel</button>
    </Dialog>
  );
}
```

### Slot Pattern (Named Children)

```jsx
function PageLayout({ header, sidebar, content, footer }) {
  return (
    <div className="page">
      <header>{header}</header>
      <aside>{sidebar}</aside>
      <main>{content}</main>
      <footer>{footer}</footer>
    </div>
  );
}

// Usage
<PageLayout
  header={<NavBar />}
  sidebar={<SideMenu />}
  content={<ArticleList />}
  footer={<Copyright />}
/>
```

---

## 2.6 Conditional Rendering

### Method 1: Ternary Operator (inline)

```jsx
function Greeting({ isLoggedIn }) {
  return (
    <div>
      {isLoggedIn ? <UserDashboard /> : <LoginForm />}
    </div>
  );
}
```

### Method 2: Logical AND `&&` (show or hide)

```jsx
function Notification({ message, showIcon }) {
  return (
    <div className="notification">
      {showIcon && <Icon />}   {/* Show Icon only if showIcon is true */}
      <p>{message}</p>
    </div>
  );
}
```

**âš ï¸ Gotcha with `&&`:**

```jsx
// âŒ BUG: If count is 0, it renders "0" on screen!
{count && <p>You have {count} items</p>}
// Because 0 is falsy, but React renders the number 0 (not false/null/undefined)

// âœ… Fix: explicitly compare
{count > 0 && <p>You have {count} items</p>}
```

**Why?** `&&` returns the first falsy value. `0 && <p>...</p>` returns `0`. React renders `0` as text. But `false && <p>...</p>` returns `false`, which React ignores.

### Method 3: Early Return

```jsx
function ProtectedContent({ user }) {
  if (!user) {
    return <p>Please log in to view this content.</p>;
  }

  return (
    <div>
      <h1>Welcome, {user.name}</h1>
      <SecretContent />
    </div>
  );
}
```

---

## 2.7 Lists and Keys â€” Why Keys Are Critical

### Rendering Lists

```jsx
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>
          {todo.text}
        </li>
      ))}
    </ul>
  );
}
```

### Why Keys Exist

Keys help React identify which items have **changed, been added, or removed** during re-renders.

**Without keys (or with index keys), React uses position-based comparison:**

```
Old list:        New list (item B removed):
[0] Item A       [0] Item A
[1] Item B       [1] Item C    â† React thinks B changed to C
[2] Item C       [2] (gone)    â† React thinks C was removed
```

React ends up updating Item B's content to C and removing what it thinks is C. This is **wrong** and causes bugs (wrong state attached to wrong elements).

**With unique keys:**

```
Old list:        New list (item B removed):
[A] Item A       [A] Item A    â† Same key, no change
[B] Item B       [C] Item C    â† Same key, no change
[C] Item C       [B] (gone)    â† Key B is missing, React removes it
```

React correctly identifies that Item B was removed. Items A and C are untouched.

### What Makes a Good Key?

```jsx
// âœ… Unique, stable ID from your data
<li key={user.id}>{user.name}</li>

// âœ… Unique string
<li key={`user-${user.email}`}>{user.name}</li>

// âŒ Array index â€” ONLY safe for static lists that never reorder
<li key={index}>{item.name}</li>

// âŒ Random value â€” creates a NEW key every render, destroying all state
<li key={Math.random()}>{item.name}</li>
```

**When index keys cause bugs:**
- Items can be reordered, added, or removed
- Items have their own state (inputs, checkboxes)
- Index keys cause React to mix up which state belongs to which element

---

## 2.8 Pure Components

A component is **pure** if it returns the same output for the same props, with no side effects:

```jsx
// âœ… Pure â€” same props = same output, every time
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}

// âŒ Impure â€” reads external mutable variable
let renderCount = 0;
function Counter() {
  renderCount++; // Side effect! Changes external state during render
  return <p>Rendered {renderCount} times</p>;
}

// âŒ Impure â€” modifies input (props)
function ItemList({ items }) {
  items.sort(); // MUTATES the original array! This is the parent's data!
  return <ul>{items.map(i => <li key={i}>{i}</li>)}</ul>;
}

// âœ… Fixed â€” create a new sorted array
function ItemList({ items }) {
  const sorted = [...items].sort(); // New array, original untouched
  return <ul>{sorted.map(i => <li key={i}>{i}</li>)}</ul>;
}
```

**Why purity matters:**
- React may call your component function multiple times (Strict Mode, future concurrent features)
- If your component is impure, it'll produce different results each time â†’ bugs
- Pure components are predictable, testable, and cacheable

---

> **Next:** [03 â€” State & Events](./03_STATE_AND_EVENTS.md) â€” Making components interactive with state management.
# 03 â€” State & Events (Making Things Interactive)

---

## 3.1 What is State?

State is **data that changes over time** and, when it changes, the component should **re-render** to reflect the new data.

**Props vs State â€” The Critical Difference:**

| | Props | State |
|---|---|---|
| **Who controls it?** | Parent component | The component itself |
| **Can the component change it?** | âŒ No (read-only) | âœ… Yes (via setter) |
| **Purpose** | Configure a component from outside | Track changing data inside |
| **Triggers re-render?** | Yes (when parent passes new props) | Yes (when setter is called) |

**Mental model:** Props are like function arguments. State is like local variables that persist between function calls.

---

## 3.2 useState â€” Deep Dive

### Basic Usage

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  //      â†‘        â†‘              â†‘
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
    { state: 0 },        // First useState call â†’ count
    { state: '' },       // Second useState call â†’ name
    { state: false },    // Third useState call â†’ isOpen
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

**Why?** `count` is a **closure variable**. It captured the value `0` when the component rendered. Calling `setCount` doesn't change the variable â€” it tells React to **schedule a re-render** with the new value. The new value won't be available until the next render.

### Functional Updates â€” The Solution

```jsx
const handleClick = () => {
  setCount(prev => prev + 1);  // prev = 0 â†’ result = 1
  setCount(prev => prev + 1);  // prev = 1 â†’ result = 2
  setCount(prev => prev + 1);  // prev = 2 â†’ result = 3
  // Final count: 3 âœ…
};
```

**Why this works:** When you pass a function to `setCount`, React **queues** the updates. Each function receives the **latest pending value**, not the stale closure value.

```
Queue: [prev => prev + 1, prev => prev + 1, prev => prev + 1]
Process: 0 â†’ 1 â†’ 2 â†’ 3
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

**React 18+ batches ALL updates automatically** â€” in event handlers, timeouts, promises, and native events. (React 17 only batched inside React event handlers.)

### Lazy Initialization

```jsx
// âŒ This runs the expensive function on EVERY render
const [data, setData] = useState(expensiveComputation());

// âœ… This runs the expensive function only on the FIRST render
const [data, setData] = useState(() => expensiveComputation());
```

**Why?** When you pass a value, it's evaluated before being passed. When you pass a function, React only calls it during the first render and ignores it on subsequent renders.

---

## 3.3 State with Objects and Arrays

### Updating Objects â€” Always Create a New Object

```jsx
const [user, setUser] = useState({ name: 'Rahul', age: 25, city: 'Delhi' });

// âŒ WRONG â€” mutating the existing object
const handleChange = () => {
  user.name = 'Amit';  // Mutation!
  setUser(user);       // Same reference â†’ React thinks nothing changed!
};

// âœ… CORRECT â€” create a new object with the spread operator
const handleChange = () => {
  setUser({ ...user, name: 'Amit' });
  // Creates: { name: 'Amit', age: 25, city: 'Delhi' }
};
```

**Why?** React uses `Object.is()` (reference comparison) to check if state changed:
```javascript
const oldState = { name: 'Rahul' };
oldState.name = 'Amit';
Object.is(oldState, oldState);  // true â€” same reference! React skips re-render!

const newState = { ...oldState, name: 'Amit' };
Object.is(oldState, newState);  // false â€” different reference! React re-renders!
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

// âŒ WRONG â€” only copies the top level, address is still the same reference
setProfile({ ...profile, address: { city: 'Mumbai' } });
// This LOSES the pin code!

// âœ… CORRECT â€” spread at each level of nesting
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

## 3.4 Events in React â€” Synthetic Events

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
1. **Cross-browser consistency** â€” events work the same in all browsers
2. **Performance** â€” React uses event delegation (one listener on root, not one per element)
3. **Pooling** (React 16) â€” events were recycled for performance (removed in React 17+)

### Event Naming Convention

```jsx
// HTML (lowercase)
<button onclick="handleClick()">

// React (camelCase, function reference not string)
<button onClick={handleClick}>
```

### Passing Arguments to Event Handlers

```jsx
// âŒ WRONG â€” calls the function immediately during render!
<button onClick={deleteItem(id)}>Delete</button>

// âœ… Wrap in arrow function
<button onClick={() => deleteItem(id)}>Delete</button>

// âœ… Or use a handler that returns a function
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
| Form validation on every keystroke | âœ… | âŒ |
| Conditionally disabling submit | âœ… | âŒ |
| Enforcing input format (e.g., phone number) | âœ… | âŒ |
| Simple form, just need value on submit | Overkill | âœ… |
| File input (`<input type="file">`) | âŒ Can't set | âœ… Always uncontrolled |
| Integration with non-React code | âŒ | âœ… |

---

## 3.6 Forms â€” Complete Patterns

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

## 3.7 useState vs useReducer â€” When to Choose

```
useState â†’ Simple, independent state values
useReducer â†’ Complex state with multiple sub-values or related transitions
```

Quick comparison (useReducer details in Chapter 04):

```jsx
// useState â€” good for simple state
const [count, setCount] = useState(0);
const [name, setName] = useState('');

// useReducer â€” good when state transitions are complex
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

> **Next:** [04 â€” Hooks Deep Dive](./04_HOOKS_DEEP_DIVE.md) â€” Every hook explained with WHY it exists.
# 04 â€” Hooks Deep Dive (The Heart of Modern React)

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
// cleanup is in componentWillUnmount â€” logic is scattered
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

## 4.2 Rules of Hooks â€” And WHY These Rules Exist

### Rule 1: Only Call Hooks at the Top Level

```jsx
// âŒ NEVER inside conditions
if (isLoggedIn) {
  const [name, setName] = useState(''); // BREAKS!
}

// âŒ NEVER inside loops
for (let i = 0; i < 5; i++) {
  useEffect(() => {}); // BREAKS!
}

// âŒ NEVER inside nested functions
function handleClick() {
  const [x, setX] = useState(0); // BREAKS!
}

// âœ… ALWAYS at the top level of the component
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
Hook 0 â†’ useState   Hook 0 â†’ useState   âœ… Match
Hook 1 â†’ useState   Hook 1 â†’ useEffect  âŒ MISMATCH! Everything shifts!
Hook 2 â†’ useEffect  Hook 2 â†’ ???
```

### Rule 2: Only Call Hooks from React Functions

```jsx
// âœ… In a React component
function MyComponent() {
  const [x, setX] = useState(0);
}

// âœ… In a custom hook
function useCounter() {
  const [count, setCount] = useState(0);
  return { count, increment: () => setCount(c => c + 1) };
}

// âŒ In a regular function
function calculateTotal() {
  const [x, setX] = useState(0);  // Not a component or hook!
}
```

---

## 4.3 useReducer â€” Complex State Logic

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

// 2. Define a reducer â€” a PURE function that takes state + action â†’ new state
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

## 4.4 useContext â€” Avoiding Prop Drilling

### The Problem (Recap)

```
App â†’ Layout â†’ Sidebar â†’ UserMenu â†’ Avatar
  â†“       â†“         â†“          â†“         â†“
 user    user      user       user      user   â† Passed through 4 levels!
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

// 5. CONSUME anywhere â€” no prop drilling!
function Avatar() {
  const { user } = useAuth();  // Directly access user, skipping all intermediate components
  return <img src={user?.avatar} alt={user?.name} />;
}
```

### Context Gotcha â€” Re-renders

**Every component that consumes a context re-renders when the context value changes.** Even if it only uses part of the value.

```jsx
// âŒ Problem: changing theme re-renders components that only use user
<AppContext.Provider value={{ user, theme, settings }}>

// âœ… Solution: split into separate contexts
<UserContext.Provider value={user}>
  <ThemeContext.Provider value={theme}>
    <SettingsContext.Provider value={settings}>
```

---

## 4.5 useRef â€” The Escape Hatch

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

### Ref vs State â€” When to Use Which

| | useRef | useState |
|---|---|---|
| Triggers re-render on change? | âŒ No | âœ… Yes |
| Value persists across renders? | âœ… Yes | âœ… Yes |
| Can hold any value? | âœ… Yes | âœ… Yes |
| When to use | DOM access, timers, previous values | Data that affects the UI |

---

## 4.6 useMemo â€” Memoizing Expensive Computations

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
// âŒ Don't memoize cheap operations â€” the overhead of useMemo isn't worth it
const fullName = useMemo(() => `${first} ${last}`, [first, last]);

// âœ… Just compute it directly
const fullName = `${first} ${last}`;
```

**Rule:** Only use `useMemo` when you can **measure** a performance problem. Premature optimization makes code harder to read.

---

## 4.7 useCallback â€” Memoizing Functions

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
  }, []);  // No dependencies â†’ function never changes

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

## 4.8 Custom Hooks â€” Reusing Logic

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

// Usage â€” drop-in replacement for useState that persists!
function Settings() {
  const [theme, setTheme] = useLocalStorage('theme', 'dark');
  const [fontSize, setFontSize] = useLocalStorage('fontSize', 16);
  // ...
}
```

### Common Custom Hooks You Should Know

```jsx
// useDebounce â€” delay updates until user stops typing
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
// useToggle â€” boolean state with toggle function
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
// useFetch â€” data fetching with loading/error states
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

1. **No wrapper hell** â€” unlike HOCs, no extra components in the tree
2. **Full access to hooks** â€” can use state, effects, context, refs
3. **Composable** â€” custom hooks can call other custom hooks
4. **Testable** â€” they're just functions, easy to unit test

---

> **Next:** [05 â€” Lifecycle & Effects](./05_LIFECYCLE_AND_EFFECTS.md) â€” The complete guide to useEffect.
# 05 â€” Lifecycle & Effects (Side Effects in React)

---

## 5.1 What is a Side Effect?

A **pure** component function does ONE thing: takes props/state â†’ returns JSX. Anything else is a **side effect**.

**Common side effects:**
- Fetching data from an API
- Setting up a subscription (WebSocket, event listener)
- Manually changing the DOM (`document.title`)
- Setting timers (`setTimeout`, `setInterval`)
- Reading from localStorage
- Logging

**Why can't we do side effects directly in the component body?**

```jsx
// âŒ WRONG â€” side effect during render
function UserProfile({ userId }) {
  // This runs on EVERY render, including re-renders from unrelated state changes
  // It also runs DURING rendering, before React has finished updating the DOM
  fetch(`/api/users/${userId}`)
    .then(res => res.json())
    .then(data => setUser(data));  // This causes ANOTHER render â†’ infinite loop!

  return <div>...</div>;
}
```

---

## 5.2 useEffect â€” The Complete Mental Model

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
3. Browser paints the screen â† User sees the update
4. React runs useEffect â† Effect runs AFTER paint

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

## 5.3 The Dependency Array â€” Most Misunderstood Feature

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
  â†’ Effect runs: subscribe("general")

Render 2 (roomId = "random"):
  â†’ Cleanup runs: unsubscribe("general")   â† Cleans up previous
  â†’ Effect runs: subscribe("random")       â† Sets up new

Render 3 (roomId = "random"):  â† Same roomId, no change
  â†’ Nothing happens! Effect doesn't re-run.
```

### Common Dependency Array Mistakes

#### Mistake 1: Missing Dependencies

```jsx
// âŒ Bug: effect uses count but doesn't list it as dependency
useEffect(() => {
  const id = setInterval(() => {
    setCount(count + 1);  // Uses stale count! Always adds 1 to the initial value
  }, 1000);
  return () => clearInterval(id);
}, []);  // Empty deps = effect never re-runs

// âœ… Fix 1: add count to deps (but effect re-runs every second)
useEffect(() => {
  const id = setInterval(() => {
    setCount(count + 1);
  }, 1000);
  return () => clearInterval(id);
}, [count]);

// âœ… Fix 2: use functional update (no dependency needed)
useEffect(() => {
  const id = setInterval(() => {
    setCount(prev => prev + 1);  // Doesn't read count, so no dependency needed
  }, 1000);
  return () => clearInterval(id);
}, []);
```

#### Mistake 2: Object/Array Dependencies

```jsx
// âŒ Infinite loop! options is a new object every render
function Chat({ roomId }) {
  const options = { roomId, serverUrl: 'https://...' };  // New object every render!

  useEffect(() => {
    connect(options);
  }, [options]);  // options is always "different" (new reference) â†’ infinite loop
}

// âœ… Fix 1: move object creation inside the effect
useEffect(() => {
  const options = { roomId, serverUrl: 'https://...' };
  connect(options);
}, [roomId]);  // Depend on primitive values

// âœ… Fix 2: useMemo the object
const options = useMemo(() => ({ roomId, serverUrl: 'https://...' }), [roomId]);
useEffect(() => {
  connect(options);
}, [options]);
```

#### Mistake 3: Function Dependencies

```jsx
// âŒ Infinite loop! fetchData is recreated every render
function UserList() {
  const fetchData = () => fetch('/api/users');  // New function every render!

  useEffect(() => {
    fetchData();
  }, [fetchData]);  // Always "different" â†’ infinite loop
}

// âœ… Fix 1: move function inside the effect
useEffect(() => {
  const fetchData = () => fetch('/api/users');
  fetchData();
}, []);

// âœ… Fix 2: useCallback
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

## 5.5 useLayoutEffect â€” Before the Paint

### useEffect vs useLayoutEffect

```
useEffect:
  Render â†’ DOM update â†’ Browser PAINTS â†’ useEffect runs
  (User sees the intermediate state)

useLayoutEffect:
  Render â†’ DOM update â†’ useLayoutEffect runs â†’ Browser PAINTS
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

**If you used useEffect here,** the tooltip would first appear at (0,0), then jump to the correct position â€” a visible flicker. useLayoutEffect prevents this by running before the browser paints.

**Rule:** Use `useLayoutEffect` only when you need to **read layout from the DOM and synchronously re-render before the user sees the change.** In all other cases, use `useEffect`.

---

## 5.6 Class Component Lifecycles (Legacy Reference)

If you encounter class components, here's the mapping:

```
CLASS LIFECYCLE              â†’    HOOKS EQUIVALENT
â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
constructor()                â†’    useState(initialValue)
                                  or useState(() => computeInitial())

componentDidMount()          â†’    useEffect(() => { ... }, [])

componentDidUpdate()         â†’    useEffect(() => { ... })
                                  or useEffect(() => { ... }, [deps])

componentWillUnmount()       â†’    useEffect(() => { return () => cleanup }, [])

shouldComponentUpdate()      â†’    React.memo()

getDerivedStateFromProps()   â†’    Update state during render (rare)

componentDidCatch()          â†’    No hook equivalent
getSnapshotBeforeUpdate()   â†’    No hook equivalent (use useLayoutEffect)
```

### Full Class Lifecycle Order

```
MOUNTING:
  constructor() â†’ getDerivedStateFromProps() â†’ render() â†’ componentDidMount()

UPDATING:
  getDerivedStateFromProps() â†’ shouldComponentUpdate() â†’ render() 
  â†’ getSnapshotBeforeUpdate() â†’ componentDidUpdate()

UNMOUNTING:
  componentWillUnmount()

ERROR HANDLING:
  getDerivedStateFromProps() â†’ componentDidCatch()
```

---

## 5.7 Common useEffect Mistakes

### Mistake: Infinite Loop

```jsx
// âŒ Infinite loop â€” setData triggers re-render, which runs effect, which calls setData...
useEffect(() => {
  setData(transformData(rawData));  // Triggers re-render
});  // No deps = runs every render = INFINITE LOOP!

// âœ… Fix: add dependency array
useEffect(() => {
  setData(transformData(rawData));
}, [rawData]);  // Only runs when rawData changes
```

### Mistake: Forgetting Cleanup

```jsx
// âŒ Memory leak â€” listener accumulates on each re-render
useEffect(() => {
  window.addEventListener('scroll', handleScroll);
  // No cleanup! Each render adds ANOTHER listener!
}, []);

// âœ… Always clean up
useEffect(() => {
  window.addEventListener('scroll', handleScroll);
  return () => window.removeEventListener('scroll', handleScroll);
}, []);
```

### Mistake: Using async directly in useEffect

```jsx
// âŒ useEffect callback can't be async
useEffect(async () => {           // Returns a Promise, not a cleanup function!
  const data = await fetchData();
  setData(data);
}, []);

// âœ… Define async function inside and call it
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

> **Next:** [06 â€” Advanced Patterns](./06_ADVANCED_PATTERNS.md) â€” HOCs, Render Props, Portals, Error Boundaries.
# 06 â€” Advanced Patterns (Design Patterns in React)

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
// âŒ Bad
function withLog(Component) {
  Component.prototype.render = /* ... */; // Mutating!
}

// âœ… Good â€” create a new component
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
    //                â†‘ pass ALL original props through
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

// Usage â€” no wrapper component needed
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

// Usage â€” clean, readable API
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

### The Solution â€” Error Boundaries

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

  // Called after an error â€” good for logging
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

## 6.5 Portals â€” Rendering Outside the DOM Hierarchy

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
  
  // âŒ This doesn't work! ref goes to CustomInput, not the inner <input>
  return <CustomInput ref={inputRef} label="Name" />;
}
```

### The Solution â€” forwardRef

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

### useImperativeHandle â€” Controlling What Ref Exposes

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

> **Next:** [07 â€” Performance](./07_PERFORMANCE.md) â€” Making React apps fast.
# 07 â€” Performance (Making React Apps Fast)

---

## 7.1 Understanding Re-renders

### When Does a Component Re-render?

1. **Its state changes** (useState setter or useReducer dispatch)
2. **Its parent re-renders** (ALL children re-render by default)
3. **A consumed context value changes**

### The Cascade Problem

```
App (state changes here)
  â””â”€â”€ Header         â† re-renders (child of App)
  â””â”€â”€ Sidebar        â† re-renders (child of App)
       â””â”€â”€ NavItem   â† re-renders (child of Sidebar)
       â””â”€â”€ NavItem   â† re-renders (child of Sidebar)
  â””â”€â”€ MainContent    â† re-renders (child of App)
       â””â”€â”€ ArticleList â† re-renders (child of MainContent)
            â””â”€â”€ Article Ã— 100  â† ALL 100 re-render!
```

Even if only the Header needed to update, everything re-renders. Most of the time this is fine (React is fast), but for large lists or complex components, it matters.

---

## 7.2 React.memo â€” Preventing Unnecessary Re-renders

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

// If ALL props are the same â†’ skip re-render
// If ANY prop changed â†’ re-render
```

### The Gotcha â€” Object and Function Props

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  // âŒ New object every render â†’ memo is useless!
  const style = { color: 'red', fontSize: 16 };

  // âŒ New function every render â†’ memo is useless!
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
    // Now props have stable references â†’ memo works!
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

| âœ… Use memo when... | âŒ Don't use memo when... |
|---|---|
| Component renders often with same props | Component usually gets new props each time |
| Component's render is expensive | Component is simple (a few divs) |
| Component is a leaf node (no children) | Component has many children that change often |
| Component is in a large list | You haven't measured a performance problem |

---

## 7.3 Code Splitting with React.lazy and Suspense

### The Problem

By default, your entire React app is bundled into one JavaScript file. Users download ALL the code upfront, even for pages they never visit.

### The Solution â€” Lazy Loading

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
// 1. Open React DevTools â†’ Profiler tab
// 2. Click Record
// 3. Interact with your app
// 4. Stop recording
// 5. See which components rendered, why, and how long
```

### Quick Wins

```
1. Move state DOWN â€” keep state as close to where it's used as possible
   (fewer components re-render when state changes)

2. Lift content UP â€” pass children as props instead of rendering them inside
   (children don't re-render if their parent's state changes)

3. Use keys properly â€” unique, stable keys for lists

4. Avoid inline objects/functions in JSX â€” they create new references every render

5. Lazy load routes and heavy components

6. Use React.memo sparingly â€” only for genuinely expensive components
```

### Move State Down Example

```jsx
// âŒ Bad: state in App re-renders everything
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

// âœ… Good: state moved to ModalContainer, only it re-renders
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
// âŒ Bad: ScrollTracker re-renders ExpensiveChild on every scroll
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

// âœ… Good: ExpensiveChild passed as children, doesn't re-render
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

> **Next:** [08 â€” React Internals](./08_REACT_INTERNALS.md) â€” How React works under the hood.
# 08 â€” React Internals (How React Works Under the Hood)

---

## 8.1 The Reconciliation Algorithm

Reconciliation is the process of comparing two trees (old Virtual DOM vs new Virtual DOM) and determining the minimum set of changes to apply to the real DOM.

### The Naive Approach (Why React Doesn't Use It)

Comparing two arbitrary trees has O(nÂ³) complexity. For 1,000 elements, that's **1 billion** comparisons. Completely unusable.

### React's Heuristic Approach â€” O(n) Diffing

React makes two assumptions to reduce complexity to O(n):

**Assumption 1: Different element types produce entirely different trees**

```jsx
// Old                        New
<div>                         <span>
  <Counter />         â†’        <Counter />
</div>                        </span>

// React doesn't try to reuse Counter.
// It DESTROYS the entire old tree and BUILDS a new one from scratch.
// Counter's state is LOST.
```

**Assumption 2: Keys identify which children are the same across renders**

```jsx
// Without keys â€” React compares by position
// Old:           New (prepended item):
<ul>              <ul>
  <li>A</li>        <li>C</li>   â† React: "A changed to C"
  <li>B</li>        <li>A</li>   â† React: "B changed to A"
</ul>               <li>B</li>   â† React: "new item, insert B"
                  </ul>
// Result: React updates 2 items and inserts 1 = 3 DOM operations

// With keys â€” React matches by key
// Old:                    New:
<ul>                       <ul>
  <li key="a">A</li>        <li key="c">C</li>  â† New! Insert C
  <li key="b">B</li>        <li key="a">A</li>  â† Same key, move A
</ul>                        <li key="b">B</li>  â† Same key, move B
                           </ul>
// Result: React inserts 1 item and moves 2 = cheaper
```

### The Diffing Process Step by Step

```
1. Compare root elements
   - Same type? â†’ Update attributes, recurse into children
   - Different type? â†’ Destroy old tree, build new tree

2. Compare children (of same-type parent)
   - With keys: match old and new children by key
   - Without keys: compare by position (index)

3. For each matched pair:
   - Same type? â†’ Update (recurse)
   - Different type? â†’ Replace

4. Collect all DOM operations (insertions, deletions, updates)

5. Apply them to the real DOM in one batch
```

---

## 8.2 Fiber Architecture (React 16+)

### The Problem with the Old Architecture (Stack Reconciler)

Before React 16, reconciliation was **synchronous and recursive**:

```
Start diffing â†’ process component A â†’ process component B â†’ ... â†’ Done
               â†â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ Can't be interrupted! â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â†’
```

If diffing took 50ms, the main thread was blocked for 50ms. No user input, no animations â€” everything freezes. For complex apps, this caused visible jank.

### The Solution â€” Fiber

Fiber breaks rendering work into small **units of work** that can be:
- **Paused** (to let the browser handle user input)
- **Resumed** (pick up where you left off)
- **Aborted** (throw away work if something more urgent comes in)
- **Prioritized** (user interactions > data fetching > off-screen rendering)

### What is a Fiber (the data structure)?

Each React element gets a corresponding **Fiber node** â€” a JavaScript object that contains:

```javascript
{
  // Identity
  type: 'div',            // or MyComponent
  key: null,
  
  // Relationships (linked list, not tree â€” for efficient traversal)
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
â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
  - React walks the fiber tree
  - Calls component functions
  - Diffs old vs new
  - Marks fibers with effects (what DOM changes are needed)
  - This is all in-memory, no DOM changes yet
  - Can be paused and resumed!

PHASE 2: COMMIT (cannot be interrupted)
â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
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
        â”Œâ”€â”€Appâ”€â”€â”                         â”Œâ”€â”€Appâ”€â”€â”
        â”‚       â”‚                         â”‚       â”‚
     Header   Content                  Header   Content
                â”‚                                 â”‚
            ArticleList                       ArticleList
                                              (updated!)
```

When the WIP tree is complete, React swaps it with the current tree in one operation. This is called **double buffering** (same technique used in game rendering).

---

## 8.3 Concurrent Features (React 18+)

### What is Concurrent Rendering?

In concurrent mode, React can work on multiple versions of the UI at the same time and choose which one to show:

```
User types "a" â†’ React starts rendering search results for "a"
User types "b" â†’ React PAUSES "a" work, starts rendering for "ab"
                 (doesn't throw away "a" work, might reuse it)
```

### useTransition â€” Mark Updates as Non-Urgent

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

### useDeferredValue â€” Defer a Value

```jsx
function SearchResults({ query }) {
  // deferredQuery lags behind query â€” updates when React has time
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

**This is why hooks must be called in the same order every render** â€” React walks this linked list sequentially.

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
            â†“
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
â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”
1. Virtual DOM â†’ Plain JS objects representing UI
2. Reconciliation â†’ O(n) diffing with type + key heuristics
3. Fiber â†’ Linked list of work units, interruptible rendering
4. Two phases â†’ Render (interruptible) + Commit (synchronous)
5. Concurrent â†’ Multiple UI versions, priority-based scheduling
6. Hooks â†’ Linked list attached to fiber, order-dependent
7. Events â†’ Delegated to root, synthetic wrappers
```

---

> **Next:** [09 â€” React Router & State Management](./09_ROUTER_AND_STATE.md) â€” Navigation and global state.
# 09 â€” React Router & State Management

---

## 9.1 React Router v6 â€” Complete Guide

### Why Client-Side Routing?

Traditional websites: every navigation = full page reload from server.  
SPAs (Single Page Apps): JavaScript intercepts navigation, swaps content without reloading.

```
Traditional: click link â†’ browser requests new HTML â†’ full page reload
SPA:         click link â†’ JS catches it â†’ updates URL â†’ renders new component
```

### Setup

```bash
npm install react-router-dom
```

```jsx
import { BrowserRouter, Routes, Route, Link, NavLink } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
        <NavLink 
          to="/contact" 
          className={({ isActive }) => isActive ? 'active' : ''}
        >
          Contact
        </NavLink>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/contact" element={<Contact />} />
        <Route path="*" element={<NotFound />} />  {/* Catch-all 404 */}
      </Routes>
    </BrowserRouter>
  );
}
```

### Dynamic Routes (URL Parameters)

```jsx
// Route definition
<Route path="/users/:userId" element={<UserProfile />} />
<Route path="/posts/:postId/comments/:commentId" element={<Comment />} />

// Access parameters in component
import { useParams } from 'react-router-dom';

function UserProfile() {
  const { userId } = useParams();
  // URL: /users/123 â†’ userId = "123" (always a string!)
  
  return <h1>User #{userId}</h1>;
}
```

### Nested Routes

```jsx
function App() {
  return (
    <Routes>
      <Route path="/dashboard" element={<DashboardLayout />}>
        {/* These render inside DashboardLayout's <Outlet /> */}
        <Route index element={<DashboardHome />} />          {/* /dashboard */}
        <Route path="analytics" element={<Analytics />} />    {/* /dashboard/analytics */}
        <Route path="settings" element={<Settings />} />      {/* /dashboard/settings */}
      </Route>
    </Routes>
  );
}

import { Outlet } from 'react-router-dom';

function DashboardLayout() {
  return (
    <div className="dashboard">
      <Sidebar />
      <main>
        <Outlet />  {/* Child routes render here */}
      </main>
    </div>
  );
}
```

### Programmatic Navigation

```jsx
import { useNavigate } from 'react-router-dom';

function LoginForm() {
  const navigate = useNavigate();

  const handleLogin = async () => {
    await login(credentials);
    navigate('/dashboard');            // Go to dashboard
    navigate('/dashboard', { replace: true }); // Replace current history entry
    navigate(-1);                       // Go back
    navigate(-2);                       // Go back 2 pages
  };
}
```

### Protected Routes Pattern

```jsx
function ProtectedRoute({ children }) {
  const { user, loading } = useAuth();
  const location = useLocation();

  if (loading) return <Spinner />;

  if (!user) {
    // Redirect to login, but save where user was trying to go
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

### Search Params (Query Strings)

```jsx
import { useSearchParams } from 'react-router-dom';

function ProductList() {
  const [searchParams, setSearchParams] = useSearchParams();
  
  const category = searchParams.get('category');   // ?category=electronics
  const sort = searchParams.get('sort');           // ?sort=price
  const page = parseInt(searchParams.get('page') || '1');

  const updateFilters = (newCategory) => {
    setSearchParams({ category: newCategory, sort, page: '1' });
    // URL becomes: /products?category=books&sort=price&page=1
  };
}
```

### useLocation â€” Access Current Location

```jsx
import { useLocation } from 'react-router-dom';

function Analytics() {
  const location = useLocation();
  // location = {
  //   pathname: '/dashboard/analytics',
  //   search: '?period=monthly',
  //   hash: '#revenue',
  //   state: { from: '/login' },  // Passed via navigate or Link state
  //   key: 'abc123'
  // }

  // Track page views
  useEffect(() => {
    trackPageView(location.pathname);
  }, [location]);
}
```

---

## 9.2 State Management â€” The Big Picture

### When Do You Need Global State?

```
Local State (useState):
  - Form input values
  - Toggle states (modal open/close)
  - Component-specific UI state
  - Single component needs it

Lifted State (useState in parent):
  - 2-3 sibling components need shared data
  - Parent-child communication

Context (useContext):
  - Many components at different depths need the same data
  - Themes, auth, locale
  - Data changes infrequently

External State Library (Redux, Zustand):
  - Very complex state logic
  - Many actions/mutations
  - DevTools, middleware needs
  - Data changes frequently and is consumed widely
```

### Decision Tree

```
Does only ONE component use this data?
  YES â†’ useState
  NO â†“

Do only PARENT + DIRECT CHILDREN need it?
  YES â†’ Lift state to parent, pass via props
  NO â†“

Is the data mostly READ (rarely changes)?
  YES â†’ Context API
  NO â†“

Is the state COMPLEX with many actions?
  YES â†’ useReducer + Context OR External library
  NO â†’ Context API with useState
```

---

## 9.3 useReducer + Context â€” The Lightweight "Redux"

### Full Implementation Pattern

```jsx
// 1. Define types, reducer, initial state
const initialState = {
  todos: [],
  filter: 'all',    // 'all' | 'active' | 'completed'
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
    
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

// 2. Create context and provider
const TodoContext = createContext(null);

function TodoProvider({ children }) {
  const [state, dispatch] = useReducer(todoReducer, initialState);

  // Memoize to prevent unnecessary re-renders
  const value = useMemo(() => ({ state, dispatch }), [state]);

  return (
    <TodoContext.Provider value={value}>
      {children}
    </TodoContext.Provider>
  );
}

// 3. Custom hook
function useTodos() {
  const context = useContext(TodoContext);
  if (!context) throw new Error('useTodos must be used within TodoProvider');
  return context;
}

// 4. Usage in components
function AddTodo() {
  const { dispatch } = useTodos();
  const [text, setText] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    if (text.trim()) {
      dispatch({ type: 'ADD_TODO', payload: text.trim() });
      setText('');
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={text} onChange={e => setText(e.target.value)} />
      <button type="submit">Add</button>
    </form>
  );
}

function TodoList() {
  const { state, dispatch } = useTodos();
  
  const filteredTodos = state.todos.filter(todo => {
    if (state.filter === 'active') return !todo.completed;
    if (state.filter === 'completed') return todo.completed;
    return true;
  });

  return (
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
            Ã—
          </button>
        </li>
      ))}
    </ul>
  );
}
```

---

## 9.4 Context API Limitations

### Problem: All Consumers Re-render

```jsx
const AppContext = createContext();

function AppProvider({ children }) {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('dark');
  const [notifications, setNotifications] = useState([]);

  // EVERY consumer re-renders when ANY value changes
  return (
    <AppContext.Provider value={{ user, theme, notifications, setUser, setTheme }}>
      {children}
    </AppContext.Provider>
  );
}
```

### Solutions

**Split into multiple contexts:**
```jsx
<UserProvider>
  <ThemeProvider>
    <NotificationProvider>
      {children}
    </NotificationProvider>
  </ThemeProvider>
</UserProvider>
```

**Or use an external state library for frequently-changing state.**

---

## 9.5 When to Use What

| Scenario | Tool |
|----------|------|
| Form state, toggles, local UI | `useState` |
| Complex form with validation | `useReducer` |
| Theme, locale, auth user | Context API |
| Shopping cart, notifications | `useReducer` + Context |
| Real-time data, complex app state | Zustand or Redux Toolkit |
| Server state (API data, caching) | React Query / TanStack Query |

---

> **Next:** [10 â€” Interview Questions](./10_INTERVIEW.md) â€” 80+ questions with deep answers.
# 10 â€” Interview Questions & Patterns (80+ Questions with Deep Answers)

---

## SECTION A: Fundamentals (Questions 1â€“20)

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
**Answer:** JSX is a syntax extension that lets you write HTML-like code in JavaScript. It compiles to `React.createElement()` calls via Babel. Yes, React works without JSX â€” you'd just write `createElement` calls directly, but it's much less readable.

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
**Answer:** A special prop that contains whatever JSX you put between a component's opening and closing tags. It enables composition â€” wrapping components around arbitrary content.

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
**Answer:** Prevents the browser's default action for an event (e.g., form submission causing page reload, link navigation). Unlike vanilla HTML, you can't return `false` from a React event handler â€” you must call `e.preventDefault()` explicitly.

---

## SECTION B: Hooks (Questions 21â€“40)

### Q21: What are Hooks? Why were they introduced?
**Answer:** Functions that let functional components use React features (state, lifecycle, context). Introduced to solve:
- **Logic reuse** without HOCs/render props
- **Collocated logic** (related code in one place, not split across lifecycle methods)
- **No `this` confusion** from class components

### Q22: What are the rules of Hooks?
**Answer:**
1. **Only call at the top level** â€” not inside conditions, loops, or nested functions
2. **Only call from React functions** â€” components or custom hooks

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
- `useMemo(() => computeValue(), [deps])` â€” caches the **return value**
- `useCallback(fn, [deps])` â€” caches the **function itself**

### Q34: What is useLayoutEffect?
**Answer:** Same as useEffect, but fires **synchronously after DOM mutation, before browser paint**. Use for DOM measurements that must happen before the user sees anything (prevents flicker).

### Q35: What are Custom Hooks?
**Answer:** Functions starting with `use` that compose built-in hooks to extract reusable stateful logic. They're not a React API â€” just a convention that enables hook rules enforcement.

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

## SECTION C: Advanced Concepts (Questions 41â€“60)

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
**Answer:** Lets a component receive a `ref` and forward it to a child DOM element. Necessary because `ref` is not a regular prop â€” React handles it specially.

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
- It breaks one-way data flow (parent â†’ child)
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

## SECTION D: Practical & Tricky (Questions 61â€“80+)

### Q61: How would you optimize a React app that's slow?
**Answer:**
1. **Profile first** â€” use React DevTools Profiler to find bottlenecks
2. **Move state down** â€” keep state near where it's used
3. **Lift content up** â€” pass children as props
4. **Memoize** â€” React.memo, useMemo, useCallback (only for proven bottlenecks)
5. **Virtualize lists** â€” react-window for 1000+ items
6. **Code split** â€” React.lazy for route-based splitting
7. **Debounce** â€” delay expensive operations

### Q62: What causes infinite loops in useEffect?
**Answer:**
- Setting state without dependencies: `useEffect(() => setX(1))` â€” no deps, runs every render, sets state, triggers render...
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
**Answer:** If unconditional, it causes an infinite loop (render â†’ setState â†’ render â†’ ...). If conditional (e.g., `if (props !== prevProps)`), React allows it as a way to synchronize derived state.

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
**Answer:** React's replacement for `innerHTML`. Takes an object `{{ __html: string }}`. Bypasses React's XSS protection. The cumbersome API is intentional â€” to remind you it's dangerous.

### Q75: What is a controlled component's main advantage?
**Answer:** Single source of truth. The React state always matches what the user sees. You can:
- Validate on every keystroke
- Format input (e.g., phone numbers)
- Conditionally enable/disable submit
- Enforce character limits
- Transform values in real-time

### Q76: Why does React re-render children when parent re-renders?
**Answer:** By default, React re-renders all children to be safe â€” it can't know if children depend on parent's state. This is intentional: correctness over performance. Use `React.memo` to opt out.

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
- `null` â†’ renders nothing
- `undefined` â†’ renders nothing
- `false` â†’ renders nothing
- `0` â†’ renders the text "0" â† **This is the gotcha!**
- `""` (empty string) â†’ renders nothing

This is why `{count && <Component />}` renders "0" when count is 0.

### Q80: What design pattern does `useReducer` + `Context` implement?
**Answer:** The Flux/Redux pattern â€” centralized state management with unidirectional data flow:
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

> ðŸŽ¯ **You've reached the end.** Go back to [00_INDEX.md](./00_INDEX.md) for the full table of contents.  
> **Remember:** Understanding WHY > memorizing WHAT. If you understand the mental models, you can derive any answer.
