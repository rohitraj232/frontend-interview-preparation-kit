# React.js Interview Questions and Answers (Beginner to Intermediate)

A practical React.js interview preparation guide with simple
explanations, small examples, and common follow-up concepts.

> Examples use modern React function components and JSX. Assume the
> relevant imports are included where needed.

## Table of Contents

1.  React Fundamentals
2.  Components, Props, and State
3.  Rendering and JSX
4.  Hooks
5.  Events and Forms
6.  Lists and Conditional Rendering
7.  Routing and API Calls
8.  Performance Optimization
9.  State Management
10. Advanced React Concepts
11. Common Coding Questions
12. Quick Interview Revision

------------------------------------------------------------------------

# 1. React Fundamentals

## Q1. What is React?

**Answer:** React is a JavaScript library used to build user interfaces.
It helps developers create reusable UI components and update the screen
when application data changes.

**Example:**

``` jsx
function Welcome() {
  return <h1>Hello, React!</h1>;
}

export default Welcome;
```

## Q2. What are the main features of React?

**Answer:** - Component-based architecture. - Declarative UI. - Reusable
components. - One-way data flow. - State and props for managing data. -
Hooks for using React features in function components. - Efficient
rendering and DOM updates.

## Q3. What is a Single Page Application (SPA)?

**Answer:** A Single Page Application loads one main HTML page and
updates the visible content as the user navigates or interacts, often
without a full page reload.

**Example:** A dashboard that switches between Home, Profile, and
Settings views using client-side routing.

## Q4. What is the difference between a library and a framework?

**Answer:** A library provides tools that your code calls when needed. A
framework usually provides a broader structure and controls more of the
application's flow. React is commonly described as a UI library.

## Q5. What is declarative programming in React?

**Answer:** You describe what the UI should look like for the current
data. React handles updating the UI when that data changes.

``` jsx
function Greeting({ isLoggedIn }) {
  return <h1>{isLoggedIn ? "Welcome back!" : "Please log in"}</h1>;
}
```

## Q6. What is component-based architecture?

**Answer:** The UI is divided into small, independent, reusable pieces
called components.

``` jsx
function Navbar() {
  return <nav>My Website</nav>;
}

function App() {
  return (
    <>
      <Navbar />
      <main>Welcome!</main>
    </>
  );
}
```

## Q7. What is JSX?

**Answer:** JSX is a syntax extension that lets you write HTML-like
markup inside JavaScript. It is transformed into JavaScript calls that
React can understand.

``` jsx
const element = <h1>Hello World</h1>;
```

**Important JSX rules:** - Return one parent element or a Fragment. -
Use `className` instead of `class`. - Close tags such as `<img />`. -
Use `{}` to include JavaScript expressions. - Use camelCase for most DOM
event props, such as `onClick`.

## Q8. What is the Virtual DOM?

**Answer:** The Virtual DOM is a commonly used term for React's
in-memory representation of the UI. When data changes, React renders the
component again, compares the result with the previous one during
reconciliation, and commits the required DOM updates.

**Example:** If only a counter value changes from 1 to 2, React can
update the relevant text instead of rebuilding the whole page.

## Q9. What is the difference between Real DOM and Virtual DOM?

**Answer:**

  -----------------------------------------------------------------------
  Real DOM                            React's in-memory UI representation
  ----------------------------------- -----------------------------------
  Browser's actual document tree      Representation React uses to
                                      describe UI

  Direct DOM changes affect the page  React calculates and commits UI
                                      changes

  Managed by the browser              Managed by React
  -----------------------------------------------------------------------

Avoid saying that Virtual DOM updates are always faster. Performance
depends on the work being done.

## Q10. What is React Fiber?

**Answer:** Fiber is the internal reconciliation architecture used by
React. It allows React to split rendering work into units and prioritize
or pause some rendering work when appropriate.

## Q11. What is the difference between React and ReactDOM?

