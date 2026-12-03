# Technical SEO

## 1. What Is Technical SEO?

Technical SEO focuses on making a website easy for search engines to discover, crawl, render, and understand.

It does not replace useful content or quality backlinks. It helps search engines access and interpret the content correctly.

## 2. Important Technical SEO Elements

### Page titles

Each important page should have a clear, descriptive, unique title.

```html
<title>Frontend Development Courses | Example Academy</title>
```

### Meta descriptions

Write a useful summary for each important page. Search engines may choose to show a different snippet.

```html
<meta
  name="description"
  content="Learn frontend development with practical React and JavaScript courses."
/>
```

### Heading structure

Use headings to organize page content. A clear hierarchy helps users and search engines understand the page.

```html
<h1>Frontend Development Courses</h1>
<h2>React Courses</h2>
<h3>React for Beginners</h3>
```

### Semantic HTML

Use meaningful elements such as `header`, `nav`, `main`, `section`, `article`, and `footer` where appropriate.

### Sitemap

An XML sitemap lists canonical URLs that you want search engines to discover.

Common location:

```text
https://example.com/sitemap.xml
```

A sitemap helps discovery; it does not guarantee indexing.

### Robots.txt

The `robots.txt` file gives crawling instructions to compliant crawlers.

Common location:

```text
https://example.com/robots.txt
```

Do not use robots.txt as a way to securely hide private pages. It is public and is not an access-control mechanism.

### Canonical URL

A canonical tag indicates the preferred URL for duplicate or very similar pages.

```html
<link rel="canonical" href="https://example.com/courses/react" />
```

Make sure the canonical URL is correct and points to an indexable page.

### Mobile friendliness and HTTPS

- Use responsive layouts.
- Make content readable on small screens.
- Ensure the site uses HTTPS.
- Avoid intrusive behavior that blocks the main content.

### Structured data

Structured data helps describe page content in a machine-readable format. Use a schema type that accurately matches the page and follow Google's guidelines. Structured data does not guarantee a rich result.

## 3. Technical SEO in Next.js App Router

Next.js supports metadata through the Metadata API.

```jsx
// app/courses/page.js
export const metadata = {
  title: "Frontend Courses | Example Academy",
  description: "Explore practical frontend development courses.",
};

export default function CoursesPage() {
  return <main><h1>Frontend Courses</h1></main>;
}
```

You can also generate metadata dynamically when page metadata depends on route data.

Next.js supports sitemap and robots files through special metadata file conventions, such as:
- `app/sitemap.js`
- `app/robots.js`

Check the documentation for the exact APIs supported by your installed version.

## 4. Crawlability and Indexability

- **Crawling:** a search engine bot discovers and fetches a URL.
- **Indexing:** the search engine processes and may include the page in its index.
- **Ranking:** the search engine orders eligible results for a query.

A page can be crawlable but not indexed. Indexing is not guaranteed.

Check:
- HTTP status codes.
- `noindex` directives.
- Canonical tags.
- Internal links.
- Sitemap coverage.
- Robots rules.
- Whether important content is available to search engines.

## 5. Common HTTP Status Codes for SEO

| Status | Meaning | Typical use |
|---|---|---|
| 200 | OK | Page is available |
| 301 | Permanent redirect | URL permanently moved |
| 302 | Temporary redirect | URL temporarily moved |
| 404 | Not found | Resource does not exist |
| 410 | Gone | Resource intentionally removed |
| 5xx | Server error | Server failed to handle request |

Use redirects carefully and avoid redirect chains.

## 6. Technical SEO Checklist

- [ ] Unique, descriptive page titles.
- [ ] Helpful meta descriptions.
- [ ] One clear main heading per page where appropriate.
- [ ] Semantic HTML.
- [ ] Responsive mobile layout.
- [ ] HTTPS enabled.
- [ ] Correct canonical URLs.
- [ ] XML sitemap available and submitted where appropriate.
- [ ] Robots.txt configured correctly.
- [ ] No accidental `noindex` on important pages.
- [ ] Broken links and redirect chains checked.
- [ ] Important pages connected through internal links.
- [ ] Images have descriptive alt text where useful.
- [ ] Structured data is valid and accurate.
- [ ] Core Web Vitals monitored.

## 7. Useful Tools

- Google Search Console
- PageSpeed Insights
- Lighthouse
- Chrome DevTools
- Rich Results Test
- Schema Markup Validator

## 8. Interview Questions

**Q1. What is technical SEO?**  
It improves the technical setup of a website so search engines can discover, crawl, render, and understand its pages.

**Q2. What is the difference between crawling and indexing?**  
Crawling is fetching and discovering pages. Indexing is processing and potentially storing them in a search engine's index.

**Q3. What is a canonical tag?**  
It signals the preferred URL among duplicate or similar pages.

**Q4. What is the purpose of robots.txt?**  
It provides crawling instructions to compliant crawlers. It does not protect private content.

**Q5. What is an XML sitemap?**  
It lists URLs that a site wants search engines to discover. It does not guarantee indexing.

**Q6. How do you add SEO metadata in Next.js?**  
Use the Metadata API, such as an exported `metadata` object or `generateMetadata` for dynamic metadata.

## 9. Official Resources

- https://developers.google.com/search/docs/fundamentals/seo-starter-guide
- https://developers.google.com/search/docs/crawling-indexing/robots/intro
- https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls
- https://nextjs.org/docs/app/getting-started/metadata-and-og-images
