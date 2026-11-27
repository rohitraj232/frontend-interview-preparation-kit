# React Hooks -- Beginner-Friendly Guide

React Hooks are special functions that let function components use React
features such as state, side effects, context, refs, and performance
optimizations.

## 1. Rules of Hooks

Remember these rules:

1.  Call Hooks at the top level of a React function component or a
    custom Hook.
2.  Do not call Hooks inside loops, conditions, or nested functions.
3.  Call Hooks only from React function components or custom Hooks.
4.  Always include the correct dependencies in `useEffect`, `useMemo`,
    and `useCallback`.

------------------------------------------------------------------------

# 2. Important React Hooks

## 2.1 `useState()`

**Purpose:** Stores data (state) inside a component. When state changes,
React renders the component again.

**Example:**

``` jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}
```

**Understand it:** - `count` is the current value. - `setCount` updates
the value. - `0` is the initial value. - Use the setter instead of
changing state directly.

When the next value depends on the previous value, use the updater form:

``` jsx
setCount((previousCount) => previousCount + 1);
```

**Real-life use:** Counter, form input, modal open/close, selected tab,
cart quantity.

## 2.2 `useEffect()`

**Purpose:** Runs side-effect code after React has rendered and
committed the component.

Side effects include fetching data, setting up subscriptions, timers, or
connecting to external systems.

``` jsx
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    async function getUsers() {
      const response = await fetch("https://jsonplaceholder.typicode.com/users");
      const data = await response.json();
      setUsers(data);
    }

    getUsers();
  }, []);

  return <p>Total users: {users.length}</p>;
}
```

**Dependency array:**

``` jsx
useEffect(() => {
  // Runs after every committed render
});

useEffect(() => {
  // Runs after the initial mount
}, []);

useEffect(() => {
  // Runs when userId changes
}, [userId]);
```

The empty array means there are no reactive dependencies. In
development, React Strict Mode may run an extra setup-and-cleanup cycle
to help find bugs.

**Cleanup example:**

``` jsx
useEffect(() => {
  const timerId = setInterval(() => {
    console.log("Running...");
  }, 1000);

  return () => clearInterval(timerId);
}, []);
```

Cleanup runs before the effect is set up again and when the component is
removed.

**Real-life use:** API calls, event listeners, timers, subscriptions,
browser APIs.

> Do not use `useEffect` for every calculation or event. If something
> can be calculated during rendering, calculate it directly. If
> something happens because a user clicked a button, handle it in the
> event handler.

## 2.3 `useCallback()`

**Purpose:** Caches a function between renders until its dependencies
change.

``` jsx
import { useCallback, useState } from "react";

function SearchBox() {
  const [query, setQuery] = useState("");

  const handleSearch = useCallback(() => {
    console.log("Searching for:", query);
  }, [query]);

  return (
    <div>
      <input value={query} onChange={(event) => setQuery(event.target.value)} />
      <button onClick={handleSearch}>Search</button>
    </div>
  );
}
```

**Understand it:** - React returns the same cached function while
dependencies remain the same. - When `query` changes, React creates a
new function. - It is useful when function identity matters, such as
passing a callback to a memoized child.

**Real-life use:** Keeping callback props stable for optimized child
components.

> `useCallback` is a performance optimization, not something every
> function needs.

## 2.4 `useMemo()`

**Purpose:** Caches the result of a calculation between renders until
its dependencies change.

``` jsx
import { useMemo, useState } from "react";

function ProductList({ products }) {
  const [search, setSearch] = useState("");

  const filteredProducts = useMemo(() => {
    console.log("Filtering products...");

    return products.filter((product) =>
      product.name.toLowerCase().includes(search.toLowerCase())
    );
  }, [products, search]);

  return (
    <div>
      <input value={search} onChange={(event) => setSearch(event.target.value)} />
      {filteredProducts.map((product) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </div>
  );
}
```

**Understand it:** - The calculation runs during rendering when
needed. - React can reuse the previous result if dependencies have not
changed. - Include every reactive value used by the calculation in the
dependency array.

**Real-life use:** Expensive filtering, sorting, or transforming large
data.

> `useMemo` is an optimization. Do not use it automatically for every
> variable.

## 2.5 `useRef()`

**Purpose:** Stores a value that remains between renders without causing
a re-render when it changes. It can also point to a DOM element.

**Example -- access an input:**