**Answer:** - `react` provides core React functionality, such as
components and Hooks. - `react-dom` provides the integration for
rendering React UI into the browser DOM.

``` jsx
import { createRoot } from "react-dom/client";
import App from "./App";

createRoot(document.getElementById("root")).render(<App />);
```

------------------------------------------------------------------------

# 2. Components, Props, and State

## Q12. What is a component in React?

**Answer:** A component is a reusable piece of UI. In modern React,
components are commonly JavaScript functions that return JSX.

``` jsx
function Button() {
  return <button>Click me</button>;
}
```

## Q13. What are the types of components in React?

**Answer:** Historically, React had function components and class
components. Modern React development primarily uses function components
with Hooks. Class components are still supported.

## Q14. What are props?

**Answer:** Props are inputs passed from a parent component to a child
component. They are read-only from the child's perspective.

``` jsx
function User({ name }) {
  return <h2>Hello, {name}</h2>;
}

function App() {
  return <User name="Rohit" />;
}
```

## Q15. What is state?

**Answer:** State is data managed by a component. When state changes
through its setter, React schedules a re-render so the UI can reflect
the new value.

``` jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

## Q16. Difference between props and state?

  -----------------------------------------------------------------------
  Props                               State
  ----------------------------------- -----------------------------------
  Passed from parent                  Managed by a component

  Read-only to receiving component    Updated using setter or dispatch

  Used to configure a component       Used for changing component data

  Changes when parent supplies new    Changes when component updates
  props                               state
  -----------------------------------------------------------------------

## Q17. Can we modify props?

**Answer:** No. Treat props as read-only. If a child needs to request a
change, the parent can pass a callback function.

``` jsx
function Child({ onMessage }) {
  return <button onClick={() => onMessage("Hello parent")}>Send</button>;
}

function Parent() {
  const handleMessage = (message) => console.log(message);
  return <Child onMessage={handleMessage} />;
}
```

## Q18. What is one-way data flow?

**Answer:** Data normally flows from parent components to child
components through props. A child can communicate an event back to a
parent through a callback passed as a prop.

## Q19. What is prop drilling?

**Answer:** Prop drilling means passing data through multiple
intermediate components just so a deeply nested component can receive
it.

**Solution:** Depending on the situation, use Context, component
composition, or a state-management library.

## Q20. What is lifting state up?

**Answer:** When multiple components need the same state, move that
state to their nearest common parent and pass the value and callbacks
down.

``` jsx
function Parent() {
  const [name, setName] = useState("");

  return (
    <>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <p>{name}</p>
    </>
  );
}
```

## Q21. Why should we not mutate state directly?

**Answer:** React relies on state updates to determine when to render.
Mutating an existing object or array can make changes difficult to
detect and can cause bugs. Create a new object or array instead.

``` jsx
// Avoid
user.name = "Aman";
setUser(user);

// Prefer
setUser((previous) => ({ ...previous, name: "Aman" }));
```

## Q22. What is the difference between functional and class components?

**Answer:** Function components are JavaScript functions and use Hooks
for state and effects. Class components extend `React.Component` and use
lifecycle methods such as `componentDidMount`. Function components are
the standard choice for new React code.

------------------------------------------------------------------------

# 3. Rendering and JSX

## Q23. What causes a React component to re-render?

**Answer:** Common causes include: - Its state changes. - Its parent
renders again (unless rendering is skipped through an applicable
optimization). - A context value it reads changes. - An external store
subscription reports a change.

A re-render does not always mean React changes the real DOM.

## Q24. What is conditional rendering?

**Answer:** Showing different UI depending on a condition.

``` jsx
function Status({ isLoggedIn }) {
  return isLoggedIn ? <h2>Welcome</h2> : <h2>Please log in</h2>;
}
```

## Q25. How do you render a list in React?

**Answer:** Use JavaScript's `map()` method and provide a stable key for
each item.

``` jsx
const names = ["Aman", "Riya", "Karan"];

