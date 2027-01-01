# Dot Bookstore: Website Overhaul Proposal

Author: Omar M. Abdulqadir · January 1, 2027

## 1. Today’s site: what it has, and 3 problems from your audit

The live `dot-bookstore-page` landing page (`https://omar-m-abdulqadir.github.io/dot-bookstore-page/`) is a minimal static hero canvas with two requests (\~1 KiB total: HTML at 486 B and `style.css` at 577 B), 6–8 DOM elements, and a `header.hero > h1` LCP element ("Welcome to Dot Bookstore"), with no navigation, `<main>` catalog, or "Notify me" form yet. From the mobile Lighthouse 12.4.0 audit, the three most actionable items are: (1) missing `<meta name="description">` in `index.html` (SEO 90), (2) lack of landmark/catalog structure beyond `header.hero > h1`, and (3) a 10-minute (`600` s) `max-age` cache TTL on `style.css` alongside host-level security header gaps (no CSP in enforcement mode, no COOP, no frame-ancestors/XFO policy, and HSTS missing `includeSubDomains`/`preload`).

## 2. Lighthouse audit

| Category | Score | Top finding | Fix |
| :--- | :--- | :--- | :--- |
| Performance | 100 | FCP, LCP, and Speed Index \~1.0 s (955 ms); TBT 0 ms; CLS 0; `style.css` cache TTL is 600 s | Keep assets lightweight; treat GitHub Pages CDN cache headers as host-controlled |
| Accessibility | 100 | Passes contrast, `lang`, title, viewport, and heading checks | Preserve landmarks, contrast, and `alt` text as `<main>` and catalog sections are added |
| Best Practices | 100 | HTTPS/HTTP/2 with no console/inspector errors; missing CSP/COOP/frame-ancestors & HSTS flags | Add meta CSP where supported; rely on host/CDN for transport headers |
| SEO | 90 | Missing `<meta name="description">` in `index.html` | Add `<meta name="description" content="...">` in `<head>` summarizing Dot Bookstore |

## 3. Goals

* **Mobile Performance:** Keep Lighthouse Mobile Performance at 95–100 (LCP $\le$ 1.5 s, CLS 0) after adding navigation, `<main>`, and catalog imagery.
* **SEO Completeness:** Raise Lighthouse SEO from 90 to 100 by adding a descriptive meta tag and semantic metadata.
* **Core User Flows:** Ship a searchable catalogue and a working "Notify me" restock form while maintaining 100 Accessibility and Best Practices.

## 4. Proposed site: pages and features (static or full-stack, and why)

The About page fits a static site (HTML and CSS on GitHub Pages) because its content rarely changes and benefits from instant edge delivery and zero server cost. The searchable catalogue can start as a static/client-side JSON-backed view for fast prototyping, then transition to a full-stack API and database once inventory grows or needs real-time stock checks. The "Notify me" form requires a full-stack backend (API, database, and notification worker) to store subscriber requests, deduplicate emails, and send restock alerts securely.

## 5. Tools

* **Front end:** HTML5, CSS3, vanilla JavaScript (or lightweight component layer)
* **Back end & data:** REST/JSON API, relational database (e.g., PostgreSQL or SQLite), restock notification service
* **Hosting & workflow:** GitHub Pages (lab/static hosting), Git & GitHub (branches, pull requests, peer reviews)

## 6. Plan

* **Phase 1 (Foundation & SEO):** Add `<meta name="description">`, navigation, semantic landmarks, About section, and mobile-first layout on GitHub Pages.
* **Phase 2 (Catalogue & Search):** Add book cards, client-side search/filter, and optimized cover assets with explicit dimensions and `alt` text.
* **Phase 3 (Notify Me & Full-Stack):** Connect the "Notify me" form to an API and database for restock subscriptions, then migrate inventory off manual edits.

## 7. How we work

Developers branch off an up-to-date `main` (for example, `docs/overhaul-proposal` or `feat/catalogue-search`), push to `origin`, and open a pull request for peer review. Reviewers leave line-level comments and request changes before any merge; fixes are pushed to the same branch, and a maintainer merges once approved.

## 8. Risks

* **Scope creep into full-stack early:** Mitigate by shipping Phases 1–2 statically first and defining a clear API contract for the "Notify me" form.
* **Platform/CDN limitations on GitHub Pages:** Mitigate by documenting host-controlled cache/header constraints in audits and moving dynamic endpoints to a dedicated backend.

## Part A answers

1. **Static vs. full-stack fit:** A static site (HTML and CSS on GitHub Pages) is ideal for Dot Bookstore’s About page because it is mostly informational, cheap to host, and already fast on mobile. A full-stack web app (front end, API, and database) is required for the "Notify me" form so restock requests can be validated, stored, and triggered reliably. The catalogue can begin as a static/client-filtered dataset for rapid iteration, then transition to an API and database once live stock accuracy and multi-user updates matter.
2. **Three most important problems (from the old-site audit):** First, Performance 38 (LCP 7.8 s from a 2.4 MB hero photo) hurts mobile shoppers on cellular connections; compress and resize the hero image, serve modern formats, and lazy-load below-the-fold covers. Second, Accessibility 72 (low-contrast grey text on white and missing `alt` text) hurts low-vision and screen-reader users; darken text tokens to meet contrast requirements and add descriptive `alt` attributes to every cover. Third, Best Practices 75 (HTTP instead of HTTPS) exposes visitors to interception and mixed-content issues; enforce HTTPS/HSTS at the host and update all asset URLs.
3. **Build order and Git/GitHub workflow:** Build (1) the responsive mobile shell, About page, and SEO/HTTPS fixes first to establish a fast, accessible baseline, (2) the searchable catalogue second so visitors can browse current inventory, and (3) the "Notify me" backend third once the UI flows are proven. Multiple developers work from short-lived feature branches off an up-to-date `main` and open pull requests for peer review with line comments and requested changes. Fixes are pushed to the same branch, and only after approval does a maintainer merge into `main` so no one’s work is overwritten.