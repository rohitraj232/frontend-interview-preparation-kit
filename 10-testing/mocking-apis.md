# Mocking APIs in Frontend Tests

## 1. What Is API Mocking?

API mocking means replacing a real API response with a controlled fake response during testing. It lets you test frontend behavior without depending on a live backend, network availability, or production data.

Common scenarios:
- API success.
- API error.
- Loading state.
- Empty response.
- Slow response.
- Retry behavior.

## 2. Why Mock APIs?

- Tests are more predictable.
- Tests do not depend on backend uptime.
- Error cases can be reproduced easily.
- Tests avoid creating or changing real data.
- You can verify how the UI responds to different server responses.

## 3. Mock an API Function with Jest

Suppose `api.js` contains:

```js
export async function getCourses() {
  const response = await fetch("/api/courses");

  if (!response.ok) {
    throw new Error("Failed to load courses");
  }

  return response.json();
}
```

Mock the imported API function:

```js
jest.mock("./api", () => ({
  getCourses: jest.fn(),
}));
```

Control the result:

```js
import { getCourses } from "./api";

test("returns courses", async () => {
  getCourses.mockResolvedValue([
    { id: 1, title: "React Basics" },
  ]);

  await expect(getCourses()).resolves.toEqual([
    { id: 1, title: "React Basics" },
  ]);
});
```

## 4. Mock Success and Error Responses

```js
getCourses.mockResolvedValue([
  { id: 1, title: "React Basics" },
]);

getCourses.mockRejectedValue(new Error("Server error"));
```

`mockResolvedValue` creates a fulfilled promise; `mockRejectedValue` creates a rejected promise.

## 5. Mock Fetch Directly

Fetch normally resolves for HTTP responses such as 404 or 500. Your code should check `response.ok` or `response.status`.

```js
global.fetch = jest.fn();

test("fetches courses", async () => {
  fetch.mockResolvedValue({
    ok: true,
    json: async () => [{ id: 1, title: "React Basics" }],
  });

  const response = await fetch("/api/courses");
  const data = await response.json();

  expect(data).toEqual([
    { id: 1, title: "React Basics" },
  ]);
});
```

Restore or reset global mocks between tests so a mocked `fetch` does not affect unrelated tests.

## 6. Test a React Component with a Mocked API

Example component:

```jsx
import { useEffect, useState } from "react";
import { getCourses } from "./api";

export default function CourseList() {
  const [courses, setCourses] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    getCourses()
      .then(setCourses)
      .catch(() => setError("Unable to load courses"))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <p>Loading courses...</p>;
  if (error) return <p role="alert">{error}</p>;
  if (courses.length === 0) return <p>No courses found</p>;

  return (
    <ul>
      {courses.map((course) => (
        <li key={course.id}>{course.title}</li>
      ))}
    </ul>
  );
}
```

Tests:

```jsx
import { render, screen } from "@testing-library/react";
import { getCourses } from "./api";
import CourseList from "./CourseList";

jest.mock("./api", () => ({
  getCourses: jest.fn(),
}));

afterEach(() => {
  jest.clearAllMocks();
});

test("shows courses after a successful response", async () => {
  getCourses.mockResolvedValue([
    { id: 1, title: "React Basics" },
  ]);

  render(<CourseList />);

  expect(await screen.findByText("React Basics")).toBeInTheDocument();
});

test("shows an error after a failed response", async () => {
  getCourses.mockRejectedValue(new Error("Network error"));

  render(<CourseList />);

  expect(await screen.findByRole("alert")).toHaveTextContent(
    "Unable to load courses"
  );
});

test("shows an empty state", async () => {
  getCourses.mockResolvedValue([]);

  render(<CourseList />);

  expect(await screen.findByText("No courses found")).toBeInTheDocument();
});
```

Mock placement and hoisting rules vary between Jest module systems. Use the syntax supported by your project.

## 7. Mocking with Mock Service Worker (MSW)

