# Leana Gowri Shankar — Portfolio

Live site: **https://maddyleana820-spec.github.io**

An interactive 3D portfolio: a crystal-glass human spine wrapped in neon blossoms runs down the middle of a pitch-black page, and frosted-glass cards for each section and project spiral around it. One scroll, swipe or arrow key glides to the next page; **List view** shows everything as plain cards.

## What's inside
- About, 6 projects (Sentrix, RTC Service Desk, Component Desk, AdminAssist, Echo Lens, Matrix Step Solver), earlier projects, skills, journey, services and contact.
- Built with plain HTML, CSS and JavaScript, plus [three.js](https://threejs.org) (loaded from jsDelivr) for the spine.
- Falls back to a simple glass column on devices without WebGL and respects "reduce motion".

## Files
- `index.html` — the whole site
- `leana.webp` — portrait
- `.nojekyll` — tells GitHub Pages to serve the files as they are

## Editing contact details
Near the top of the first `<script>` in `index.html`:

```js
const ME = { email: "...", linkedin: "...", github: "..." };
```

## License
The code is released under the [MIT License](LICENSE). The portrait (`leana.webp`) and personal details are not covered by it: please don't reuse them.
