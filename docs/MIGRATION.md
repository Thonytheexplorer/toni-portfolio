# Technical migration

Live domain: https://tonipitkyanen.site/. Hosting, registrar, DNS, analytics and current implementation must be verified from original project. Historical notes indicate Namecheap, ChatGPT Sites and GA4 consent tracking; not independently verified.

1. Obtain original editable source and media assets.
2. Inventory framework, build scripts, lockfiles, fonts, locales, redirects and environment requirements.
3. Remove secrets and confidential material; keep credentials outside Git.
4. Import source on a dedicated branch and document reproducible build commands.
5. Compare staging and production at mobile, tablet and desktop widths; test language variants, filters, forms, video, accessibility, links and tracking consent.
6. Review SEO, sitemap, robots, redirects and performance.
7. Configure deployment and domain cutover only after owner approval; retain rollback.

No production deployment or DNS changes are authorized by documentation setup.
