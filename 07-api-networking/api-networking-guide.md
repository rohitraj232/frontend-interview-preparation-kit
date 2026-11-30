# API Networking in React.js

A beginner-friendly guide to API networking for React developers, with
simple explanations, practical examples, and interview questions.

> Examples use modern JavaScript and React function components. Demo
> endpoints should be replaced with your backend API endpoints in real
> projects.

## Table of Contents

1.  API Networking Basics
2.  Fetch vs Axios
3.  REST API
4.  Error Handling
5.  Cancellation with AbortController
6.  Pagination
7.  Caching
8.  Retries
9.  Best Practices
10. Interview Questions
11. Practice Tasks
12. Resources

------------------------------------------------------------------------

# 1. API Networking Basics

## What is API networking?

API networking is how a frontend application communicates with a backend
server to send or receive data.

Example in an LMS: 1. A student opens the course page. 2. React sends a
request to the backend. 3. The backend gets course information. 4. The
backend sends a response, often JSON. 5. React displays the courses.

``` text
React UI
   |
   | HTTP request
   v
Backend API
   |
   v
Database
   |
   | Data
   v
Backend API
   |
   | HTTP response
   v
React UI
```

An HTTP request commonly contains a URL, method, headers, and sometimes
a body. An HTTP response commonly contains a status code, headers, and a
response body.

## Common HTTP methods

  Method   Purpose                              Example
  -------- ------------------------------------ ------------------------
  GET      Read data                            Get all courses
  POST     Create data or submit an operation   Create a course
  PUT      Replace a resource                   Replace course details
  PATCH    Partially update a resource          Update course title
  DELETE   Delete a resource                    Delete a course

## Common HTTP status codes

  Status   Meaning
  -------- ------------------------------------------------------
  200      OK -- request succeeded
  201      Created -- resource created
  202      Accepted -- request accepted for processing
  204      No Content -- succeeded with no response body
  400      Bad Request -- invalid request
  401      Unauthorized -- authentication missing or invalid
  403      Forbidden -- user is not allowed
  404      Not Found -- resource does not exist
  409      Conflict -- request conflicts with current state
  422      Unprocessable Content -- request cannot be processed
  429      Too Many Requests -- rate limit exceeded
  500      Internal Server Error
  502      Bad Gateway
  503      Service Unavailable
  504      Gateway Timeout

------------------------------------------------------------------------

# 2. Fetch vs Axios

Both Fetch and Axios send HTTP requests from JavaScript.

## 2.1 What is Fetch API?

Fetch is a browser API for making HTTP requests. It returns a Promise.

### GET request

``` js
async function getUsers() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    // Fetch does not reject just because the server returned 404 or 500.
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const users = await response.json();
    console.log(users);
  } catch (error) {
    console.error("Unable to fetch users:", error);
  }
}

getUsers();
```

### POST request

``` js
async function createUser() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users",
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          name: "Rohit",
          email: "rohit@example.com",
        }),
      }
    );

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}
```

## 2.2 What is Axios?

Axios is an external Promise-based HTTP client. It provides convenient
request configuration, response handling, interceptors, and other
features.

Install it:

``` bash
npm install axios
```

### GET request

``` js
import axios from "axios";

async function getUsers() {
  try {
    const response = await axios.get(
      "https://jsonplaceholder.typicode.com/users"
    );

    console.log(response.data);
  } catch (error) {
    console.error("Unable to fetch users:", error);
  }
}
```

Axios commonly exposes the response body through `response.data`.

### POST request

``` js
import axios from "axios";

async function createUser() {
  try {
    const response = await axios.post(
      "https://jsonplaceholder.typicode.com/users",
      {
        name: "Rohit",
        email: "rohit@example.com",
      }
    );

    console.log(response.data);
  } catch (error) {
    console.error(error);
  }
}
```

