# JavaScript Bundle Optimization

## 1. What Is a JavaScript Bundle?

A bundle is a file (or set of files) containing JavaScript and related code that the browser downloads and executes for an application.

A large bundle can increase:
- Download time.
- JavaScript parsing and execution time.
- Main-thread work.
- Time before the page becomes interactive.

## 2. Common Bundle Optimization Techniques

### Remove unused code (tree shaking)

Tree shaking removes unused exports when the bundler can safely determine that they are not needed.

```js
// utils.js
export function formatDate(date) {
  return new Date(date).toLocaleDateString();
}

export function unusedHelper() {
  return "Not needed";
}
```

```js
import { formatDate } from "./utils";
```

With a compatible production build, unused exports may be removed.

### Use code splitting

Split large features and routes into separate chunks. See `code-splitting.md`.

### Avoid unnecessary dependencies

Before installing a large library:
- Check whether the feature can be implemented simply.
- Import only the functions you need when supported.
- Check the package's size and alternatives.

### Minification

Minification removes unnecessary characters such as whitespace and comments and may shorten identifiers. Production build tools commonly do this automatically.

### Remove duplicate dependencies

Inspect dependency trees and bundle reports to find multiple versions of the same package.

### Load non-critical code later

Use dynamic imports for features that are not needed on initial page load.

## 3. Analyze Bundle Size

For a Vite project, a bundle visualizer can help inspect generated chunks.

```bash
npm install -D rollup-plugin-visualizer
```

Configure the plugin in `vite.config.js` according to its documentation, then run a production build and inspect the generated report.

For Next.js, use the official bundle analyzer setup for your installed Next.js version.

## 4. Example: Avoid Importing a Whole Utility Library

Prefer a targeted import when the package supports it:

```js
// Prefer a specific function import when supported by the library
import debounce from "lodash/debounce";
```

The exact import style and tree-shaking behavior depend on the package and build setup.

## 5. Measure Before and After

Compare:
- Total JavaScript transferred.
- Largest chunk size.
- Initial route resources.
- Parse/evaluation time in DevTools.
- Real-user INP and loading metrics.

A smaller bundle is not automatically a faster experience if it creates excessive requests or delays important code.

## 6. Common Mistakes

- Optimizing development bundle size instead of production output.
- Importing large charting, date, or editor libraries on every route.
- Adding many tiny chunks without measuring.
- Removing code that is actually required.
- Treating gzip size as the only performance metric.

## 7. Interview Questions

**Q1. What is tree shaking?**  
It is the removal of unused code during bundling, when the module format and build tooling allow it.

**Q2. What is minification?**  
It reduces source-file size by removing unnecessary characters and applying safe transformations.

**Q3. How do you find a large dependency?**  
Use a bundle analyzer or build report to inspect which packages contribute most to the output.

**Q4. What is the difference between bundle size and transfer size?**  
Bundle size may refer to the generated file size. Transfer size is the amount sent over the network, often smaller due to compression such as gzip or Brotli.

## 8. Official Resources

- https://webpack.js.org/guides/tree-shaking/
- https://vite.dev/guide/build
- https://nextjs.org/docs/app/guides/package-bundling
