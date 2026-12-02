# Image Optimization

## 1. Why Is Image Optimization Important?

Images often make up a large part of a webpage's downloaded data. Large or poorly delivered images can slow loading and negatively affect LCP.

Image optimization aims to deliver the right image format, dimensions, quality, and loading priority for each use case.

## 2. Choose the Right Format

| Format | Good use cases |
|---|---|
| JPEG | Photographs and complex images |
| PNG | Transparency or lossless graphics |
| WebP | General web images with good compression |
| AVIF | High-efficiency image compression where supported |
| SVG | Logos, icons, and vector graphics |

Choose based on browser support, image content, and quality requirements.

## 3. Resize Images

Do not serve a 3000-pixel-wide image when the layout displays it at 400 pixels.

Provide responsive image candidates using `srcset` and `sizes`:

```html
<img
  src="/course-800.webp"
  srcset="/course-400.webp 400w, /course-800.webp 800w, /course-1200.webp 1200w"
  sizes="(max-width: 600px) 100vw, 50vw"
  width="800"
  height="450"
  alt="Online course"
  loading="lazy"
/>
```

The browser selects a suitable source based on the layout and device.

## 4. Lazy Load Off-Screen Images

```html
<img
  src="/testimonial.webp"
  alt="Student testimonial"
  width="600"
  height="400"
  loading="lazy"
/>
```

Do not lazy-load the main image visible immediately on page load, especially if it is the LCP element.

## 5. Set Image Dimensions

Set `width` and `height`, or reserve the correct space using CSS `aspect-ratio`. This helps prevent layout shifts.

```css
.thumbnail {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}
```

## 6. Optimize Images in React

A normal HTML image can be used in React:

```jsx
function CourseCard() {
  return (
    <img
      src="/course.webp"
      alt="Frontend development course"
      width="640"
      height="360"
      loading="lazy"
    />
  );
}
```

## 7. Optimize Images in Next.js

Use `next/image` for built-in image optimization features:

```jsx
import Image from "next/image";

export default function CourseBanner() {
  return (
    <Image
      src="/course-banner.webp"
      alt="Frontend course banner"
      width={1200}
      height={600}
      sizes="(max-width: 768px) 100vw, 1200px"
      priority
    />
  );
}
```

Use `priority` only for important above-the-fold images that need to load early. For other images, allow normal lazy-loading behavior. Follow the API for your installed Next.js version.

## 8. Image Optimization Checklist

- Compress images before uploading.
- Use WebP or AVIF where appropriate.
- Serve responsive image sizes.
- Set width and height or reserve aspect ratio.
- Lazy-load off-screen images.
- Prioritize the LCP image.
- Avoid unnecessarily large background images.
- Use descriptive file names and useful alt text.
- Avoid using images containing important text when real HTML text is more appropriate.

## 9. Interview Questions

**Q1. How do images affect LCP?**  
A large hero image can be the LCP element. If it is oversized, slow to download, or discovered late, LCP may increase.

**Q2. Why set image dimensions?**  
The browser can reserve layout space before the image loads, reducing CLS.

**Q3. What is responsive imaging?**  
It provides multiple image sizes so the browser can select one suited to the viewport and display size.

**Q4. Should the hero image be lazy-loaded?**  
Usually not if it is visible in the initial viewport. It should generally be discoverable and loaded early.

## 10. Official Resources

- https://web.dev/articles/optimize-lcp
- https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img
- https://nextjs.org/docs/app/api-reference/components/image