## 2.3 Fetch vs Axios comparison

  -----------------------------------------------------------------------
  Feature                 Fetch                   Axios
  ----------------------- ----------------------- -----------------------
  Availability            Built into modern       External package
                          browsers                

  Installation            Not required            `npm install axios`

  JSON response           Call `response.json()`  Commonly
                                                  `response.data`

  HTTP errors             Check `response.ok`     Rejects non-2xx
                          yourself                responses by default

  Interceptors            No built-in Axios-style Supports request and
                          interceptors            response interceptors

  Cancellation            Supports                Supports
                          AbortController         AbortController

  Timeout                 Can use AbortSignal     Has a timeout option
                          timeout features        

  Progress                More manual; streaming  Progress options in
                          APIs may be needed      supported environments
  -----------------------------------------------------------------------

**When to use Fetch:** Simple requests and projects that do not need an
extra dependency.

**When to use Axios:** Projects that benefit from shared configuration,
interceptors, and a consistent HTTP client.

**Interview answer:** Fetch is built into modern browsers, while Axios
is an external HTTP client. Both support Promises and cancellation.
Fetch requires checking `response.ok` for HTTP errors, while Axios
rejects non-2xx responses by default.

------------------------------------------------------------------------

# 3. REST API

## 3.1 What is an API?

API stands for Application Programming Interface. It defines how
software systems communicate. A frontend can request data from a backend
without knowing how the backend stores or processes it.

## 3.2 What is REST API?

REST stands for Representational State Transfer. It is an architectural
style for designing network APIs around resources and standard HTTP
operations.

REST-style APIs commonly: - Identify resources through URLs. - Use HTTP
methods for operations. - Use standard HTTP status codes. - Treat each
request as independent; the request contains the information needed to
process it. - Exchange JSON in many applications.

## 3.3 Example REST endpoints

Imagine a course management application.

  Method   Endpoint            Purpose
  -------- ------------------- ----------------------------
  GET      `/api/courses`      Get all courses
  GET      `/api/courses/10`   Get course 10
  POST     `/api/courses`      Create a course
  PUT      `/api/courses/10`   Replace course 10
  PATCH    `/api/courses/10`   Partially update course 10
  DELETE   `/api/courses/10`   Delete course 10

## 3.4 Example request and response

Request:

``` http
GET /api/courses/10
Accept: application/json
```

Example response:

``` json
{
  "id": 10,
  "title": "React for Beginners",
  "duration": "8 weeks",
  "price": 1999
}
```

## 3.5 What is JSON?

JSON (JavaScript Object Notation) is a text format commonly used to
exchange structured data.

``` json
{
  "name": "Rohit",
  "role": "Frontend Developer",
  "skills": ["React", "Next.js", "JavaScript"]
}
```

## 3.6 What are HTTP headers?

Headers carry metadata about a request or response.

``` js
fetch("/api/profile", {
  headers: {
    "Content-Type": "application/json",
    "Accept": "application/json",
    "Authorization": `Bearer ${token}`,
  },
});
```

`Content-Type` describes the request body format. `Accept` describes
response formats the client can accept. Authentication header formats
depend on the backend.

## 3.7 Authentication vs authorization

-   **Authentication:** Confirms who the user is.
-   **Authorization:** Determines what the user is allowed to do.

Example: Logging in verifies a teacher's identity. Checking whether the
teacher can publish a course is authorization.

## 3.8 What is a Bearer token?

A Bearer token is a credential commonly sent in the Authorization
header.

``` js
fetch("/api/profile", {
  headers: {
    Authorization: `Bearer ${token}`,
  },
});
```

Do not expose private secrets in frontend code. Follow the
authentication design recommended by your backend.

------------------------------------------------------------------------

# 4. API Error Handling

## 4.1 What is API error handling?

It means detecting request failures and responding appropriately.

Common causes: - No internet connection. - Server error. - Invalid
request data. - Expired or missing authentication. - Insufficient
permissions. - Timeout. - Rate limit exceeded.

## 4.2 Error handling with Fetch

``` js
async function getProducts() {
  try {
    const response = await fetch("/api/products");

    if (!response.ok) {
      throw new Error(`Request failed: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    console.error("API error:", error);
    throw error;
  }
}
```

## 4.3 Error handling with Axios

``` js
import axios from "axios";

