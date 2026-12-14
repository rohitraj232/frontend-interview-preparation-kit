# Frontend Testing Scenarios

This guide covers practical scenarios commonly asked in React and frontend developer interviews. Examples use Jest and React Testing Library. Adjust imports and setup for your project's test runner.

## 1. What Should You Test in a React Application?

Focus on user-visible behavior:
- What appears when a component first loads?
- What happens after a button click?
- Does form validation work?
- What happens when an API succeeds or fails?
- Are loading and empty states displayed?
- Does navigation work?
- Are disabled and enabled states correct?
- Does the UI handle edge cases?

Avoid testing private state or implementation details unless there is a strong reason.

## 2. Test a Counter

```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import Counter from "./Counter";

test("increments the counter", async () => {
  const user = userEvent.setup();
  render(<Counter />);

  await user.click(screen.getByRole("button", { name: /increase/i }));

  expect(screen.getByText("Count: 1")).toBeInTheDocument();
});
```

## 3. Test a Form's Required Field

```jsx
function SignupForm() {
  return (
    <form>
      <label htmlFor="name">Name</label>
      <input id="name" required />
      <button type="submit">Sign up</button>
    </form>
  );
}
```

```jsx
test("renders the required name field", () => {
  render(<SignupForm />);

  expect(screen.getByRole("textbox", { name: "Name" })).toBeRequired();
});
```

For custom validation, test the user flow: submit an empty form, verify the error, enter valid data, and verify the error clears.

## 4. Test a Login Form

Typical cases:
- Email and password fields are visible.
- Empty fields show validation messages.
- Invalid email is rejected.
- Password rules are enforced.
- Submit triggers the expected callback.
- Loading disables repeated submission.
- Failed login displays an error.
- Successful login displays the expected result or navigation.

Example:

```jsx
test("submits login credentials", async () => {
  const user = userEvent.setup();
  const onLogin = jest.fn();

  render(<LoginForm onLogin={onLogin} />);

  await user.type(screen.getByLabelText("Email"), "user@example.com");
  await user.type(screen.getByLabelText("Password"), "secret123");
  await user.click(screen.getByRole("button", { name: "Login" }));

  expect(onLogin).toHaveBeenCalledWith({
    email: "user@example.com",
    password: "secret123",
  });
});
```

## 5. Test API Loading, Success, Error, and Empty States

| State | Expected UI |
|---|---|
| Loading | Spinner or loading message |
| Success | API data is visible |
| Error | Helpful error message |
| Empty | No-data message |

Example assertions:

```jsx
expect(screen.getByText("Loading...")).toBeInTheDocument();

expect(await screen.findByText("React Course")).toBeInTheDocument();

expect(await screen.findByRole("alert")).toHaveTextContent("Request failed");

expect(await screen.findByText("No courses found")).toBeInTheDocument();
```

Use a separate test and controlled API response for each state.

## 6. Test Search

Typical cases:
- Search input is visible.
- Typing a query filters the list or triggers the expected request.
- No matches show an empty result message.
- Clearing search restores the list.
- Debounced search waits before making a request.
- Older requests do not overwrite newer results if requests finish out of order.

Example:

```jsx
test("filters courses by search text", async () => {
  const user = userEvent.setup();

  render(
    <CourseSearch
      courses={[
        { id: 1, title: "React Basics" },
        { id: 2, title: "JavaScript Basics" },
      ]}
    />
  );

  await user.type(
    screen.getByRole("textbox", { name: /search/i }),
    "React"
  );

  expect(screen.getByText("React Basics")).toBeInTheDocument();
  expect(screen.queryByText("JavaScript Basics")).not.toBeInTheDocument();
});
```

## 7. Test Pagination

Typical cases:
- First page data appears.
- Next button loads the next page.
- Previous button returns to the previous page.
- Next is disabled on the last page.
- Previous is disabled on the first page.
- Loading appears during page changes.
- Empty pages and API errors are handled.

Example:

```jsx
test("moves to the next page", async () => {
  const user = userEvent.setup();
  render(<PaginatedCourses />);

  await user.click(screen.getByRole("button", { name: /next/i }));

  expect(await screen.findByText("Course on page 2")).toBeInTheDocument();
});
```

