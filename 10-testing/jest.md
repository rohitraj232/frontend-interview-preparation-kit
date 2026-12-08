# Jest

## 1. What Is Jest?

Jest is a JavaScript testing framework used to run tests and provide assertions, mocks, spies, and code coverage. It is often used with React Testing Library (RTL): Jest runs tests, while RTL renders components and helps interact with the UI.

Modern projects may use Vitest or another runner. Check your project's setup before copying configuration.

## 2. Installation and Scripts

```bash
npm install --save-dev jest
```

Add scripts to `package.json`:

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  }
}
```

React projects also need a DOM environment such as `jsdom` and suitable JSX transformation/configuration. TypeScript projects may need an additional transformer or compiler setup.

## 3. First Test

`sum.js`:

```js
export function sum(a, b) {
  return a + b;
}
```

`sum.test.js`:

```js
import { sum } from "./sum";

test("adds two numbers", () => {
  expect(sum(2, 3)).toBe(5);
});
```

A test commonly follows Arrange, Act, Assert:
1. Arrange the test data.
2. Act by calling the function or performing an action.
3. Assert the expected result.

## 4. Important Jest Functions

| Function | Purpose |
|---|---|
| `describe()` | Groups related tests |
| `test()` / `it()` | Defines a test |
| `expect()` | Starts an assertion |
| `beforeEach()` | Runs before each test |
| `afterEach()` | Runs after each test |
| `beforeAll()` | Runs once before a test group/file |
| `afterAll()` | Runs once after a test group/file |
| `jest.fn()` | Creates a mock function |
| `jest.spyOn()` | Tracks or replaces an object's method |
| `jest.mock()` | Mocks a module |
| `jest.clearAllMocks()` | Clears mock call history |
| `jest.resetAllMocks()` | Resets mock state and implementations |
| `jest.restoreAllMocks()` | Restores spies to original implementations |

## 5. Common Matchers

```js
expect(value).toBe(10);
expect(object).toEqual({ id: 1 });
expect(value).toBeTruthy();
expect(value).toBeFalsy();
expect(value).toBeNull();
expect(value).toBeDefined();
expect(array).toContain("React");
expect(text).toMatch(/hello/i);
expect(fn).toHaveBeenCalled();
expect(fn).toHaveBeenCalledWith("Rohit");
expect(value).toBeGreaterThan(5);
expect(() => risky()).toThrow("Failed");
```

Use `toBe` for primitive equality or object identity. Use `toEqual` for deep comparison of objects and arrays.

## 6. Testing Asynchronous Code

```js
function getUser() {
  return Promise.resolve({ id: 1, name: "Aman" });
}

test("returns a user", async () => {
  await expect(getUser()).resolves.toEqual({
    id: 1,
    name: "Aman",
  });
});
```

Rejected promise:

```js
function getError() {
  return Promise.reject(new Error("Request failed"));
}

test("handles a rejected promise", async () => {
  await expect(getError()).rejects.toThrow("Request failed");
});
```

Always return or await asynchronous work so Jest knows when the test is complete.

## 7. Mock Functions

A mock records calls and can return a controlled result.

```js
test("calls the callback", () => {
  const onSave = jest.fn();

  onSave("Course A");

  expect(onSave).toHaveBeenCalledTimes(1);
  expect(onSave).toHaveBeenCalledWith("Course A");
});
```

Provide an implementation:

```js
const getPrice = jest.fn(() => 100);
expect(getPrice()).toBe(100);
```

## 8. Mocking Modules

You can replace an imported dependency such as an API client:

```js
jest.mock("./api", () => ({
  getCourses: jest.fn(),
}));
```

Then configure the mock:

```js
import { getCourses } from "./api";

getCourses.mockResolvedValue([
  { id: 1, title: "React Basics" },
]);
```

Mock placement and hoisting behavior vary between CommonJS, Babel, native ESM, and TypeScript setups. Follow the documentation for your module system.

## 9. Setup and Cleanup

```js
describe("example tests", () => {
  beforeEach(() => {
    // Prepare test state
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  test("adds values", () => {
    expect(2 + 2).toBe(4);
  });
});
```

- `clearAllMocks()` clears call history.
- `resetAllMocks()` also resets mock implementations.
- `restoreAllMocks()` restores spies and replaced properties.

## 10. Code Coverage

```bash
npm test -- --coverage
```

Coverage commonly reports:
- Statements: executable statements run.
- Branches: conditional paths taken.
- Functions: functions called.
- Lines: source lines executed.

High coverage does not automatically mean good tests. Assertions and meaningful edge cases matter.

## 11. Important Jest Interview Questions and Answers

**Q1. What is Jest?**  
A JavaScript testing framework used to run tests and provide assertions, mocks, spies, and coverage reports.

**Q2. Difference between `test()` and `it()`?**  
They are aliases and behave the same. Teams choose whichever reads better.

**Q3. What is `describe()`?**  
It groups related tests and organizes test output.

**Q4. What is `expect()`?**  
It starts an assertion that checks whether an actual value matches an expected result.

**Q5. Difference between `toBe()` and `toEqual()`?**  
`toBe()` uses exact equality semantics, including object identity. `toEqual()` deeply compares object and array structures.

**Q6. What is a mock function?**  
A mock records calls and can return controlled values, allowing a test to isolate behavior.

**Q7. Difference between `jest.fn()` and `jest.spyOn()`?**  
`jest.fn()` creates a new mock function. `jest.spyOn()` wraps an existing object's method so calls can be tracked and optionally replaced.

**Q8. Difference between clear, reset, and restore mocks?**  
Clear removes call history; reset also resets mock implementations; restore puts spies back to their original methods.

**Q9. How do you test asynchronous functions?**  
Use `async/await` with `resolves` or `rejects`, and make sure the test returns or awaits the promise.

**Q10. What is code coverage?**  
It reports how much code was exercised, including statements, branches, functions, and lines.

**Q11. Does 100% coverage guarantee bug-free code?**  
No. A line can execute without its behavior being meaningfully verified.

**Q12. Explain Arrange-Act-Assert.**  
Arrange test data, act by executing the behavior, and assert the expected result.

**Q13. What is a snapshot test?**  
It compares rendered output or serialized data against a saved snapshot. Large snapshots can be difficult to review and maintain.

**Q14. Difference between unit and integration testing?**  
Unit tests focus on a small isolated unit. Integration tests verify that multiple parts work together.

**Q15. When should you mock a dependency?**  
When isolation, control over a response, or avoiding an external side effect is important. Avoid unnecessary mocks that make tests unrealistic.

## 12. Official Resources

- https://jestjs.io/docs/getting-started
- https://jestjs.io/docs/expect
- https://jestjs.io/docs/mock-functions
- https://jestjs.io/docs/code-coverage