async function getProducts() {
  try {
    const response = await axios.get("/api/products");
    return response.data;
  } catch (error) {
    if (error.response) {
      // Server responded with a non-2xx status.
      console.error("Status:", error.response.status);
      console.error("Data:", error.response.data);
    } else if (error.request) {
      // Request was sent but no response was received.
      console.error("No response received");
    } else {
      // Request setup or another error.
      console.error("Error:", error.message);
    }

    throw error;
  }
}
```

## 4.4 Loading, success, and error states in React

``` jsx
import { useEffect, useState } from "react";

function ProductList() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function loadProducts() {
      try {
        const response = await fetch("/api/products");

        if (!response.ok) {
          throw new Error("Unable to load products");
        }

        setProducts(await response.json());
      } catch (error) {
        setError(error.message);
      } finally {
        setLoading(false);
      }
    }

    loadProducts();
  }, []);

  if (loading) return <p>Loading products...</p>;
  if (error) return <p role="alert">{error}</p>;
  if (products.length === 0) return <p>No products found.</p>;

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

For production code, consider cancelling the request during effect
cleanup, as shown in the next section.

## 4.5 What are try-catch and finally?

`try-catch` handles exceptions. `finally` runs after the try/catch flow
whether the operation succeeds or fails.

``` js
try {
  await saveData();
} catch (error) {
  console.error(error);
} finally {
  setLoading(false);
}
```

## 4.6 What is an Axios interceptor?

An interceptor runs common logic before a request is sent or after a
response is received.

``` js
import axios from "axios";

const api = axios.create({
  baseURL: "/api",
  timeout: 10000,
});

api.interceptors.request.use((config) => {
  // Add shared request configuration here.
  return config;
});

api.interceptors.response.use(
  (response) => response,
  (error) => {
    // Log or handle common response errors.
    return Promise.reject(error);
  }
);

export default api;
```

Avoid blindly retrying requests or automatically refreshing credentials
without handling concurrency and authentication correctly.

------------------------------------------------------------------------

# 5. Request Cancellation with AbortController

## 5.1 What is AbortController?

`AbortController` is a browser API that can cancel supported
asynchronous operations, including Fetch requests.

It is useful when: - A component unmounts before a request finishes. - A
user changes a search query before the previous request completes. - A
request is no longer needed. - You need a timeout.

## 5.2 Basic Fetch cancellation

``` js
const controller = new AbortController();

fetch("/api/users", {
  signal: controller.signal,
});

// Cancel the request
controller.abort();
```

An aborted Fetch request rejects, usually with an `AbortError`.

## 5.3 Cancel an API request in React

``` jsx
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);
  const [error, setError] = useState("");

  useEffect(() => {
    const controller = new AbortController();

    async function loadUsers() {
      try {
        const response = await fetch("/api/users", {
          signal: controller.signal,
        });

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        setUsers(await response.json());
      } catch (error) {
        if (error.name !== "AbortError") {
          setError(error.message);
        }
      }
    }

    loadUsers();

    return () => controller.abort();
  }, []);

  if (error) return <p>{error}</p>;

  return users.map((user) => <p key={user.id}>{user.name}</p>);
}
```

The cleanup function aborts the request when the component is removed or
before the effect is set up again.

## 5.4 Cancel previous search requests

This example prevents an older search response from replacing results
for a newer query.

``` jsx
import { useEffect, useState } from "react";

function SearchUsers() {
  const [query, setQuery] = useState("");
  const [users, setUsers] = useState([]);

  useEffect(() => {
    if (!query.trim()) {
      setUsers([]);
      return;
    }

    const controller = new AbortController();

    async function search() {
      try {
        const response = await fetch(
          `/api/users?search=${encodeURIComponent(query)}`,
          { signal: controller.signal }
        );

        if (!response.ok) {
          throw new Error("Search failed");
        }

        setUsers(await response.json());
      } catch (error) {
        if (error.name !== "AbortError") {
          console.error(error);
        }
      }
    }

    search();

    return () => controller.abort();
  }, [query]);

  return (
    <div>
      <input
        value={query}
        onChange={(event) => setQuery(event.target.value)}
        placeholder="Search users"
      />
      {users.map((user) => <p key={user.id}>{user.name}</p>)}
    </div>
  );
}
```