## 8. Test a Modal

Typical cases:
- Modal opens after clicking its trigger.
- Modal content is visible.
- Close button closes it.
- Escape closes it if supported.
- Clicking outside closes it if supported.
- Focus is managed accessibly.
- Background interaction is handled correctly if it is a modal dialog.

Example:

```jsx
test("opens and closes the dialog", async () => {
  const user = userEvent.setup();
  render(<DeleteConfirmation />);

  await user.click(screen.getByRole("button", { name: /delete/i }));

  expect(screen.getByRole("dialog")).toBeInTheDocument();

  await user.click(screen.getByRole("button", { name: /cancel/i }));

  expect(screen.queryByRole("dialog")).not.toBeInTheDocument();
});
```

## 9. Test Conditional Rendering

```jsx
function Greeting({ isLoggedIn }) {
  return isLoggedIn ? <p>Welcome back</p> : <p>Please log in</p>;
}
```

```jsx
test("shows login prompt for a logged-out user", () => {
  render(<Greeting isLoggedIn={false} />);

  expect(screen.getByText("Please log in")).toBeInTheDocument();
});
```

Test each meaningful branch, not just one prop value.

## 10. Test Navigation

For components using React Router:
- Render with a router provider.
- Start from a known route.
- Click a navigation link.
- Assert the destination content.
- Test unknown routes if the app defines a not-found page.

A memory router is useful in many unit and integration tests.

## 11. Test Redux Components

- Render with a test Redux store.
- Use a fresh store for each test.
- Trigger UI actions.
- Assert visible state changes.
- Test async thunk loading, success, and rejected states.
- Prefer UI-level assertions over private reducer details when possible.

## 12. Test Disabled Buttons

```jsx
test("disables submit while saving", () => {
  render(<SaveButton isSaving />);

  expect(screen.getByRole("button", { name: /saving/i })).toBeDisabled();
});
```

Also test that the button becomes enabled again when saving finishes.

## 13. Test Error Boundaries

If the app uses an error boundary:
- Render a child that throws during rendering.
- Verify fallback UI appears.
- Verify the fallback provides a recovery action if supported.

React error boundaries catch rendering errors in descendant components; they do not automatically catch every event-handler or asynchronous error.

## 14. Test Accessibility Basics

- Buttons have accessible names.
- Inputs have associated labels.
- Informative images have meaningful alt text.
- Dialogs expose dialog semantics and an accessible name.
- Keyboard users can operate interactive controls.
- Error messages are associated with relevant fields where appropriate.

```jsx
expect(screen.getByRole("button", { name: "Save changes" })).toBeInTheDocument();
expect(screen.getByLabelText("Email address")).toBeInTheDocument();
```

## 15. Test File Upload

Typical cases:
- File input accepts expected file types.
- Selecting a valid file updates the UI.
- Invalid file types show an error.
- File size limits are enforced.
- Upload progress and failure states are handled.

`userEvent.upload()` can simulate selecting a file:

```jsx
const file = new File(["hello"], "notes.txt", { type: "text/plain" });
await user.upload(screen.getByLabelText(/upload file/i), file);
```

## 16. Test Debounced Search

Use fake timers when testing debounce logic. Coordinate fake timers with `userEvent` and promise updates according to the versions in your project.

Test:
- No request before the debounce delay.
- One request after the delay for the latest query.
- Earlier scheduled calls are cancelled or ignored.
- Clearing the input behaves correctly.

## 17. Test a Custom Hook

Use `renderHook` from React Testing Library when testing a hook independently. Prefer testing through a component if that better represents user behavior.

```jsx
import { renderHook, act } from "@testing-library/react";
import { useState } from "react";

function useCounter() {
  const [count, setCount] = useState(0);

  return {
    count,
    increment: () => setCount((value) => value + 1),
  };
}

test("increments hook state", () => {
  const { result } = renderHook(() => useCounter());

  act(() => {
    result.current.increment();
  });

  expect(result.current.count).toBe(1);
});
```

## 18. Unit vs Integration vs End-to-End Testing

