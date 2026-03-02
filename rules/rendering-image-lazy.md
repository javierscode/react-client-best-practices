---
title: Lazy Load Off-Screen Images
impact: MEDIUM
impactDescription: reduces initial page weight
tags: rendering, lazy-loading, images, performance
---

## Lazy Load Off-Screen Images

Use the native `loading="lazy"` attribute on images and iframes that are below the fold. The browser defers loading until the element is near the viewport, reducing initial page weight and network requests.

**Incorrect (all images load immediately):**

```tsx
function ImageGallery({ images }: { images: ImageItem[] }) {
  return (
    <div className="gallery">
      {images.map(img => (
        <img
          key={img.id}
          src={img.url}
          alt={img.alt}
          width={img.width}
          height={img.height}
        />
      ))}
    </div>
  )
}
```

**Correct (off-screen images load lazily):**

```tsx
function ImageGallery({ images }: { images: ImageItem[] }) {
  return (
    <div className="gallery">
      {images.map((img, index) => (
        <img
          key={img.id}
          src={img.url}
          alt={img.alt}
          width={img.width}
          height={img.height}
          // First 2 images are above the fold — load eagerly
          loading={index < 2 ? 'eager' : 'lazy'}
        />
      ))}
    </div>
  )
}
```

**Also works with iframes:**

```tsx
<iframe
  src="https://www.youtube.com/embed/..."
  loading="lazy"
  width="560"
  height="315"
/>
```

**Important guidelines:**
- Always set `width` and `height` (or CSS aspect-ratio) on lazy images to prevent layout shift
- Do NOT lazy-load above-the-fold images (hero images, LCP candidates) — these should load eagerly
- `loading="lazy"` is natively supported in all modern browsers, no JavaScript or library needed
- For more control (e.g., custom thresholds), use `IntersectionObserver` directly