For smoother search, combine cancellation with debouncing.

## 5.5 Debounce vs cancellation

-   **Debouncing:** Waits for a pause in user input before starting a
    request.
-   **Cancellation:** Stops a request already in progress, when
    supported.

They solve different problems and can be used together.

------------------------------------------------------------------------

# 6. Pagination

## 6.1 What is pagination?

Pagination divides a large set of records into smaller pages.

Instead of loading 1,000 students at once, the frontend might request 10
or 20 at a time.

Benefits: - Less data transferred at once. - Potentially less rendering
work. - Easier navigation through large datasets. - Better control over
server and network load.

## 6.2 Page-based pagination

A common API pattern:

``` http
GET /api/students?page=1&limit=10
```

Example response:

``` json
{
  "data": [
    { "id": 1, "name": "Aman" },
    { "id": 2, "name": "Riya" }
  ],
  "page": 1,
  "limit": 10,
  "total": 100,
  "totalPages": 10
}
```

The exact response shape depends on the backend.

## 6.3 React pagination example

This assumes the API supports `page` and `limit`, and returns `data` and
`totalPages`.

``` jsx
import { useEffect, useState } from "react";

function StudentList() {
  const [students, setStudents] = useState([]);
  const [page, setPage] = useState(1);
  const [totalPages, setTotalPages] = useState(1);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");

  useEffect(() => {
    const controller = new AbortController();

    async function loadStudents() {
      setLoading(true);
      setError("");

      try {
        const response = await fetch(
          `/api/students?page=${page}&limit=10`,
          { signal: controller.signal }
        );

        if (!response.ok) {
          throw new Error("Unable to load students");
        }

        const result = await response.json();
        setStudents(result.data);
        setTotalPages(result.totalPages);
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

    loadStudents();

    return () => controller.abort();
  }, [page]);

  return (
    <div>
      <h2>Students</h2>
      {loading && <p>Loading...</p>}
      {error && <p role="alert">{error}</p>}

      {!loading && students.map((student) => (
        <p key={student.id}>{student.name}</p>
      ))}

      <button
        disabled={page === 1 || loading}
        onClick={() => setPage((value) => value - 1)}
      >
        Previous
      </button>

      <span> Page {page} of {totalPages} </span>

      <button
        disabled={page === totalPages || loading}
        onClick={() => setPage((value) => value + 1)}
      >
        Next
      </button>
    </div>
  );
}
```

## 6.4 What is offset-based pagination?

Offset pagination uses a starting position and a page size.

``` http
GET /api/students?offset=20&limit=10
```

This requests 10 records starting after the first 20 records.

``` js
const offset = (page - 1) * limit;
```

## 6.5 What is cursor-based pagination?

Cursor pagination uses a marker that identifies where the next set of
records should begin.

``` http
GET /api/students?limit=10&cursor=eyJpZCI6MTAwfQ
```

Example response:

``` json
{
  "data": [],
  "nextCursor": "eyJpZCI6MTEwfQ"
}
```

Cursor pagination is useful for large or frequently changing datasets
because it can avoid some problems caused by shifting offsets.

## 6.6 Page/offset vs cursor pagination

  -----------------------------------------------------------------------
  Page/offset pagination              Cursor pagination
  ----------------------------------- -----------------------------------
  Uses a page number or offset        Uses a cursor token

  Easy to understand and implement    Requires backend cursor support

  Large offsets may become expensive  Can work efficiently with indexed
                                      cursor fields

  Shifting records can affect pages   Often handles changing datasets
                                      more consistently
  -----------------------------------------------------------------------

## 6.7 What is infinite scrolling?

Infinite scrolling loads more data as the user approaches the bottom of
a list.

