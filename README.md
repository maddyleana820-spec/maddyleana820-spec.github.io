# Leana Gowri Shankar — Portfolio

Live site: **https://maddyleana820-spec.github.io**

A cinematic 3D portfolio in the style of the free **Laocoon** template from [GetLayers](https://www.getlayers.ai/layer/laocoon): a polished liquid-bronze human spine turns on a pitch-black stage wrapped in flowing ribbons of light and rising forge sparks. Each small scroll, swipe or arrow key glides the camera to the next chapter while the palette drifts from bronze through silver to deep sapphire. **Read as page** shows everything as a normal scrolling page.

The earlier glass-spine design is kept at [`/spine.html`](https://maddyleana820-spec.github.io/spine.html).

## What's inside
- About, 6 projects (Sentrix, RTC Service Desk, Component Desk, AdminAssist, Echo Lens, Matrix Step Solver), earlier projects, skills, journey, services and contact.
- Built with plain HTML, CSS and JavaScript, plus [three.js](https://threejs.org) (loaded from jsDelivr) for the spine.
- Falls back to a simple glass column on devices without WebGL and respects "reduce motion".

## Files
- `index.html` — the whole site. All content is plain HTML inside `<main id="chapters">` (one `<section class="ch">` per chapter), so search engines and AI engines can read it without running JavaScript.
- `work/*.webp` — project screenshots · `spine.html` — previous design (not indexed)
- `leana.webp` — portrait · `og.jpg` — share preview (1200×630) · `favicon.svg`, `apple-touch-icon.png`, `icon-512.png`, `site.webmanifest` — icons
- `robots.txt`, `sitemap.xml` — for search engines · `llms.txt` — plain-text summary for AI answer engines
- `vercel.json` — caching and security headers when hosted on Vercel · `.nojekyll` — serve files as-is on GitHub Pages

## SEO / AEO notes
- Structured data (JSON-LD) in the `<head>`: WebSite, ProfilePage, Person, ItemList of projects, FAQPage.
- The canonical address is https://maddyleana820-spec.github.io/ (the Vercel copy points to it).
- Google Search Console: paste the verification `<meta name="google-site-verification" …>` tag below the comment that marks its place in the `<head>`, then submit `sitemap.xml`.

## Editing
Change the text inside the matching `<section class="ch">` in `index.html`. The contact form's address is `const ME = { email: … }` near the top of the first `<script>`.

Contact form delivery: paste your free [Web3Forms](https://web3forms.com) access key into `const W3F_KEY = ""` (same place). With a key, messages are emailed to you directly from any device; without one, the form opens the visitor's email app. A hidden honeypot field filters simple spam bots.

## License
The code is released under the [MIT License](LICENSE). The portrait (`leana.webp`) and personal details are not covered by it: please don't reuse them.
