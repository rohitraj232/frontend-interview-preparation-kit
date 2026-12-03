# LCP, FCP, CLS, and INP

## 1. FCP — First Contentful Paint

FCP measures the time from navigation until the browser renders the first piece of DOM content, such as text, an image, or an SVG.

- Good: 1.8 seconds or less.
- Needs improvement: 1.8–3 seconds.
- Poor: more than 3 seconds.

**Example:** A user opens a page and sees the site logo or heading. That first visible content contributes to FCP.

How to improve FCP:
- Reduce server response time.
- Remove unnecessary render-blocking resources.
- Minify and optimize CSS.
- Use efficient font loading.
- Avoid large synchronous scripts in the document head.

## 2. LCP — Largest Contentful Paint

LCP measures when the largest visible image or text block in the viewport finishes rendering.

- Good: 2.5 seconds or less.
- Needs improvement: 2.5–4 seconds.
- Poor: more than 4 seconds.

Common LCP elements:
- Hero images.
- Large banner images.
- Main page headings or text blocks.

How to improve LCP:
- Compress and correctly size the hero image.
- Prefer modern formats such as WebP or AVIF when supported.
- Do not lazy-load the main above-the-fold LCP image.
- Use `fetchpriority="high"` for an important image when appropriate.
- Improve backend response time and critical CSS delivery.

```jsx
<img
  src="/hero.webp"
  alt="Learning dashboard"
  width="1200"
  height="600"
  fetchPriority="high"
/>
```

## 3. CLS — Cumulative Layout Shift

CLS measures unexpected movement of visible page elements during the page's lifetime.

- Good: 0.1 or less.
- Needs improvement: 0.1–0.25.
- Poor: more than 0.25.

Example: A user is about to click a button, but an image loads above it and pushes the button down.

How to improve CLS:
- Add image dimensions.
- Reserve space for advertisements and embeds.
- Avoid inserting banners above existing content.
- Use CSS transforms for animations instead of properties that trigger layout changes.
- Load fonts carefully to reduce text reflow.

```css
.course-thumbnail {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}
```

## 4. INP — Interaction to Next Paint

INP measures the responsiveness of a page to user interactions throughout a visit. It considers interaction latency and reports a representative slow interaction.

- Good: 200 ms or less.
- Needs improvement: 200–500 ms.
- Poor: more than 500 ms.

Examples of interactions:
- Clicking a menu button.
- Typing into a search field.
- Selecting a tab.
- Opening a modal.

How to improve INP:
- Reduce long JavaScript tasks.
- Keep event handlers lightweight.
- Split expensive work into smaller tasks.
- Avoid unnecessary rendering.
- Use web workers for suitable CPU-heavy work.
- Defer non-critical scripts.

## 5. Quick Comparison

| Metric | Full form | Focus |
|---|---|---|
| FCP | First Contentful Paint | First visible content |
| LCP | Largest Contentful Paint | Main visible content |
| CLS | Cumulative Layout Shift | Layout stability |
| INP | Interaction to Next Paint | Interaction responsiveness |

Remember: FCP is useful for diagnosing loading, but it is not one of the three current Core Web Vitals. The current Core Web Vitals are LCP, INP, and CLS.

## 6. Interview Questions

**Q1. Difference between FCP and LCP?**  
FCP records when the first content appears. LCP records when the largest relevant content element appears.

**Q2. What causes CLS?**  
Images without reserved dimensions, late-loading ads, dynamically inserted content, and font swaps can cause unexpected layout movement.

**Q3. What replaced FID?**  
INP replaced First Input Delay (FID) as a Core Web Vital in March 2024.

**Q4. How can you debug these metrics?**  
Use PageSpeed Insights, Lighthouse, Chrome DevTools, and real-user monitoring with the `web-vitals` library.

## 7. Official Resources

- https://web.dev/articles/lcp
- https://web.dev/articles/fcp
- https://web.dev/articles/cls
- https://web.dev/articles/inp