Common building blocks: - Cursor-based pagination. -
`IntersectionObserver`. - A loading indicator. - Protection against
duplicate requests.

------------------------------------------------------------------------

# 7. Caching

## 7.1 What is API caching?

Caching stores a previously retrieved response or data so it can be
reused instead of repeating the same work.

Benefits: - Faster repeated reads. - Fewer unnecessary network
requests. - Reduced server load. - Better user experience.

## 7.2 Common types of caching

  -----------------------------------------------------------------------
  Type                                Description
  ----------------------------------- -----------------------------------
  Browser HTTP cache                  Stores HTTP responses according to
                                      caching headers and request rules

  CDN cache                           Stores responses closer to users

  In-memory cache                     Stores data in application memory

  Local storage                       Stores data in browser storage
                                      across sessions

  Session storage                     Stores data for the current browser
                                      tab session

  Query-library cache                 Stores and manages server data in
                                      tools such as TanStack Query
  -----------------------------------------------------------------------

Each method has different expiration, invalidation, and security
considerations.

## 7.3 Basic in-memory cache example

``` js
const cache = new Map();

async function getUsers() {
  const cacheKey = "users";

  if (cache.has(cacheKey)) {
    return cache.get(cacheKey);
  }

  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new Error("Unable to fetch users");
  }

  const data = await response.json();
  cache.set(cacheKey, data);

  return data;
}
```

This learning example has no expiration or invalidation. A real cache
needs a policy for freshness and updates.

## 7.4 What is cache invalidation?

Cache invalidation means marking cached data as outdated or removing it
so fresh data can be fetched.

Example: After creating a course, the cached course list may need to be
invalidated.

## 7.5 What is stale data?

Stale data is cached data that may no longer match the latest server
state.

An application must decide whether to reuse it, refresh it, or wait for
fresh data.

## 7.6 What are HTTP cache headers?

The server can send response headers that control caching.

Example:

``` http
Cache-Control: public, max-age=60
```

This allows public caches to reuse the response while it is fresh for 60
seconds. The correct directive depends on whether the response is
public, private, or sensitive.

Other useful headers: - `ETag` - `Last-Modified` - `Expires` -
`Cache-Control`

## 7.7 What is TanStack Query?

TanStack Query (formerly React Query) is a library for fetching,
caching, synchronizing, and updating server state.

Install:

``` bash
npm install @tanstack/react-query
```

Basic example:

``` jsx
import {
  QueryClient,
  QueryClientProvider,
  useQuery,
} from "@tanstack/react-query";

// Create this once, outside the App component.
const queryClient = new QueryClient();

function Users() {
  const { data, isPending, isError } = useQuery({
    queryKey: ["users"],
    queryFn: async () => {
      const response = await fetch("/api/users");

      if (!response.ok) {
        throw new Error("Failed to fetch users");
      }

      return response.json();
    },
  });

  if (isPending) return <p>Loading...</p>;
  if (isError) return <p>Something went wrong</p>;

  return data.map((user) => <p key={user.id}>{user.name}</p>);
}

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Users />
    </QueryClientProvider>
  );
}
```

## 7.8 What is staleTime vs gcTime in TanStack Query?

-   `staleTime`: How long query data is considered fresh. While fresh,
    automatic refetch triggers may not refetch it.
-   `gcTime`: How long inactive query data stays in the cache before it
    can be garbage-collected.

They serve different purposes.

------------------------------------------------------------------------

# 8. Retries

## 8.1 What is retry logic?

Retry logic means attempting a failed request again, usually when the
failure may be temporary.

Possible temporary failures include: - Network interruptions. -
Temporary server unavailability. - Some gateway errors. - Rate limiting,
when the server indicates when to retry.

Do not retry every error. Repeating an invalid request with status 400
will usually not fix it.

## 8.2 Basic retry using Fetch

