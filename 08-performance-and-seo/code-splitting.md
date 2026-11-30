# Code Splitting

## 1. What Is Code Splitting?

Code splitting divides a large JavaScript bundle into smaller chunks. Instead of downloading all application code at once, the browser can load the code required for the current page or feature.

## 2. Why Is It Important?

- Reduces the initial JavaScript download.
- Can improve initial loading and interactivity.
- Avoids loading code for features a user never opens.
- Helps large applications scale.

## 3. Static Imports

A normal static import is included in the dependency graph during the build.

```jsx
import Dashboard from "./Dashboard";

function App() {
  return <Dashboard />;
}
```

## 4. Dynamic Imports in React

Use `React.lazy()` to load a component when it is first rendered.

```jsx
import { lazy, Suspense } from "react";

const Analytics = lazy(() => import("./Analytics"));

function App() {
  return (
    <Suspense fallback={<p>Loading analytics...</p>}>
      <Analytics />
    </Suspense>
  );
}
```

## 5. Route-Based Code Splitting

Load page components separately so a user does not need every route's JavaScript immediately.

```jsx
const Profile = lazy(() => import("./pages/Profile"));
const Reports = lazy(() => import("./pages/Reports"));
```

Route-based splitting is often a good starting point for larger applications.

## 6. Component-Based Code Splitting

A heavy chart, editor, map, or modal can be loaded only when the user opens that feature.

```jsx
import { lazy, Suspense, useState } from "react";

const RichTextEditor = lazy(() => import("./RichTextEditor"));

function ArticlePage() {
  const [showEditor, setShowEditor] = useState(false);

  return (
    <>
      <button onClick={() => setShowEditor(true)}>Edit article</button>

      {showEditor && (
        <Suspense fallback={<p>Loading editor...</p>}>
          <RichTextEditor />
        </Suspense>
      )}
    </>
  );
}
```

## 7. Dynamic Import for a Library

A large library can sometimes be imported only when a user requests the relevant feature.

```jsx
async function exportReport(data) {
  const { default: jsPDF } = await import("jspdf");
  const pdf = new jsPDF();
  pdf.text("Report", 10, 10);
  pdf.save("report.pdf");
}
```

Use this approach only when the library supports the import pattern and the feature is not needed during initial rendering.

## 8. Code Splitting in Next.js

Next.js automatically splits code by route. You can use `next/dynamic` for selected components:

```jsx
"use client";

import dynamic from "next/dynamic";

const Map = dynamic(() => import("./Map"), {
  loading: () => <p>Loading map...</p>,
});

export default function LocationPage() {
  return <Map />;
}
```

## 9. Code Splitting vs Lazy Loading

| Code splitting | Lazy loading |
|---|---|
| Divides code into chunks | Delays loading until needed |
| Build/bundling strategy | Loading strategy |
| Can be used without lazy loading | Often uses split chunks |

## 10. Best Practices

- Start with route-based splitting.
- Split large, optional features.
- Keep loading placeholders stable to avoid layout shifts.
- Avoid creating too many tiny chunks.
- Inspect actual bundle output before optimizing.
- Measure performance before and after changes.

## 11. Interview Questions

**Q1. What is code splitting?**  
It divides application code into smaller chunks so the browser does not need to download the entire application at once.

**Q2. How does React support code splitting?**  
React provides `lazy()` and `Suspense` for loading components dynamically.

**Q3. What is route-based code splitting?**  
Each route or page can have its own JavaScript chunk, which is loaded when that route is visited.

**Q4. Does code splitting always improve performance?**  
No. It can add extra requests and loading boundaries. Split meaningful chunks and measure the result.

## 12. Official Resources

- https://react.dev/reference/react/lazy
- https://webpack.js.org/guides/code-splitting/
- https://nextjs.org/docs/app/guides/lazy-loading