``` jsx
import { useRef } from "react";

function Search() {
  const inputRef = useRef(null);

  function focusInput() {
    inputRef.current.focus();
  }

  return (
    <div>
      <input ref={inputRef} placeholder="Enter text" />
      <button onClick={focusInput}>Focus Input</button>
    </div>
  );
}
```

**Example -- store a timer ID:**

``` jsx
const timerRef = useRef(null);
```

**Understand it:** - Access the stored value using `.current`. -
Updating `.current` does not trigger a render. - Use state when a value
must appear in the UI and update the screen.

**Real-life use:** Focus an input, store timer IDs, keep a DOM
reference, store mutable values between renders.

## 2.6 `useReducer()`

**Purpose:** Manages state using a reducer function. It is useful when
state logic has multiple actions or becomes complex.

``` jsx
import { useReducer } from "react";

const initialState = { count: 0 };

function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };

    case "decrement":
      return { count: state.count - 1 };

    case "reset":
      return initialState;

    default:
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <div>
      <h2>{state.count}</h2>
      <button onClick={() => dispatch({ type: "increment" })}>+</button>
      <button onClick={() => dispatch({ type: "decrement" })}>-</button>
      <button onClick={() => dispatch({ type: "reset" })}>Reset</button>
    </div>
  );
}
```

**Understand it:** - `state` is the current state. - `dispatch` sends an
action. - The reducer receives the current state and action, then
returns the next state. - Do not mutate the existing state; return a new
value.

**Real-life use:** Shopping cart, multi-step form, complex filters,
related state updates.

## 2.7 `useContext()`

**Purpose:** Reads a value from React Context. Context helps share data
with deeply nested components without passing props through every level.

``` jsx
import { createContext, useContext } from "react";

const ThemeContext = createContext("light");

function Page() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  const theme = useContext(ThemeContext);

  return <h2>Current theme: {theme}</h2>;
}
```

**Understand it:** - `createContext` creates a context. - The Provider
supplies a value to its descendants. - `useContext` reads the closest
matching provider's value. - Consumers update when that context value
changes.

**Real-life use:** Theme, authenticated user, language, app-wide
settings.

> Context is not automatically a complete state-management solution.
> Keep context values focused to avoid unnecessary updates.

## 2.8 `useId()`

**Purpose:** Generates a unique ID that is stable across renders. It is
useful for connecting accessibility attributes.

``` jsx
import { useId } from "react";

function EmailField() {
  const id = useId();

  return (
    <div>
      <label htmlFor={id}>Email</label>
      <input id={id} type="email" />
    </div>
  );
}
```

**Real-life use:** Connecting labels, inputs, descriptions, and
accessibility attributes.

> Do not use `useId` to generate list keys. Use stable IDs from your
> data instead.

## 2.9 `useLayoutEffect()`

**Purpose:** Runs after React updates the DOM but before the browser
paints the screen. It is useful when you must measure or synchronously
adjust layout before the user sees it.

``` jsx
import { useLayoutEffect, useRef, useState } from "react";

function Tooltip() {
  const tooltipRef = useRef(null);
  const [height, setHeight] = useState(0);

  useLayoutEffect(() => {
    const measuredHeight = tooltipRef.current.getBoundingClientRect().height;
    setHeight(measuredHeight);
  }, []);

  return (
    <div>
      <div ref={tooltipRef}>Tooltip content</div>
      <p>Tooltip height: {height}px</p>
    </div>
  );
}
```

**Difference from `useEffect`:** - `useEffect` generally runs after the
browser has had a chance to paint. - `useLayoutEffect` runs before paint
and can block painting. - Prefer `useEffect` unless you need to measure
or change layout before paint.

**Real-life use:** Measuring an element, positioning a tooltip,
preventing visual flicker during layout adjustments.

------------------------------------------------------------------------

# 3. Other Built-in React Hooks

The hooks above are commonly used in everyday application development.
React also provides these built-in Hooks:

  -----------------------------------------------------------------------
  Hook                                Simple purpose
  ----------------------------------- -----------------------------------
  `useImperativeHandle`               Customizes what a parent can access
                                      through a ref.

  `useInsertionEffect`                Runs before layout effects; mainly
                                      for CSS-in-JS library authors to
                                      insert styles.

  `useTransition`                     Marks an update as non-urgent so
                                      urgent interactions can stay
                                      responsive.

  `useDeferredValue`                  Lets a part of the UI update using
                                      a deferred version of a value.

  `useSyncExternalStore`              Subscribes to a store outside
                                      React, such as a browser or
                                      third-party store.

  `useActionState`                    Manages the result and pending
                                      state of an Action, often used with
                                      forms.

  `useOptimistic`                     Shows an optimistic UI value while
                                      an Action is in progress.

  `use`                               Reads a resource such as a Promise
                                      or Context during rendering
                                      (subject to its special rules).
  -----------------------------------------------------------------------