``` js
async function fetchWithRetry(url, maxRetries = 3) {
  let lastError;

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      const response = await fetch(url);

      if (!response.ok) {
        // Retry only selected temporary HTTP statuses.
        if (![429, 500, 502, 503, 504].includes(response.status)) {
          throw new Error(`Request failed: ${response.status}`);
        }

        throw new Error(`Temporary HTTP error: ${response.status}`);
      }

      return await response.json();
    } catch (error) {
      lastError = error;

      if (attempt === maxRetries) {
        break;
      }

      const delay = 500 * 2 ** attempt;
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }

  throw lastError;
}

// Usage
fetchWithRetry("/api/products", 3)
  .then(console.log)
  .catch(console.error);
```

This is a simplified learning example. A production retry helper should
support cancellation, maximum delay, jitter, and server-provided retry
guidance.

## 8.3 What is exponential backoff?

Exponential backoff increases the wait time between retries.

  Retry      Example wait
  -------- --------------
  First            500 ms
  Second         1,000 ms
  Third          2,000 ms
  Fourth         4,000 ms

This helps avoid sending repeated requests too quickly when a server is
under pressure.

## 8.4 What is jitter?

Jitter adds a random amount to retry delays. It helps prevent many
clients from retrying at exactly the same time.

## 8.5 What is HTTP 429?

HTTP 429 means Too Many Requests. The server is limiting how frequently
a client can send requests.

A server may include a `Retry-After` header. Respect that guidance when
implementing retries.

## 8.6 Should every API request be retried?

No. Avoid automatic retries for: - Invalid requests. - Authentication or
authorization failures that require user action. - Requests that are not
safe to repeat unless the backend supports idempotency. - User-cancelled
requests.

GET requests are generally safe to retry. Be careful with POST requests
that may create duplicate records if the first request succeeded but its
response was lost. Some APIs support idempotency keys to handle this
situation.

------------------------------------------------------------------------

# 9. Best Practices for API Networking in React

1.  Keep API logic separate from UI components as the project grows.
2.  Use reusable API functions or a shared Axios instance.
3.  Handle loading, success, empty, and error states.
4.  Check Fetch response status using `response.ok`.
5.  Cancel obsolete requests when appropriate.
6.  Avoid duplicate requests and stale-response bugs.
7.  Use pagination for large datasets.
8.  Cache server data when it improves the user experience.
9.  Retry only appropriate transient failures.
10. Do not expose private API secrets in frontend code.
11. Do not log access tokens or sensitive user information.
12. Validate data on the backend; frontend validation alone is not
    security.
13. Remember client-exposed environment variables are visible to users.
14. Consider TanStack Query for complex server-state needs.
15. Measure network and rendering performance before optimizing.

## Suggested API folder structure

``` text
src/
│
├── api/
│   ├── axiosInstance.js
│   ├── userApi.js
│   ├── courseApi.js
│   └── studentApi.js
│
├── hooks/
│   ├── useUsers.js
│   └── useCourses.js
│
├── components/
│   └── UserList.jsx
│
└── pages/
    └── UsersPage.jsx
```

Example reusable API function:

``` js
// api/userApi.js
import api from "./axiosInstance";

export async function getUsers() {
  const response = await api.get("/users");
  return response.data;
}
```

Example Axios instance:

``` js
// api/axiosInstance.js
import axios from "axios";

const api = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 10000,
});

export default api;
```

For Next.js, use the appropriate environment-variable convention for the
runtime. Variables exposed to client-side code must not contain secrets.

------------------------------------------------------------------------

# 10. API Networking Interview Questions

## Q1. What is API networking?

Communication between a frontend and backend through requests and
responses.

## Q2. What is the difference between Fetch and Axios?

Fetch is browser-native. Axios is an external HTTP client with features
such as interceptors and convenient error handling.

## Q3. Does Fetch throw an error for a 404 response?

No. Fetch usually resolves with a Response object. Check `response.ok`
or `response.status`.

## Q4. What is REST API?

An architectural style for designing APIs around resources and standard
HTTP operations.

## Q5. Difference between PUT and PATCH?

PUT generally replaces a resource representation. PATCH applies a
partial modification.

## Q6. Difference between 401 and 403?