MSW intercepts network requests and returns mocked responses. Application code can continue using normal Fetch or Axios requests.

Install:

```bash
npm install --save-dev msw
```

Example handler using MSW 2.x:

```js
import { http, HttpResponse } from "msw";

export const handlers = [
  http.get("/api/courses", () => {
    return HttpResponse.json([
      { id: 1, title: "React Basics" },
    ]);
  }),
];
```

Set up a Node server:

```js
import { setupServer } from "msw/node";
import { handlers } from "./handlers";

export const server = setupServer(...handlers);
```

Configure lifecycle hooks:

```js
beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

Override a handler for an error test:

```js
server.use(
  http.get("/api/courses", () => {
    return new HttpResponse(null, { status: 500 });
  })
);
```

These examples use MSW 2.x syntax. Check the documentation if your project uses another major version.

## 8. Which Mocking Approach Should You Use?

| Approach | Best for |
|---|---|
| `jest.fn()` | Mocking a callback or small function |
| `jest.mock()` | Replacing an imported module |
| Mock `fetch` | Focused tests for code directly using Fetch |
| MSW | Testing API integration and UI behavior at the network boundary |

MSW is useful for many component integration tests because real request code runs while the network response is controlled.

## 9. Best Practices

- Test success, error, loading, and empty states.
- Return realistic response structures.
- Keep mock data small and understandable.
- Reset handlers and mocks between tests.
- Avoid depending on a real production API.
- Do not mock so much that the test stops exercising the behavior you care about.
- Test the user's visible result, not only whether an internal API function was called.

## 10. Important API Mocking Interview Questions and Answers

**Q1. What is API mocking?**  
Replacing a real API response with a controlled fake response so frontend behavior can be tested consistently.

**Q2. Why mock APIs in frontend tests?**  
To make tests predictable, independent of backend availability, and able to cover success and failure scenarios.

**Q3. What is `mockResolvedValue()`?**  
It configures a Jest mock function to return a promise that resolves with the supplied value.

**Q4. What is `mockRejectedValue()`?**  
It configures a Jest mock function to return a promise that rejects with the supplied value.

**Q5. Difference between mocking an API module and mocking `fetch`?**  
Module mocking replaces the imported API function. Mocking `fetch` replaces the network function itself.

**Q6. What is MSW?**  
Mock Service Worker intercepts network requests and provides mocked responses while application code uses its normal request logic.

**Q7. Why might MSW be preferable to mocking every API function?**  
It exercises more of the request flow, including URL, method, headers, and response handling, without contacting a real backend.

**Q8. How do you test an API failure?**  
Configure the mock to reject or return an HTTP error response, then assert that the UI shows the expected error state.

**Q9. How do you test a loading state?**  
Keep the mocked request pending, assert that loading UI appears, resolve the request, and then assert the final UI.

**Q10. Difference between an HTTP error and a rejected Fetch promise?**  
Fetch normally resolves for HTTP statuses such as 404 or 500. It rejects for network-level failures or aborts. Check `response.ok` or `response.status` to handle HTTP errors.

**Q11. Why reset mocks after each test?**  
To prevent call history or mock behavior from leaking into other tests.

**Q12. What is an unhandled request in MSW?**  
A request that has no matching handler. Configuring MSW to error on unhandled requests can reveal unexpected network calls.

**Q13. Should frontend tests call the real backend?**  
Most automated component and integration tests should use controlled responses. E2E tests may use a dedicated test environment and test data.

**Q14. How would you test pagination API behavior?**  
Mock different page responses, trigger the next-page action, and verify that expected records and loading states appear.

**Q15. How would you test token-expired behavior?**  
Return a controlled 401 response and verify the intended behavior, such as a session-expired message or redirect to login.

## 11. Official Resources

- https://jestjs.io/docs/mock-functions
- https://mswjs.io/docs/
- https://testing-library.com/docs/react-testing-library/intro/
