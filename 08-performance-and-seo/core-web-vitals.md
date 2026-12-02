# Core Web Vitals

## 1. What Are Core Web Vitals?

Core Web Vitals are Google's user-experience metrics used to understand how quickly a page loads, how stable its layout is, and how quickly it responds to user interactions.

The three main Core Web Vitals are:

| Metric | Measures | Good |
|---|---|---:|
| LCP (Largest Contentful Paint) | Loading performance | 2.5 seconds or less |
| INP (Interaction to Next Paint) | Interaction responsiveness | 200 ms or less |
| CLS (Cumulative Layout Shift) | Visual stability | 0.1 or less |

These thresholds are evaluated at the 75th percentile of page visits, split between mobile and desktop.

## 2. Why Do They Matter?

- A fast page helps users find content sooner.
- Responsive interactions make the interface feel reliable.
- Stable layouts prevent users from clicking the wrong element.
- Good page experience can support SEO, but Core Web Vitals are not a guarantee of higher rankings.

## 3. How to Measure Them

- **PageSpeed Insights:** field data and lab diagnostics.
- **Chrome DevTools:** performance recordings and Lighthouse.
- **Google Search Console:** Core Web Vitals reports for eligible sites.
- **web-vitals library:** collect real-user measurements.

Example:

```bash
npm install web-vitals
```

```js
import { onCLS, onINP, onLCP } from "web-vitals";

onCLS(console.log);
onINP(console.log);
onLCP(console.log);
```

## 4. How to Improve Them

### Improve LCP
- Optimize the main hero image.
- Avoid slow server responses.
- Preload only critical resources when appropriate.
- Reduce render-blocking CSS and JavaScript.

### Improve INP
- Keep event handlers small.
- Break up long JavaScript tasks.
- Avoid unnecessary component re-renders.
- Defer non-essential work.

### Improve CLS
- Set image width and height or use `aspect-ratio`.
- Reserve space for ads, embeds, and dynamically loaded content.
- Avoid inserting content above existing content.
- Use stable font-loading strategies.

## 5. Interview Questions

**Q1. What are Core Web Vitals?**  
They are Google's key metrics for loading performance (LCP), interaction responsiveness (INP), and visual stability (CLS).

**Q2. What are the current Core Web Vitals?**  
LCP, INP, and CLS. INP replaced FID as a Core Web Vital in March 2024.

**Q3. What is the recommended LCP threshold?**  
2.5 seconds or less, measured at the 75th percentile.

**Q4. Does a good Lighthouse score guarantee good field metrics?**  
No. Lighthouse is a lab test under controlled conditions. Field data reflects real users, devices, and networks.

## 6. Official Resources

- https://web.dev/articles/vitals
- https://pagespeed.web.dev/
- https://developer.chrome.com/docs/devtools/performance/