| Type | What it checks | Example |
|---|---|---|
| Unit | A small isolated unit | Utility function |
| Integration | Multiple parts working together | Form + validation + API layer |
| End-to-end (E2E) | A full user journey in a browser | Login and purchase a course |

Common tools:
- Unit/integration: Jest or Vitest + React Testing Library.
- E2E: Playwright or Cypress.

## 19. Interview Scenario: How Would You Test an LMS Course Dashboard?

"I would cover the dashboard from the user's point of view. First, I would test the initial loading state. Then I would mock the courses API and test successful data rendering, empty results, and API failure. I would test search, filters, pagination, and course actions such as opening a course. I would also verify disabled states, accessible labels, and repeated interactions. I would use Jest with React Testing Library and MSW for network-level mocking."

## 20. Important Frontend Testing Interview Questions and Answers

**Q1. What do you test in a React component?**  
Visible content, interactions, validation, loading, error, empty, and success states.

**Q2. How do you test a button?**  
Find it by role and accessible name, click with `userEvent`, and verify the visible result or callback.

**Q3. How do you test an API-driven component?**  
Mock the network or API dependency and verify loading, success, empty, and error states.

**Q4. How do you test a form?**  
Enter values through accessible labels, submit, and verify validation messages and submitted data.

**Q5. How do you test search?**  
Type a query and verify filtering or the expected request. Also test no results, clearing, and debounce behavior where applicable.

**Q6. How do you test pagination?**  
Verify the initial page, next/previous navigation, boundary button states, loading, empty results, and failures.

**Q7. How do you test a modal?**  
Verify it opens, exposes dialog semantics, closes through supported actions, and handles keyboard and focus behavior.

**Q8. How do you test conditional rendering?**  
Render the component with inputs that exercise each meaningful condition and assert the correct UI.

**Q9. How do you test Redux-connected components?**  
Wrap them with a fresh test store and Provider, perform user interactions, and assert the resulting UI.

**Q10. What is a flaky test?**  
A test that passes or fails unpredictably, often due to timing, shared state, network dependencies, or order dependence.

**Q11. How do you reduce flaky tests?**  
Control external dependencies, await asynchronous behavior, isolate test state, avoid arbitrary sleeps, and use stable accessible queries.

**Q12. Difference between unit and integration tests?**  
Unit tests focus on one isolated unit. Integration tests check that multiple parts work together.

**Q13. What is E2E testing?**  
It tests a complete user journey through the application, usually in a real browser.

**Q14. Should you test implementation details?**  
Generally no. Tests based on visible behavior are more resilient to refactoring.

**Q15. What is a regression test?**  
A test added to ensure a previously fixed bug does not return.

**Q16. What is a smoke test?**  
A small set of checks that verifies critical application functionality is working.

**Q17. What commonly causes flaky asynchronous tests?**  
Not waiting for updates, arbitrary timeouts, uncontrolled network calls, or shared mutable state.

**Q18. How would you test authentication?**  
Test form validation, pending submission, successful login, invalid credentials, expired sessions, and logout using controlled test responses.

**Q19. How would you test role-based UI?**  
Render with different roles or permissions and verify permitted actions appear while restricted actions are unavailable. Authorization must also be enforced on the server; hiding a button is not security.

**Q20. What is the testing pyramid?**  
A strategy that generally favors many fast unit tests, fewer integration tests, and a smaller number of high-value E2E tests.

## 21. Practical Testing Checklist

- [ ] Utility functions and calculations.
- [ ] Component initial rendering.
- [ ] Props and conditional UI.
- [ ] Button and link interactions.
- [ ] Forms and validation.
- [ ] API loading, success, empty, and error states.
- [ ] Search, filters, and sorting.
- [ ] Pagination and infinite scrolling.
- [ ] Modals and dropdowns.
- [ ] Redux and Context integration.
- [ ] Navigation and not-found behavior.
- [ ] Accessibility and keyboard behavior.
- [ ] Regression tests for fixed bugs.

## 22. Official Resources

- https://testing-library.com/docs/react-testing-library/intro/
- https://jestjs.io/docs/getting-started
- https://playwright.dev/docs/intro
- https://docs.cypress.io/