function Users() {
  return (
    <ul>
      {names.map((name) => <li key={name}>{name}</li>)}
    </ul>
  );
}
```

## Q26. Why are keys important in React?

**Answer:** Keys help React identify which list item corresponds to
which component between renders. They are important when items are
added, removed, or reordered.

Use stable unique IDs from data when possible. Avoid array indexes for
lists that can change order or length.

## Q27. What is a React Fragment?

**Answer:** A Fragment groups multiple elements without adding an extra
DOM element.

``` jsx
function App() {
  return (
    <>
      <h1>Title</h1>
      <p>Description</p>
    </>
  );
}
```

## Q28. What is the difference between `null`, `undefined`, and `false` in JSX?

**Answer:** React renders no visible element for `null`, `undefined`,
and `false` when used as children. Be careful with `0`, because it can
render visibly.

``` jsx
{items.length > 0 && <p>Items found</p>}
```

This is safer than `{items.length && ...}` if the count can be zero.

## Q29. What is reconciliation?

**Answer:** Reconciliation is the process React uses to compare the
previous rendered UI with the next one and determine what work is needed
to update the UI.

## Q30. What is diffing?

**Answer:** Diffing refers to comparing the previous and next rendered
trees as part of reconciliation. React uses element types, positions,
and keys to determine how to update or preserve component identity.

## Q31. What is batching in React?

**Answer:** Batching means grouping multiple state updates so React can
process them together and avoid extra renders.

``` jsx
function update() {
  setName("Rohit");
  setAge(25);
}
```

React 18 and later support automatic batching in more situations than
earlier versions.

------------------------------------------------------------------------

# 4. React Hooks

## Q32. What are Hooks?

**Answer:** Hooks are functions that let function components use React
features such as state, context, refs, and effects.

## Q33. What are the Rules of Hooks?

**Answer:** 1. Call Hooks only at the top level, not inside loops,
conditions, or nested functions. 2. Call Hooks from React function
components or custom Hooks. 3. Keep Hook calls in the same order on
every render.

## Q34. What is `useState()`?

**Answer:** `useState` adds state to a function component.

``` jsx
const [count, setCount] = useState(0);
```

-   `count`: current state.
-   `setCount`: state setter.
-   `0`: initial state.

## Q35. What is `useEffect()`?

**Answer:** `useEffect` synchronizes a component with external systems
after a render is committed. It is commonly used for subscriptions,
timers, and network requests.

``` jsx
useEffect(() => {
  console.log("Effect runs");

  return () => {
    console.log("Cleanup");
  };
}, []);
```

## Q36. Explain the `useEffect` dependency array.

**Answer:**

``` jsx
useEffect(() => {
  // After every commit
});

useEffect(() => {
  // After initial mount (plus development Strict Mode check)
}, []);

useEffect(() => {
  // After initial mount and when userId changes
}, [userId]);
```

Include all reactive values used inside the effect in its dependency
list.

## Q37. What is the difference between `useEffect` and `useLayoutEffect`?

**Answer:** - `useEffect` generally runs after the browser has had a
chance to paint. - `useLayoutEffect` runs after DOM updates but before
paint. - Use `useLayoutEffect` when you need to measure or adjust layout
before the user sees it. Prefer `useEffect` otherwise.

## Q38. What is `useRef()`?

**Answer:** `useRef` stores a mutable value between renders. It can also
reference a DOM element. Updating `.current` does not cause a re-render.

``` jsx
const inputRef = useRef(null);

function focusInput() {
  inputRef.current.focus();
}

