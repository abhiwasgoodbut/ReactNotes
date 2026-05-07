# 09 — React Router & State Management

---

## 9.1 React Router v6 — Complete Guide

### Why Client-Side Routing?

Traditional websites: every navigation = full page reload from server.  
SPAs (Single Page Apps): JavaScript intercepts navigation, swaps content without reloading.

```
Traditional: click link → browser requests new HTML → full page reload
SPA:         click link → JS catches it → updates URL → renders new component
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
  // URL: /users/123 → userId = "123" (always a string!)
  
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

### useLocation — Access Current Location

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

## 9.2 State Management — The Big Picture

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
  YES → useState
  NO ↓

Do only PARENT + DIRECT CHILDREN need it?
  YES → Lift state to parent, pass via props
  NO ↓

Is the data mostly READ (rarely changes)?
  YES → Context API
  NO ↓

Is the state COMPLEX with many actions?
  YES → useReducer + Context OR External library
  NO → Context API with useState
```

---

## 9.3 useReducer + Context — The Lightweight "Redux"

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
            ×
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

> **Next:** [10 — Interview Questions](./10_INTERVIEW.md) — 80+ questions with deep answers.
