## 2025-03-31 - Initial Performance Audit of Mobirise Site
**Learning:** Mobirise-generated sites often miss basic image optimizations like explicit dimensions for hero images and modern attributes like `fetchpriority`. They also don't include resource hints for external assets like Google Fonts by default.
**Action:** Always check for missing image dimensions to prevent CLS and add `preconnect` hints for common external resources (Google Fonts, etc.) in static site generators.