return <input ref={inputRef} />;
```

## Q39. Difference between `useRef` and `useState`?

**Answer:** Updating state schedules a render. Updating `ref.current`
does not. Use state for values shown in the UI and refs for mutable
values that do not need to trigger rendering.

## Q40. What is `useMemo()`?

**Answer:** `useMemo` caches the result of a calculation between renders
while its dependencies remain unchanged.

``` jsx
const total = useMemo(() => {
  return prices.reduce((sum, price) => sum + price, 0);
}, [prices]);
```

Use it when a calculation is expensive or stable identity matters. It is
an optimization, not a requirement for every calculation.

## Q41. What is `useCallback()`?

**Answer:** `useCallback` caches a function reference between renders
while its dependencies remain unchanged.

``` jsx
const handleClick = useCallback(() => {
  console.log(userId);
}, [userId]);
```

It can help when passing callbacks to memoized child components.

## Q42. Difference between `useMemo` and `useCallback`?

**Answer:** - `useMemo` caches a calculated value. - `useCallback`
caches a function reference.

## Q43. What is `useReducer()`?

**Answer:** `useReducer` manages state through a reducer function and
dispatched actions. It is useful when state logic has multiple related
actions.

``` jsx
function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };
    default:
      return state;
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0 });
```

## Q44. Difference between `useState` and `useReducer`?

**Answer:** Use `useState` for straightforward state. Use `useReducer`
when updates involve multiple action types or related state transitions.

## Q45. What is `useContext()`?

**Answer:** `useContext` reads a value from the closest matching Context
provider.

``` jsx
const ThemeContext = createContext("light");

function ThemeLabel() {
  const theme = useContext(ThemeContext);
  return <p>Theme: {theme}</p>;
}
```

## Q46. What is `useId()`?

**Answer:** `useId` generates an ID that is stable across renders and
useful for accessibility relationships, such as connecting a label to an
input.

``` jsx
const id = useId();
return <label htmlFor={id}>Email</label>;
```

Do not use it for list keys.

## Q47. What is a custom Hook?

**Answer:** A custom Hook is a JavaScript function whose name starts
with `use` and that can call other Hooks. It lets you reuse stateful
logic between components.

``` jsx
function useCounter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount((value) => value + 1);
  }

  return { count, increment };
}

