# React Testing Library (RTL)

## 1. What Is React Testing Library?

React Testing Library is a library for testing React components from the user's point of view. It encourages tests that interact with the UI as a user would, rather than checking internal implementation details.

It is commonly used with Jest or Vitest.

## 2. Install

```bash
npm install --save-dev @testing-library/react @testing-library/jest-dom @testing-library/user-event
```

A Jest project also needs a DOM environment such as `jsdom` and suitable JSX/CSS configuration.

Add this to your test setup file:

```js
import "@testing-library/jest-dom";
```

## 3. First Component Test

Component:

```jsx
export default function Greeting() {
  return <h1>Hello, React!</h1>;
}
```

Test:

```jsx
import { render, screen } from "@testing-library/react";
import Greeting from "./Greeting";

test("shows the greeting", () => {
  render(<Greeting />);

  expect(
    screen.getByRole("heading", { name: "Hello, React!" })
  ).toBeInTheDocument();
});
```

## 4. Important RTL Functions

| Function | Purpose |
|---|---|
| `render()` | Renders a component in a test DOM |
| `screen` | Provides queries against the rendered document |
| `fireEvent` | Fires lower-level DOM events |
| `userEvent` | Simulates user interactions more realistically |
| `waitFor()` | Retries an assertion until it passes or times out |
| `within()` | Queries inside a particular element |
| `cleanup()` | Unmounts rendered components; often handled automatically |

Prefer `userEvent` for most user interactions.

## 5. Query Types

| Query | Behavior |
|---|---|
| `getBy...` | Finds an element now; throws if missing or multiple matches |
| `queryBy...` | Returns `null` if missing; useful for absence checks |
| `findBy...` | Returns a promise and waits for an element to appear |

```jsx
screen.getByRole("button", { name: "Save" });
screen.queryByText("Error message");
await screen.findByText("Course loaded");
```

## 6. Query Priority

Prefer queries that reflect how users and assistive technologies identify elements:

1. `getByRole`
2. `getByLabelText`
3. `getByPlaceholderText`
4. `getByText`
5. `getByDisplayValue`
6. `getByAltText`
7. `getByTitle`
8. `getByTestId` when semantic queries are not practical

```jsx
screen.getByRole("button", { name: /submit/i });
screen.getByLabelText("Email address");
screen.getByAltText("Course thumbnail");
```

## 7. Test User Interactions

Component:

```jsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount((value) => value + 1)}>
        Increase
      </button>
    </div>
  );
}
```

Test:

```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import Counter from "./Counter";

test("increases the count when clicked", async () => {
  const user = userEvent.setup();
  render(<Counter />);

  await user.click(screen.getByRole("button", { name: "Increase" }));

  expect(screen.getByText("Count: 1")).toBeInTheDocument();
});
```

## 8. Test Forms

```jsx
function LoginForm({ onSubmit }) {
  return (
    <form
      onSubmit={(event) => {
        event.preventDefault();
        onSubmit(event.currentTarget.email.value);
      }}
    >
      <label htmlFor="email">Email</label>
      <input id="email" name="email" type="email" />
      <button type="submit">Login</button>
    </form>
  );
}
```

```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import LoginForm from "./LoginForm";

test("submits the entered email", async () => {
  const user = userEvent.setup();
  const onSubmit = jest.fn();

  render(<LoginForm onSubmit={onSubmit} />);

  await user.type(
    screen.getByRole("textbox", { name: "Email" }),
    "test@example.com"
  );
  await user.click(screen.getByRole("button", { name: "Login" }));

  expect(onSubmit).toHaveBeenCalledWith("test@example.com");
});
```

## 9. Test Async UI

Use `findBy...` when waiting for an element to appear:

```jsx
test("shows loaded data", async () => {
  render(<CourseList />);

  expect(await screen.findByText("React Basics")).toBeInTheDocument();
});
```

Use `waitFor` when an assertion needs retrying and is not simply waiting for an element:

```jsx
await waitFor(() => {
  expect(onLoaded).toHaveBeenCalled();
});
```

Do not wrap every interaction in `waitFor`; use the appropriate async query or interaction helper.

## 10. Test Elements That Disappear

```jsx
expect(screen.queryByText("Loading...")).not.toBeInTheDocument();
```

Use `queryBy...` for absence assertions because `getBy...` throws when an element is missing.

## 11. Test Props

```jsx
function UserCard({ name }) {
  return <h2>{name}</h2>;
}

test("renders the name from props", () => {
  render(<UserCard name="Aman" />);

  expect(screen.getByRole("heading", { name: "Aman" })).toBeInTheDocument();
});
```

## 12. Test Context or Redux Components

Create a reusable custom render helper that wraps the component with required providers:

```jsx
import { render } from "@testing-library/react";
import { Provider } from "react-redux";
import { store } from "../store";

export function renderWithProviders(ui, options = {}) {
  return render(
    <Provider store={store}>{ui}</Provider>,
    options
  );
}
```

For tests that need clean state, create a fresh store per test rather than sharing a mutated store.

## 13. Best Practices

- Test visible behavior, not component state or private implementation.
- Prefer accessible roles and labels.
- Use `userEvent` for normal user actions.
- Use `findBy...` for elements that appear asynchronously.
- Use `queryBy...` to verify absence.
- Keep tests independent.
- Avoid unnecessary snapshots and test IDs.
- Cover loading, success, empty, and error states.

## 14. Important RTL Interview Questions and Answers

**Q1. What is React Testing Library?**  
A library for testing React components by interacting with the rendered UI in ways similar to real users.

**Q2. What is the main principle of RTL?**  
Test observable behavior rather than internal implementation details.

**Q3. Difference between `getBy`, `queryBy`, and `findBy`?**  
`getBy` finds an element immediately or throws. `queryBy` returns `null` if absent. `findBy` waits asynchronously for an element.

**Q4. Difference between `fireEvent` and `userEvent`?**  
`fireEvent` dispatches a specific DOM event. `userEvent` simulates higher-level user interactions, often including a sequence of events.

**Q5. What is `screen`?**  
It provides query methods that search the document rendered by RTL.

**Q6. Why prefer `getByRole`?**  
It reflects accessibility roles and encourages accessible UI.

**Q7. When do you use `waitFor`?**  
When an assertion must be retried until asynchronous behavior completes. For waiting for an element, prefer `findBy...`.

**Q8. How do you test a button click?**  
Render the component, find the button by role and accessible name, click it with `userEvent`, and assert the visible result or callback.

**Q9. How do you test that an element is absent?**  
Use `queryBy...` and assert that the result is not in the document.

**Q10. How do you test a form?**  
Find fields by label, type values, submit, and verify the visible response or submitted callback.

**Q11. Should you test React component state directly?**  
Usually no. Test the visible behavior caused by state changes.

**Q12. How do you test a component that uses Redux?**  
Render it with a real test store and Redux Provider. Prefer a fresh store per test.

**Q13. What is a custom render function?**  
A helper that wraps components with providers such as Redux, Router, or Context.

**Q14. What is `jest-dom`?**  
It adds readable DOM matchers such as `toBeInTheDocument()` and `toBeVisible()`.

**Q15. What should a component test cover?**  
Relevant user-visible states and interactions, including initial, success, loading, empty, validation, and error states.

## 15. Official Resources

- https://testing-library.com/docs/react-testing-library/intro/
- https://testing-library.com/docs/queries/about/
- https://testing-library.com/docs/user-event/intro/
- https://github.com/testing-library/jest-dom
