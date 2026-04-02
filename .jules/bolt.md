## 2024-05-24 - Optimizing Hero Image and Resource Connection

**Learning:** Adding explicit `width` and `height` to critical images prevents Cumulative Layout Shift (CLS), which is a key Core Web Vital. Using `fetchpriority="high"` for hero images signals the browser to prioritize these assets, improving Largest Contentful Paint (LCP). Additionally, `preconnect` hints for third-party resources like Google Fonts reduce the time spent on connection setup.

**Action:** Always check the main hero image for missing dimensions and priority. Include `preconnect` for frequently used third-party domains (fonts.googleapis.com, fonts.gstatic.com).