function Counter() {
  const { count, increment } = useCounter();

  return <button onClick={increment}>{count}</button>;
}
```

## Q48. What is `useTransition()`?

**Answer:** `useTransition` lets you mark some state updates as
non-urgent so urgent interactions can remain responsive.

## Q49. What is `useDeferredValue()`?

**Answer:** It lets a part of the UI use a deferred version of a value.
It can help keep typing responsive when rendering results is expensive.
It is not a fixed-delay debounce.

------------------------------------------------------------------------

# 5. Events and Forms

## Q50. How do you handle events in React?

**Answer:** Use event props such as `onClick`, `onChange`, and
`onSubmit`. Pass a function rather than calling it during render.

``` jsx
function App() {
  function handleClick() {
    alert("Button clicked");
  }

  return <button onClick={handleClick}>Click</button>;
}
```

## Q51. What is a Synthetic Event?

**Answer:** React event handlers receive event objects with a consistent
interface across browsers. Modern React delegates many events at the
root rather than attaching a separate native listener to every element.

## Q52. What is a controlled component?

**Answer:** A controlled form element gets its current value from React
state and updates that state through an event handler.

``` jsx
function NameForm() {
  const [name, setName] = useState("");

  return (
    <input
      value={name}
      onChange={(event) => setName(event.target.value)}
    />
  );
}
```

## Q53. What is an uncontrolled component?

**Answer:** An uncontrolled input keeps its current value in the DOM
rather than React state. You can read it with a ref.

``` jsx
function NameForm() {
  const inputRef = useRef(null);

  function handleSubmit(event) {
    event.preventDefault();
    console.log(inputRef.current.value);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input ref={inputRef} defaultValue="Rohit" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Q54. Difference between controlled and uncontrolled components?

  -----------------------------------------------------------------------
  Controlled                          Uncontrolled
  ----------------------------------- -----------------------------------
  Value is managed by React state     Value is managed by the DOM

  Uses `value` and `onChange`         Often uses `defaultValue` and refs

  Easy to validate as the user types  Useful for simple forms or DOM
                                      integrations
  -----------------------------------------------------------------------

## Q55. How do you prevent a form from refreshing the page?

**Answer:** Call `event.preventDefault()` inside the submit handler.

``` jsx
function handleSubmit(event) {
  event.preventDefault();
  console.log("Form submitted");
}
```

## Q56. What is event bubbling?

**Answer:** Event bubbling means an event starts at the target element
and travels up through its ancestors.

``` jsx
<div onClick={() => console.log("Parent")}>
  <button onClick={() => console.log("Button")}>Click</button>
</div>
```

Clicking the button normally triggers the button handler and then the
parent handler. Use `event.stopPropagation()` when you intentionally
need to stop propagation.

------------------------------------------------------------------------

# 6. Routing and API Calls

## Q57. What is React Router?

**Answer:** React Router is a routing library that lets a React
application display different UI for different URLs.

``` jsx
import { BrowserRouter, Routes, Route } from "react-router-dom";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<h1>Home</h1>} />
        <Route path="/about" element={<h1>About</h1>} />
      </Routes>
    </BrowserRouter>
  );
}
```

## Q58. What is the difference between `Link` and an anchor tag?

**Answer:** React Router's `Link` performs client-side navigation within
the router. A normal `<a>` follows a URL and can trigger a full document
navigation.

``` jsx
<Link to="/about">About</Link>
```

## Q59. How do you fetch API data in React?

**Answer:** You can fetch data using `fetch` or a library such as Axios.
For a simple example, an effect can start the request and state can
store the result.

``` jsx
function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    const controller = new AbortController();

    async function getUsers() {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users",
          { signal: controller.signal }
        );

        if (!response.ok) {
          throw new Error("Request failed");
        }

        const data = await response.json();
        setUsers(data);
      } catch (error) {
        if (error.name !== "AbortError") {
          setError(error.message);
        }
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    getUsers();

    return () => controller.abort();
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>{error}</p>;

  return users.map((user) => <p key={user.id}>{user.name}</p>);
}
```

## Q60. Why do we need loading and error states?

**Answer:** They help the UI communicate the request status. Users
should know when data is loading, when it succeeded, and when something
went wrong.

## Q61. What is Axios?

**Answer:** Axios is a Promise-based HTTP client. It supports features
such as request and response interceptors, request configuration, and
convenient JSON handling.

``` jsx
import axios from "axios";

const response = await axios.get("/api/users");
console.log(response.data);
```

## Q62. Difference between Fetch and Axios?

**Answer:**

  -----------------------------------------------------------------------
  Fetch                               Axios
  ----------------------------------- -----------------------------------
  Built into modern browsers          External package

  Requires checking `response.ok` for Rejects for non-2xx responses by
  HTTP errors                         default

  JSON parsing is usually explicit    Automatically parses JSON responses
                                      in common cases

  Supports `AbortController`          Supports cancellation with
                                      `AbortController`
  -----------------------------------------------------------------------

## Q63. What is an API interceptor?

**Answer:** An interceptor lets you run logic before a request is sent
or after a response is received. In Axios, interceptors are often used
for shared headers, logging, or common error handling.

------------------------------------------------------------------------

# 7. Performance Optimization

## Q64. What is `React.memo()`?

**Answer:** `React.memo` is a higher-order component that can skip
rendering a function component when its props are unchanged according to
its comparison function (shallow comparison by default).

``` jsx
const UserCard = React.memo(function UserCard({ name }) {
  return <h2>{name}</h2>;
});
```

## Q65. Difference between `React.memo`, `useMemo`, and `useCallback`?

**Answer:** - `React.memo`: can skip re-rendering a component when props
are unchanged. - `useMemo`: caches a calculated value. - `useCallback`:
caches a function reference.

## Q66. What is lazy loading in React?

**Answer:** Lazy loading means loading a component only when it is
needed. React provides `lazy()` and `Suspense` for component code
splitting.

``` jsx
const Dashboard = React.lazy(() => import("./Dashboard"));

<Suspense fallback={<p>Loading...</p>}>
  <Dashboard />
</Suspense>
```

## Q67. What is code splitting?

**Answer:** Code splitting divides application JavaScript into smaller
chunks so users do not need to download all code at the beginning.

## Q68. What is list virtualization?

**Answer:** List virtualization renders only the visible portion of a
large list instead of creating DOM elements for every item. Libraries
such as `react-window` can help with this.

## Q69. How can you improve React application performance?

**Answer:** - Measure first with React DevTools Profiler and browser
tools. - Keep state close to where it is used. - Avoid unnecessary state
and effects. - Use stable keys. - Apply memoization when it solves a
measured problem. - Lazy-load routes or heavy components. - Optimize
images and assets. - Paginate or virtualize large lists. - Avoid
expensive calculations during every render.

## Q70. What is code splitting vs lazy loading?

**Answer:** Code splitting creates separate bundles or chunks. Lazy
loading controls when a chunk or resource is loaded. They are often used
together.

------------------------------------------------------------------------

# 8. State Management

## Q71. What is Context API?

**Answer:** Context lets components share values without passing props
through every level. It is useful for values such as theme, locale, or
authenticated user information.

## Q72. What is Redux?

**Answer:** Redux is a predictable state-management library. It stores
shared application state in a central store and updates it through
actions and reducers.

## Q73. What is Redux Toolkit?

**Answer:** Redux Toolkit (RTK) is the recommended way to write Redux
logic. It reduces boilerplate and provides utilities such as
`configureStore` and `createSlice`.

``` jsx
import { createSlice, configureStore } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",
  initialState: { value: 0 },
  reducers: {
    increment: (state) => {
      state.value += 1;
    },
  },
});

const store = configureStore({
  reducer: {
    counter: counterSlice.reducer,
  },
});
```

Redux Toolkit uses Immer internally so this reducer-style mutation
syntax produces immutable updates.

## Q74. What is a Redux store?

**Answer:** The store holds the application's Redux state and provides
methods for dispatching actions and subscribing to updates.

## Q75. What is an action in Redux?

**Answer:** An action is an object that describes what happened. It
commonly has a `type` property and may include a payload.

``` js
{ type: "counter/increment" }
```

## Q76. What is a reducer in Redux?

**Answer:** A reducer is a function that receives the current state and
an action and returns the next state.

## Q77. What is the difference between Context API and Redux?

**Answer:** Context is a React feature for passing values through a
component tree. Redux is a separate state-management library with a
store, actions, reducers, and a larger ecosystem. Choose based on the
complexity and needs of the application; they are not direct substitutes
in every case.

## Q78. What is Redux middleware?

**Answer:** Middleware adds logic to the dispatch process. It is
commonly used for asynchronous work, logging, and analytics. Redux
Toolkit includes thunk middleware by default.

## Q79. What is Redux Thunk?

**Answer:** Thunk middleware lets you write action creators that return
functions, which can perform asynchronous work and dispatch actions
later.

------------------------------------------------------------------------

# 9. Advanced React Concepts

## Q80. What are Error Boundaries?

**Answer:** Error Boundaries are components that catch rendering errors
in their descendant component tree and display fallback UI. They are
traditionally implemented using class lifecycle methods such as
`getDerivedStateFromError`.

They do not catch every error, such as errors in event handlers or
arbitrary asynchronous callbacks.

## Q81. What are Portals?

**Answer:** Portals let you render children into a DOM node outside the
parent component's DOM hierarchy. They are useful for modals, tooltips,
and overlays.

``` jsx
import { createPortal } from "react-dom";

function Modal() {
  return createPortal(
    <div className="modal">Modal content</div>,
    document.getElementById("modal-root")
  );
}
```

## Q82. What is StrictMode?

**Answer:** `StrictMode` is a development-only tool that helps identify
potential problems. It may run extra renders or effect setup-and-cleanup
cycles in development to reveal unsafe patterns.

``` jsx
<React.StrictMode>
  <App />
</React.StrictMode>
```

## Q83. What is hydration?

**Answer:** Hydration is the process of attaching React's event handling
and behavior to HTML that was already rendered on the server.

## Q84. What is server-side rendering (SSR)?

**Answer:** SSR means generating HTML on the server for a request, then
sending it to the browser. React can hydrate that HTML on the client to
make it interactive.

## Q85. What is client-side rendering (CSR)?

**Answer:** CSR means the browser runs JavaScript to render the UI on
the client. It is common in traditional single-page React applications.

## Q86. What is the difference between SSR and CSR?

  -----------------------------------------------------------------------
  SSR                                 CSR
  ----------------------------------- -----------------------------------
  HTML is rendered on the server      UI is rendered in the browser

  Can show initial HTML sooner        Often depends more on client
                                      JavaScript

  Requires server rendering setup     Often simpler static hosting

  Needs hydration for interactivity   React renders directly on client
  -----------------------------------------------------------------------

Actual performance and SEO depend on implementation, caching, content,
and delivery.

## Q87. What are Higher-Order Components (HOC)?

**Answer:** A Higher-Order Component is a function that takes a
component and returns an enhanced component. It is a pattern for reusing
component logic.

``` jsx
function withMessage(Component) {
  return function EnhancedComponent(props) {
    return (
      <div>
        <p>Welcome!</p>
        <Component {...props} />
      </div>
    );
  };
}
```

## Q88. What is the render props pattern?

**Answer:** Render props is a pattern where a component receives a
function prop that tells it what UI to render, allowing logic to be
shared.

## Q89. What is a controlled data flow in React?

**Answer:** It means keeping data ownership clear and passing values and
callbacks through components so updates happen in predictable places.

## Q90. What is the difference between `createElement` and JSX?

**Answer:** JSX is syntax that is transformed into JavaScript.
`createElement` is an API for describing React elements directly.

``` jsx
const element = React.createElement("h1", null, "Hello");
```

------------------------------------------------------------------------

# 10. Common React Coding Questions

## Q91. Create a counter using `useState`.

``` jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>{count}</h2>
      <button onClick={() => setCount((value) => value + 1)}>Increase</button>
      <button onClick={() => setCount((value) => value - 1)}>Decrease</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

## Q92. Create a show/hide password feature.

``` jsx
function PasswordInput() {
  const [show, setShow] = useState(false);

  return (
    <div>
      <input type={show ? "text" : "password"} />
      <button onClick={() => setShow((value) => !value)}>
        {show ? "Hide" : "Show"}
      </button>
    </div>
  );
}
```

## Q93. Create a simple todo list.

``` jsx
function TodoApp() {
  const [task, setTask] = useState("");
  const [tasks, setTasks] = useState([]);

  function addTask() {
    if (!task.trim()) return;

    setTasks((previous) => [
      ...previous,
      { id: crypto.randomUUID(), text: task },
    ]);
    setTask("");
  }

  function deleteTask(id) {
    setTasks((previous) => previous.filter((item) => item.id !== id));
  }

  return (
    <div>
      <input value={task} onChange={(e) => setTask(e.target.value)} />
      <button onClick={addTask}>Add</button>

      {tasks.map((item) => (
        <div key={item.id}>
          {item.text}
          <button onClick={() => deleteTask(item.id)}>Delete</button>
        </div>
      ))}
    </div>
  );
}
```

## Q94. Create a search filter.

``` jsx
function SearchFilter() {
  const [search, setSearch] = useState("");
  const names = ["Aman", "Riya", "Rohit", "Karan"];

  const filteredNames = names.filter((name) =>
    name.toLowerCase().includes(search.toLowerCase())
  );

  return (
    <div>
      <input
        value={search}
        onChange={(event) => setSearch(event.target.value)}
        placeholder="Search name"
      />

      {filteredNames.map((name) => <p key={name}>{name}</p>)}
    </div>
  );
}
```

## Q95. Create a character counter.

``` jsx
function CharacterCounter() {
  const [text, setText] = useState("");

  return (
    <div>
      <textarea value={text} onChange={(e) => setText(e.target.value)} />
      <p>Characters: {text.length}</p>
    </div>
  );
}
```

## Q96. Fetch and display users from an API.

``` jsx
function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then((response) => {
        if (!response.ok) throw new Error("Request failed");
        return response.json();
      })
      .then(setUsers)
      .catch(console.error);
  }, []);

  return users.map((user) => <p key={user.id}>{user.name}</p>);
}
```

For a production application, also handle loading, errors, cancellation,
and request caching where appropriate.

------------------------------------------------------------------------

# 11. Quick Interview Revision

  -----------------------------------------------------------------------
  Question                            Short answer
  ----------------------------------- -----------------------------------
  What is React?                      A JavaScript library for building
                                      user interfaces.

  What is JSX?                        HTML-like syntax inside JavaScript.

  What are props?                     Read-only inputs passed to
                                      components.

  What is state?                      Component-managed data that can
                                      change over time.

  What is Virtual DOM?                A common term for React's in-memory
                                      UI representation.

  What is reconciliation?             Working out how the rendered UI
                                      should change.

  What are keys?                      Stable identifiers for list items.

  What is prop drilling?              Passing props through intermediate
                                      components.

  What is Context?                    A way to share values through a
                                      component tree.

  What is a Hook?                     A function that lets components use
                                      React features.

  What is `useMemo`?                  Caches a calculated value.

  What is `useCallback`?              Caches a function reference.

  What is `useRef`?                   Stores a mutable value or DOM
                                      reference without triggering
                                      renders.

  What is `React.memo`?               Can skip a component render when
                                      props are unchanged.

  What is lazy loading?               Loading code or resources when
                                      needed.

  What is Redux?                      A library for predictable shared
                                      state management.

  What is a Portal?                   Rendering children into a different
                                      DOM node.

  What is hydration?                  Making server-rendered HTML
                                      interactive with React.

  What is an Error Boundary?          A component that catches descendant
                                      rendering errors.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 12. Recommended Interview Preparation Order

Study these topics in this order:

1.  React fundamentals, JSX, and components.
2.  Props, state, and one-way data flow.
3.  Conditional rendering, lists, and keys.
4.  All commonly used Hooks.
5.  Forms and event handling.
6.  API integration with Fetch and Axios.
7.  React Router.
8.  Context API and Redux Toolkit.
9.  Virtual DOM, reconciliation, and batching.
10. Performance optimization.
11. Error Boundaries, Portals, SSR, and hydration.
12. Machine coding: counter, todo list, search filter, pagination, tabs,
    modal, accordion, and form validation.

## Interview answer formula

For each topic, practise answering in this order:

1.  **What is it?** Give a one- or two-line definition.
2.  **Why do we use it?** Explain the problem it solves.
3.  **How does it work?** Explain the basic flow.
4.  **Example:** Write a small code example.
5.  **Practical use:** Explain where you used it in a project.

## Official React Learning Resources

-   [React Learn](https://react.dev/learn)
-   [React API Reference](https://react.dev/reference/react)
-   [React Hooks Reference](https://react.dev/reference/react/hooks)
-   [React Thinking in React](https://react.dev/learn/thinking-in-react)
-   [React Performance](https://react.dev/learn/render-and-commit)

------------------------------------------------------------------------

**Final tip:** Do not memorize answers word for word. Understand the
concept, practise writing the code yourself, and explain it in simple
language. Interviewers often ask follow-up questions about real project
usage, trade-offs, and edge cases.
