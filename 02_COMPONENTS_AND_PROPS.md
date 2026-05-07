# 02 — Components & Props (Building Blocks of React)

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

### Component vs Element — Critical Distinction

```jsx
// Component — a FUNCTION (a blueprint)
function Button({ label }) {
  return <button>{label}</button>;
}

// Element — an OBJECT (an instance, created by invoking the component in JSX)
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

### Class Components (Legacy — But You'll See Them)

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
| `this.state`, `this.setState` — verbose | `const [x, setX] = useState()` — clean |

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

## 2.3 Props — Deep Understanding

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

// Destructured (cleaner — preferred)
function UserCard({ name, age, isAdmin }) {
  return <p>{name} is {age} years old</p>;
}
```

### Props Are READ-ONLY (Immutable)

```jsx
function Broken({ name }) {
  name = "Hacked"; // ❌ NEVER do this! React won't know about the change
  return <p>{name}</p>;
}
```

**Why immutable?** Because React relies on **reference comparison** to know if something changed. If you mutate props, the reference stays the same, and React thinks nothing changed. Also, the parent owns the data — the child shouldn't modify it.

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

### The `children` Prop — Composition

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

**Why `children` matters:** It enables **composition** — the ability to wrap components around other components without knowing their content ahead of time. This is React's alternative to template inheritance (like in Angular or Vue slots).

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

// Usage — any content can go inside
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

**Why this pattern?** Data flows DOWN via props. Events flow UP via callback functions. This is called **"lifting state up"** — the state lives in the nearest common ancestor that needs it.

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
  └── Layout (passes user down — doesn't use it)
       └── Sidebar (passes user down — doesn't use it)
            └── UserMenu (passes user down — doesn't use it)
                 └── Avatar (finally USES user data!)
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
1. **Context API** (built-in) — covered in Chapter 06
2. **Component composition** — restructure to avoid drilling
3. **State management library** (Redux, Zustand) — covered in Chapter 09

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

// Layout, Sidebar, UserMenu just render {children} — no prop drilling!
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

**⚠️ Gotcha with `&&`:**

```jsx
// ❌ BUG: If count is 0, it renders "0" on screen!
{count && <p>You have {count} items</p>}
// Because 0 is falsy, but React renders the number 0 (not false/null/undefined)

// ✅ Fix: explicitly compare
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

## 2.7 Lists and Keys — Why Keys Are Critical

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
[1] Item B       [1] Item C    ← React thinks B changed to C
[2] Item C       [2] (gone)    ← React thinks C was removed
```

React ends up updating Item B's content to C and removing what it thinks is C. This is **wrong** and causes bugs (wrong state attached to wrong elements).

**With unique keys:**

```
Old list:        New list (item B removed):
[A] Item A       [A] Item A    ← Same key, no change
[B] Item B       [C] Item C    ← Same key, no change
[C] Item C       [B] (gone)    ← Key B is missing, React removes it
```

React correctly identifies that Item B was removed. Items A and C are untouched.

### What Makes a Good Key?

```jsx
// ✅ Unique, stable ID from your data
<li key={user.id}>{user.name}</li>

// ✅ Unique string
<li key={`user-${user.email}`}>{user.name}</li>

// ❌ Array index — ONLY safe for static lists that never reorder
<li key={index}>{item.name}</li>

// ❌ Random value — creates a NEW key every render, destroying all state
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
// ✅ Pure — same props = same output, every time
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}

// ❌ Impure — reads external mutable variable
let renderCount = 0;
function Counter() {
  renderCount++; // Side effect! Changes external state during render
  return <p>Rendered {renderCount} times</p>;
}

// ❌ Impure — modifies input (props)
function ItemList({ items }) {
  items.sort(); // MUTATES the original array! This is the parent's data!
  return <ul>{items.map(i => <li key={i}>{i}</li>)}</ul>;
}

// ✅ Fixed — create a new sorted array
function ItemList({ items }) {
  const sorted = [...items].sort(); // New array, original untouched
  return <ul>{sorted.map(i => <li key={i}>{i}</li>)}</ul>;
}
```

**Why purity matters:**
- React may call your component function multiple times (Strict Mode, future concurrent features)
- If your component is impure, it'll produce different results each time → bugs
- Pure components are predictable, testable, and cacheable

---

> **Next:** [03 — State & Events](./03_STATE_AND_EVENTS.md) — Making components interactive with state management.
