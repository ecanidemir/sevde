# Bolt's Performance Journal

## 2025-05-15 - Optimizing Hero LCP and CLS
**Learning:** In static sites using Mobirise or similar builders, hero images often lack explicit dimensions and are not prioritized, leading to high Cumulative Layout Shift (CLS) and slow Largest Contentful Paint (LCP). Additionally, Google Fonts are often requested late without preconnect hints.

**Action:**
- Always add `width` and `height` to the hero image to reserve space and prevent CLS.
- Use `fetchpriority="high"` and `<link rel="preload" as="image" ...>` for hero images to accelerate LCP.
- Add `<link rel="preconnect" href="https://fonts.googleapis.com">` and `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` to reduce font discovery latency.
- Provide descriptive `alt` text for hero images for accessibility and SEO.

**Estimated Impact:**
- **CLS Improvement:** From ~0.2 (due to image reflow) to **0.0** (reserved image space).
- **LCP Improvement:** Expected reduction of **~200ms to 500ms** by prioritizing the hero asset and pre-fetching critical fonts.
- **Accessibility:** Alt text added for the main brand image.
