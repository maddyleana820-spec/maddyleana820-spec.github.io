# Leana Gowri Shankar — Portfolio

Live site: **https://maddyleana820-spec.github.io**

An interactive 3D portfolio: a crystal-glass human spine wrapped in neon blossoms runs down the middle of a pitch-black page, and frosted-glass cards for each section and project spiral around it. One scroll, swipe or arrow key glides to the next page; **List view** shows everything as plain cards.

## What's inside
- About, 6 projects (Sentrix, RTC Service Desk, Component Desk, AdminAssist, Echo Lens, Matrix Step Solver), earlier projects, skills, journey, services and contact.
- Built with plain HTML, CSS and JavaScript, plus [three.js](https://threejs.org) (loaded from jsDelivr) for the spine.
- Falls back to a simple glass column on devices without WebGL and respects "reduce motion".

## Files
- `index.html` — the whole site. All content is plain HTML inside `<main id="front">` (one `<section class="card">` per page), so search engines and AI engines can read it without running JavaScript.
- `leana.webp` — portrait · `og.jpg` — share preview (1200×630) · `favicon.svg`, `apple-touch-icon.png`, `icon-512.png`, `site.webmanifest` — icons
- `robots.txt`, `sitemap.xml` — for search engines · `llms.txt` — plain-text summary for AI answer engines
- `vercel.json` — caching and security headers when hosted on Vercel · `.nojekyll` — serve files as-is on GitHub Pages

## SEO / AEO notes
- Structured data (JSON-LD) in the `<head>`: WebSite, ProfilePage, Person, ItemList of projects, FAQPage.
- The canonical address is https://maddyleana820-spec.github.io/ (the Vercel copy points to it).
- Google Search Console: paste the verification `<meta name="google-site-verification" …>` tag below the comment that marks its place in the `<head>`, then submit `sitemap.xml`.

## Editing
Change the text inside the matching `<section class="card">` in `index.html`. The contact form's address is `const ME = { email: … }` near the top of the first `<script>`.

## License
The code is released under the [MIT License](LICENSE). The portrait (`leana.webp`) and personal details are not covered by it: please don't reuse them.