Some APIs are intended mainly for library authors or advanced use cases.
Check the official React documentation for the version of React used by
your project.

## 3.1 `useTransition()` -- basic idea

``` jsx
import { useState, useTransition } from "react";

function Example() {
  const [isPending, startTransition] = useTransition();
  const [tab, setTab] = useState("home");

  function selectTab(nextTab) {
    startTransition(() => {
      setTab(nextTab);
    });
  }

  return (
    <>
      <button onClick={() => selectTab("home")}>Home</button>
      <button onClick={() => selectTab("posts")}>Posts</button>
      {isPending && <p>Loading tab...</p>}
      <p>Selected tab: {tab}</p>
    </>
  );
}
```

A transition marks an update as non-urgent. It does not itself fetch
data or make slow code faster.

## 3.2 `useDeferredValue()` -- basic idea

``` jsx
import { useDeferredValue, useState } from "react";

function Search({ items }) {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);

  const results = items.filter((item) =>
    item.toLowerCase().includes(deferredQuery.toLowerCase())
  );

  return (
    <>
      <input value={query} onChange={(event) => setQuery(event.target.value)} />
      {results.map((item) => <p key={item}>{item}</p>)}
    </>
  );
}
```

The input can respond immediately while the expensive results UI uses a
deferred value. It is not a fixed-time debounce.

------------------------------------------------------------------------

# 4. Virtual DOM in React

The **Virtual DOM** is a lightweight JavaScript representation of the UI
React wants to display.

A simple way to understand it:

1.  You write JSX.
2.  React creates an internal representation of the UI.
3.  When state or props change, React renders again to calculate the
    next representation.
4.  React compares the new result with the previous one
    (reconciliation).
5.  React commits the necessary changes to the real DOM.

**Example:**

Before:

``` jsx
<h1>Hello</h1>
<p>Count: 1</p>
```

After state changes:

``` jsx
<h1>Hello</h1>
<p>Count: 2</p>
```

React can update the text that changed rather than replacing the entire
page.

**Important:** The Virtual DOM is a useful mental model, not a promise
that every update is always faster than direct DOM work. Good component
design and avoiding unnecessary work still matter.

# 5. Reconciliation, Diffing, and Batch Updates

## Reconciliation

Reconciliation is the process React uses to figure out how the UI should
change when a component renders again.

## Diffing

Diffing means comparing the previous rendered tree with the next one to
determine what needs to change.

## Keys in lists

Keys help React match list items between renders.

``` jsx
const students = [
  { id: 1, name: "Aman" },
  { id: 2, name: "Riya" },
];

function StudentList() {
  return (
    <ul>
      {students.map((student) => (
        <li key={student.id}>{student.name}</li>
      ))}
    </ul>
  );
}
```

Use stable, unique IDs from your data. Avoid array indexes as keys when
items can be inserted, removed, or reordered.

## Batching

Batching means React groups multiple state updates so it can avoid
unnecessary renders.

``` jsx
function updateProfile() {
  setName("Rohit");
  setAge(25);
  setCity("Delhi");
}
```

React commonly batches these updates when they happen in the same event.
React 18 and later also support automatic batching in more situations,
including many asynchronous callbacks.

------------------------------------------------------------------------

# 6. React Component Lifecycle

A component's lifecycle can be understood in three broad stages:

## 1. Mount

The component is added to the screen for the first time.

``` jsx
useEffect(() => {
  console.log("Component mounted");
}, []);
```

## 2. Update

The component renders again because its state or props changed.

``` jsx
useEffect(() => {
  console.log("Component updated when count changes");
}, [count]);
```

## 3. Unmount

The component is removed from the screen. Cleanup is where you remove
listeners, clear timers, or unsubscribe.

``` jsx
useEffect(() => {
  const timer = setInterval(() => console.log("Tick"), 1000);

  return () => {
    clearInterval(timer);
    console.log("Component cleanup");
  };
}, []);
```

Function components use Hooks such as `useEffect` to synchronize with
external systems. The setup-and-cleanup behavior is more accurate than
thinking of every effect as a direct one-to-one replacement for a class
lifecycle method.