401 means authentication is missing or invalid. 403 means the server
refuses authorization.

## Q7. What is an interceptor?

Logic that runs before a request or after a response, often used for
shared headers or error handling.

## Q8. What is AbortController?

A browser API used to cancel supported operations, including Fetch
requests.

## Q9. Why cancel API requests in React?

To avoid unnecessary work when a component is removed or a newer request
makes an older one irrelevant.

## Q10. What is pagination?

Dividing a large dataset into smaller pages or chunks.

## Q11. Difference between offset and cursor pagination?

Offset uses a numerical starting position. Cursor pagination uses a
marker that identifies where to continue.

## Q12. What is API caching?

Storing previously retrieved data so it can be reused instead of
repeating a network request.

## Q13. What is cache invalidation?

Marking cached data as outdated or removing it so updated data can be
retrieved.

## Q14. What is retry logic?

Attempting a failed request again when the failure may be temporary.

## Q15. What is exponential backoff?

Increasing the delay between retries, often doubling it after each
attempt.

## Q16. Difference between debounce and throttle?

Debounce waits until events stop for a configured period. Throttle
limits how frequently a function runs.

## Q17. Difference between authentication and authorization?

Authentication verifies identity. Authorization checks permissions.

## Q18. What is CORS?

Cross-Origin Resource Sharing is a browser security mechanism
controlling whether a page can access resources from another origin. The
server must provide appropriate CORS response headers.

## Q19. What is an idempotent HTTP method?

An operation is idempotent if repeating the same request has the same
intended effect as performing it once. GET, PUT, and DELETE are defined
as idempotent by HTTP semantics, although implementation details matter.

## Q20. How do you handle loading and error states in React?

Use state or a server-state library to represent loading, success,
empty, and error conditions. Display suitable UI for each state.

## Q21. Difference between client-side and server-side caching?

Client-side caching stores data in the browser or frontend data layer.
Server-side caching stores reusable results on the server or an
intermediary such as a CDN.

## Q22. What is TanStack Query?

A library for fetching, caching, synchronizing, and updating server
state.

------------------------------------------------------------------------

# 11. Practice Tasks

Try implementing these without copying the examples first.

  -----------------------------------------------------------------------
  Level                   Task                    Concepts
  ----------------------- ----------------------- -----------------------
  Beginner                Fetch and display users Fetch, useEffect,
                                                  useState

  Beginner                Show loading and error  Error handling
                          UI                      

  Beginner                Submit a form to an API POST, controlled inputs

  Beginner                Delete a user           DELETE, state updates

  Intermediate            Search users            Query parameters,
                                                  cancellation

  Intermediate            Add pagination          Page, limit, API
                                                  response

  Intermediate            Implement infinite      Cursor,
                          scrolling               IntersectionObserver

  Intermediate            Create an Axios         Base URL, headers
                          instance                

  Intermediate            Add request/response    Axios
                          interceptors            

  Advanced                Add caching with        Query keys, staleTime
                          TanStack Query          

  Advanced                Add retry with backoff  Retry policy, HTTP
                                                  status

  Advanced                Prevent duplicate       Pending state, request
                          submissions             control
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 12. Useful Resources

## Official documentation

-   [MDN Fetch
    API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
-   [MDN Using
    Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
-   [MDN
    AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
-   [MDN HTTP Request
    Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
-   [MDN HTTP Response Status
    Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
-   [Axios Documentation](https://axios-http.com/docs/intro)
-   [TanStack Query
    Documentation](https://tanstack.com/query/latest/docs/framework/react/overview)
-   [React Documentation](https://react.dev/learn)

------------------------------------------------------------------------

## Final Interview Preparation Tip

For every topic, practise explaining: 1. What it is. 2. Why it is
needed. 3. How it works. 4. A small JavaScript or React example. 5.
Where you would use it in a real application.

Start with Fetch vs Axios, REST API methods, error handling, and
AbortController. Then practise pagination, caching, and retries. These
concepts are useful when building dashboards, LMS platforms, admin
panels, and other data-driven React applications.
