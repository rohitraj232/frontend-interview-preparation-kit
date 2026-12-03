# Lazy Loading

## 1. What Is Lazy Loading?

Lazy loading means loading a resource only when it is needed, often when it is close to entering the user's viewport.

It is commonly used for:
- Images below the fold.
- Videos and iframes.
- Large React components.
- Routes that users may not visit immediately.

## 2. Why Use Lazy Loading?

- Reduces initial network requests.
- Can reduce the amount of data downloaded on first load.
- Improves initial page loading when non-critical resources are deferred.
- Helps pages with many images or heavy components.

## 3. Native Image Lazy Loading

Use the browser's built-in `loading="lazy"` attribute for off-screen images.

```html
<img
  src="/course-thumbnail.webp"
  alt="Course thumbnail"
  width="640"
  height="360"
  loading="lazy"
/>
```

Do not lazy-load the main above-the-fold hero/LCP image. It should usually load eagerly, and may benefit from high fetch priority.

## 4. Lazy Loading in React

React provides `lazy()` and `Suspense` for loading components when they are first rendered.

```jsx
import { lazy, Suspense } from "react";

const Reports = lazy(() => import("./Reports"));

function App() {
  return (
    <Suspense fallback={<p>Loading reports...</p>}>
      <Reports />
    </Suspense>
  );
}

export default App;
```

The component is loaded through a separate JavaScript chunk when it is needed.

## 5. Lazy Loading a Route

With React Router:

```jsx
import { lazy, Suspense } from "react";
import { BrowserRouter, Routes, Route } from "react-router-dom";

const Dashboard = lazy(() => import("./pages/Dashboard"));
const Settings = lazy(() => import("./pages/Settings"));

function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<p>Loading page...</p>}>
        <Routes>
          <Route path="/dashboard" element={<Dashboard />} />
          <Route path="/settings" element={<Settings />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  );
}
```

## 6. Lazy Loading in Next.js

In the App Router, use `next/dynamic` for client-side component lazy loading when it is useful.

```jsx
"use client";

import dynamic from "next/dynamic";

const HeavyChart = dynamic(() => import("./HeavyChart"), {
  loading: () => <p>Loading chart...</p>,
});

export default function Dashboard() {
  return <HeavyChart />;
}
```

Next.js also optimizes images through its `next/image` component. Choose loading behavior based on whether an image is initially visible.

## 7. Lazy Loading vs Eager Loading

| Lazy loading | Eager loading |
|---|---|
| Loads when needed | Starts loading immediately |
| Useful for off-screen content | Useful for critical visible content |
| Can reduce initial downloads | Can make important content available sooner |

## 8. Common Mistakes

- Lazy-loading the hero image and delaying LCP.
- Forgetting image dimensions and causing CLS.
- Adding lazy loading to tiny, critical assets without a reason.
- Using too many loading fallbacks that cause layout shifts.
- Assuming lazy loading automatically improves every page.

## 9. Interview Questions

**Q1. What is lazy loading?**  
It is a technique that delays loading non-critical resources until they are needed.

**Q2. How do you lazy-load a React component?**  
Use `React.lazy()` with `Suspense`.

**Q3. Should all images use `loading="lazy"`?**  
No. Images visible immediately, especially the LCP image, should generally not be lazy-loaded.

**Q4. What is the difference between lazy loading and code splitting?**  
Code splitting creates separate bundles or chunks. Lazy loading controls when a resource or chunk is requested. They are often used together.

## 10. Official Resources

- https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/Lazy_loading
- https://react.dev/reference/react/lazy
- https://nextjs.org/docs/app/guides/lazy-loading