------------------------------------------------------------------------

# 7. React Performance Optimization

Performance optimization means making the app feel fast and avoiding
unnecessary work.

## 7.1 `React.memo()`

Can skip rendering a component when its props have not changed (using
shallow comparison by default).

``` jsx
import { memo } from "react";

const UserCard = memo(function UserCard({ name }) {
  console.log("UserCard rendered");
  return <h2>{name}</h2>;
});
```

## 7.2 `useMemo()`

Caches a calculated value when its dependencies have not changed.

## 7.3 `useCallback()`

Caches a function reference when its dependencies have not changed.

## 7.4 Lazy loading

Load a component only when it is needed.

``` jsx
import { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./Dashboard"));

function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Dashboard />
    </Suspense>
  );
}
```

## 7.5 Other useful practices

-   Keep state close to the components that need it.
-   Use stable keys for lists.
-   Avoid unnecessary state and effects.
-   Split large components into smaller focused components.
-   Optimize images and avoid loading oversized assets.
-   Use pagination or virtualization for very large lists.
-   Measure performance before optimizing; use React DevTools Profiler
    and browser performance tools.

------------------------------------------------------------------------

# 8. Quick Comparison

  -----------------------------------------------------------------------
  Hook                    Main purpose            Causes render when
                                                  updated?
  ----------------------- ----------------------- -----------------------
  `useState`              Store component state   Yes, when state changes

  `useEffect`             Synchronize with        Not by itself; state
                          external systems after  updates inside it can
                          commit                  

  `useCallback`           Cache a function        Not by itself
                          reference               

  `useMemo`               Cache a calculated      Not by itself
                          value                   

  `useRef`                Store a mutable value   No, changing `.current`
                          or DOM reference        does not

  `useReducer`            Manage state with a     Yes, when next state
                          reducer                 changes

  `useContext`            Read context value      Context changes can
                                                  re-render consumers

  `useId`                 Generate stable         No, not by itself
                          accessibility IDs       

  `useLayoutEffect`       Read or adjust layout   Not by itself; state
                          before paint            updates inside it can
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 9. Common Interview Questions

**Q1. What is the difference between `useState` and `useReducer`?**

`useState` is simple and works well for independent state values.
`useReducer` is useful when state updates involve multiple actions or
more complex logic.

**Q2. What is the difference between `useMemo` and `useCallback`?**

`useMemo` caches a calculated value. `useCallback` caches a function.

**Q3. What is the difference between `useEffect` and
`useLayoutEffect`?**

`useEffect` is for synchronizing with external systems without blocking
paint. `useLayoutEffect` runs before paint and is useful for layout
measurement or adjustment.

**Q4. What is the difference between state and ref?**

Changing state schedules a re-render. Changing `ref.current` does not.

**Q5. Why are keys important in React?**

Keys help React identify which list items were added, removed, or moved,
so it can preserve the correct item identity.

**Q6. Does `useEffect` run only once?**

Not always. With an empty dependency array, its setup runs on mount
(with an extra development check in Strict Mode). With dependencies, it
runs after the initial commit and when those dependencies change.
Without a dependency array, it runs after every commit.

**Q7. Does `useMemo` guarantee a value is never recalculated?**

No. It is a performance optimization. React may discard the cached value
in some situations, so code must remain correct without relying on the
cache.

------------------------------------------------------------------------

# 10. Official React Documentation

-   [Built-in React Hooks](https://react.dev/reference/react/hooks)
-   [useState](https://react.dev/reference/react/useState)
-   [useEffect](https://react.dev/reference/react/useEffect)
-   [useCallback](https://react.dev/reference/react/useCallback)
-   [useMemo](https://react.dev/reference/react/useMemo)
-   [useRef](https://react.dev/reference/react/useRef)
-   [useReducer](https://react.dev/reference/react/useReducer)
-   [useContext](https://react.dev/reference/react/useContext)
-   [useId](https://react.dev/reference/react/useId)
-   [useLayoutEffect](https://react.dev/reference/react/useLayoutEffect)
-   [React Performance](https://react.dev/learn/render-and-commit)
-   [Preserving and Resetting
    State](https://react.dev/learn/preserving-and-resetting-state)

## Learning tip

First understand `useState`, `useEffect`, `useRef`, and `useContext`.
Then practise `useReducer`, `useMemo`, and `useCallback`. Finally, learn
the advanced Hooks and performance topics. Build small examples instead
of only memorizing definitions.
