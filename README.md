<!--
  Lumen: free SaaS / AI landing page template (HTML, GSAP, Lenis, Three.js). MIT licensed.
  Made by Vantle, an independent design and development studio: https://vantle.studio
-->

<a href="https://middlesugar7000.github.io/lumen-saas-landing-page-template/">
  <img src=".github/assets/hero.svg" alt="Lumen, a free dark SaaS landing page template with a scroll-driven Three.js scene, built with HTML, GSAP, Lenis and Three.js" width="100%">
</a>

<p align="center">
  <a href="https://middlesugar7000.github.io/lumen-saas-landing-page-template/"><img src=".github/assets/btn-demo.svg" alt="Live demo" height="56"></a>&nbsp;
  <a href="https://github.com/MiddleSugar7000/lumen-saas-landing-page-template/generate"><img src=".github/assets/btn-use.svg" alt="Use this template" height="56"></a>&nbsp;
  <a href="https://github.com/MiddleSugar7000/lumen-saas-landing-page-template/archive/refs/heads/main.zip"><img src=".github/assets/btn-download.svg" alt="Download ZIP" height="56"></a>&nbsp;
  <a href="https://github.com/MiddleSugar7000/lumen-saas-landing-page-template/stargazers"><img src=".github/assets/btn-star.svg" alt="Star on GitHub" height="56"></a>
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-FF6A2B?style=flat-square&labelColor=07080B">
  <img alt="No build step" src="https://img.shields.io/badge/build-none%20needed-F4F5F7?style=flat-square&labelColor=07080B">
  <img alt="Three.js" src="https://img.shields.io/badge/Three.js-scroll--driven%203D-FF6A2B?style=flat-square&labelColor=07080B">
  <img alt="GSAP" src="https://img.shields.io/badge/GSAP-ScrollTrigger%20%2B%20SplitText-F4F5F7?style=flat-square&labelColor=07080B">
  <a href="https://vantle.studio/?utm_source=github&utm_medium=badge&utm_campaign=lumen"><img alt="Made by Vantle" src="https://img.shields.io/badge/made%20by-Vantle-593FF2?style=flat-square&labelColor=07080B"></a>
</p>

# Lumen: Free SaaS Landing Page Template with Three.js (HTML + GSAP + Lenis)

**Lumen is a free, MIT-licensed landing page template for SaaS, AI and developer-tool products.** It's a dark, cinematic page for a fictional AI inference cloud, built around one persistent Three.js scene: a liquid chrome core with a glass ring that, as you scroll, dissolves into 11,000 particles that become a globe and then a GPU fabric. Around it: GSAP ScrollTrigger motion, Lenis smooth scroll, a bento grid of live mini UIs, a console mockup, pricing, FAQ and more. Plain HTML, CSS and JS: no framework, no npm, no build step.

Use it for an AI product, API, dev tool, cloud platform, B2B SaaS, startup launch or waitlist page. Swap the copy and you have a premium launch page in an afternoon.

> **Want one built for your own product?** This template was designed and coded by **[Vantle](https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=lumen)**, an independent design and development studio for brands, websites and software. We reply within one business day. **[Start a project →](https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=lumen#start)**

---

## Contents

- [Preview](#preview)
- [Features](#features)
- [Quick start](#quick-start)
- [Customize it](#customize-it)
- [Page sections](#page-sections)
- [Performance](#performance)
- [Tech stack](#tech-stack)
- [FAQ](#faq)
- [License](#license)
- [Need a custom landing page?](#need-a-custom-landing-page)

## Preview

<!-- Interactive showcase linking to live GitHub Pages deployment -->
<a href="https://middlesugar7000.github.io/lumen-saas-landing-page-template/">
  <img src=".github/assets/showcase.svg" alt="Screenshots of the Lumen SaaS landing page template: hero with liquid chrome core, pinned particle globe, bento grid with live mini UIs, console dashboard mockup" width="100%">
</a>

## Features

<!-- Architectural highlights: persistent WebGL morphing, GSAP/Lenis choreography, and live HTML/SVG telemetry -->
<img src=".github/assets/features.svg" alt="Template features: scroll-driven WebGL scene, GSAP and Lenis motion, live mini UIs, adaptive quality, no build step" width="100%">

- **One scroll-driven 3D scene.** A procedural Three.js world (no model files): liquid chrome core, fresnel glass ring, chrome orbits and a particle field that morphs halo → globe → GPU fabric in a pinned story section, then returns as a rising "sun" behind the final CTA.
- **Motion with weight.** Lenis smooth scroll, GSAP ScrollTrigger + SplitText: word-by-word hero reveal, scroll-fill statement text, a console mockup that tilts into place, stacking cards, rolling counters, parallax.
- **Live mini UIs.** Latency sparkline that updates in real time, model router with travelling packets, a typing terminal, autoscaling bars, flipping toggles, uptime ring, spend meter. All HTML/SVG, no images.
- **13 sections.** Hero, logos, statement, 3D story, bento features, console, stats, how-it-works, testimonials, pricing with monthly/yearly toggle, FAQ, CTA, footer.
- **Fast on big screens.** A render-pixel budget and automatic quality scaling keep it smooth on 1440p/4K monitors and laptops (see [Performance](#performance)).
- **Ember Dark design system.** Near-black blue-tinted surfaces, one ember accent (`#FF6A2B`), Geist + Instrument Serif typography, hairline borders.
- **Responsive and accessible.** Fluid `clamp()` type, mobile layouts, keyboard focus states, and full `prefers-reduced-motion` support.
- **SEO-ready.** Semantic headings, meta description, Open Graph tags and theme color.

## Quick start

```bash
git clone https://github.com/MiddleSugar7000/lumen-saas-landing-page-template.git
cd lumen-saas-landing-page-template
npx serve .
```

<!-- Native ES module import maps require HTTP(S) origin headers; file:// protocol triggers CORS module blocking -->
Serve the folder rather than double-clicking `index.html`: the Three.js scene is an ES module loaded through an import map, which browsers block on `file://`. Any static server works (`python -m http.server` too).

**Deploy for free:** push to GitHub and enable **GitHub Pages**, or drag the folder into Netlify, Vercel or Cloudflare Pages.

## Customize it

<!-- Token-driven customization map separating CSS theme variables, 3D scene uniforms, and DOM copy -->
| What | Where |
| --- | --- |
| Colors, radii, easing | CSS variables on `:root` in `css/style.css` (`--bg-0`, `--accent`, `--r-lg`…) |
| Accent color | Change `--accent` / `--accent-2` in CSS and `ACCENT` at the top of `js/scene.js` |
| Fonts | The Google Fonts `<link>` in `<head>` (Geist, Geist Mono, Instrument Serif) |
| Copy, pricing, FAQ | Plain HTML in `index.html` |
| 3D scene, choreography | `js/scene.js` (materials, particle shapes, scroll poses in `frame()`) |
| Motion, mini UIs | `js/main.js` (ScrollTriggers, counters, charts, testimonials data) |
| Template credit badge | The `<aside class="promo">` block in `index.html`. Delete it to remove the badge |

## Page sections

<!-- 13-section narrative cadence alternating WebGL backdrop bands with solid dark surface tiers -->
1. **Hero** with the liquid chrome core, word-by-word headline and live telemetry strip
2. **Logo marquee** with masked edges
3. **Statement** that fills in as you scroll
4. **Pinned 3D story** with three stages: bring any model, run it everywhere (globe), scale on the fabric
5. **Bento features** with seven live mini UIs
6. **Console mockup** that tilts into place, with floating notifications
7. **Stats** with rolling counters over a giant faded number
8. **How it works** as stacking cards (terminal, region map, request trace)
9. **Testimonials** in three vertical marquee columns
10. **Pricing** with an animated monthly / yearly toggle
11. **FAQ** accordion
12. **Final CTA** with the core rising behind the headline
13. **Footer** with a giant wordmark

## Performance

<!-- GPU budget guardrails: 2.1M pixel cap, half-res bloom pyramid, Fresnel approximation, and offscreen pause -->
The 3D scene renders at most ~2.1M pixels per frame (≈1080p), whatever the display. On a 1440p monitor with Windows scaling, the native resolution would be 6–8M pixels. Bloom runs at half resolution, the glass ring uses a cheap fresnel shader instead of a transmission pass, and the scene pauses whenever no 3D section is on screen. If frames still run long, resolution drops step by step and then bloom switches off. Under `prefers-reduced-motion` the camera stays calm and every scroll animation is disabled.

## Tech stack

<!-- Runtime architecture: zero build tooling required; native browser ES module resolution via unpkg/jsdelivr CDNs -->
HTML5 · CSS (custom properties) · JavaScript (ES modules) · [Three.js](https://threejs.org) r170 · [GSAP 3.13](https://gsap.com) + ScrollTrigger + SplitText · [Lenis](https://lenis.darkroom.engineering) · Google Fonts. Everything is loaded from CDNs.

## FAQ

<!-- Licensing, static hosting, promo badge removal, and adaptive GPU throttling details -->
**Is this SaaS landing page template really free?**
Yes. Lumen is released under the MIT license, so you can use it in personal and commercial projects, modify it and ship it. Keeping the license notice is the only requirement.

**Do I need React, Next.js or a build tool?**
No. It's plain HTML/CSS/JS. Serve the folder from any static host.

**What kind of product is it good for?**
AI products, APIs, developer tools, cloud and infrastructure platforms, B2B SaaS, startup launches and waitlists. Anything that benefits from a dark, technical, premium look.

**Can I remove the "Free template by Vantle" badge?**
Yes. Delete the `<aside class="promo">` block in `index.html`. A link back is appreciated, never required.

**Will the 3D scene slow down my visitors' devices?**
It's built to scale down. It caps render resolution, pauses when off screen, and lowers quality automatically on slower GPUs.

**Who made this template?**
[Vantle](https://vantle.studio/?utm_source=github&utm_medium=faq&utm_campaign=lumen), an independent design and development studio that builds brands, websites and software products.

**Can you build a custom version for my business?**
Yes. Tell us about it at [hello@vantle.studio](mailto:hello@vantle.studio) or through the [project form](https://vantle.studio/?utm_source=github&utm_medium=faq&utm_campaign=lumen#start). We reply within one business day; a focused landing page usually takes 2 to 4 weeks.

## License

<!-- Permissive open source license: permits commercial and private modification, redistribution, and deployment -->
[MIT](LICENSE) © MiddleSugar7000. A ⭐ or a link back to [vantle.studio](https://vantle.studio/?utm_source=github&utm_medium=license&utm_campaign=lumen) is appreciated, never required.

<!-- Asset replacement notice: swap placeholder copy, fictional metrics, and Unsplash portrait URLs before production launch -->
Lumen is a fictional company; names, logos, quotes and numbers on the page are placeholder content. Portrait photos load from [Unsplash](https://unsplash.com) and should be replaced with your own.

## Built by Vantle

<a href="https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=lumen"><img src=".github/assets/vantle.svg" alt="Vantle, an independent design and development studio. A good idea, in full focus." width="100%"></a>

<p align="center">
  <a href="https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=lumen#start"><img src=".github/assets/btn-vantle-start.svg" alt="Start a project with Vantle" height="54"></a>&nbsp;
  <a href="https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=lumen#work"><img src=".github/assets/btn-vantle-work.svg" alt="See the work" height="54"></a>&nbsp;
  <a href="mailto:hello@vantle.studio"><img src=".github/assets/btn-vantle-mail.svg" alt="Email hello@vantle.studio" height="54"></a>
</p>

Lumen is a free template, and it comes from **[Vantle](https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=lumen)**, an independent design and development studio. We turn what you're building into a brand people remember, a website they understand, and a product they can use.

- **Brand & identity:** positioning, logo systems, typography, colour and full design systems
- **Web design & 3D:** launch pages, Three.js and WebGL, GSAP motion, responsive builds
- **Full-stack product:** SaaS platforms, dashboards, APIs, auth, payments and AI features

A focused landing page usually takes 2 to 4 weeks; a complete SaaS build 6 to 12. Tell us what you're making at [hello@vantle.studio](mailto:hello@vantle.studio) or through the [project form](https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=lumen#start), and we'll reply within one business day.

<a href="https://vantle.studio/?utm_source=github&utm_medium=readme&utm_campaign=lumen#work"><img src=".github/assets/vantle-work.svg" alt="Selected work by Vantle: LIMEN, a watch that only runs while you scroll; Curtly, an LLM gateway with 58.2% average input reduction; Draftify, an AI coding workspace; VOLT Arc, an electric superbike launch page" width="100%"></a>

More free templates: [VOLT Arc](https://github.com/MiddleSugar7000/volt-arc-landing-page-template), a cinematic product launch page.

<p align="center"><sub>Keywords: free SaaS landing page template, AI landing page template, dark landing page template, Three.js landing page, WebGL landing page, GSAP ScrollTrigger template, Lenis smooth scroll, startup landing page, developer tool website template, HTML landing page, MIT website template.</sub></p>

<!-- update: v1 -->
<!-- update: v2 -->
<!-- sync: 2026-10-08-r1 -->
<!-- sync: 2026-10-08-r2 -->
<!-- sync: 2026-10-08-r3 -->
<!-- sync: 2026-10-09-1 -->
<!-- sync: 2026-10-09-2 -->
<!-- sync: 2026-10-09-3 -->
<!-- sync: 2026-10-09-4 -->
<!-- sync: 2026-10-10-1 -->
<!-- sync: 2026-10-10-2 -->
<!-- sync: 2026-10-10-3 -->
<!-- sync: 2026-10-10-4 -->
<!-- sync: 2026-10-11-1 -->
<!-- sync: 2026-10-11-2 -->
<!-- sync: 2026-10-11-3 -->
<!-- sync: 2026-10-12-1 -->
<!-- sync: 2026-10-12-2 -->
<!-- sync: 2026-10-12-3 -->
<!-- sync: 2026-10-12-4 -->
<!-- sync: 2026-10-13-1 -->
<!-- sync: 2026-10-13-2 -->
<!-- sync: 2026-10-13-3 -->
<!-- sync: 2026-10-14-1 -->
<!-- sync: 2026-10-14-2 -->
<!-- sync: 2026-10-14-3 -->
<!-- sync: 2026-10-15-1 -->
<!-- sync: 2026-10-15-2 -->
<!-- sync: 2026-10-15-3 -->
<!-- sync: 2026-10-15-4 -->
<!-- sync: 2026-10-15-5 -->
<!-- sync: 2026-10-15-6 -->
<!-- sync: 2026-10-15-7 -->
<!-- sync: 2026-10-15-8 -->
<!-- sync: 2026-10-15-9 -->
<!-- sync: 2026-10-15-10 -->
<!-- sync: 2026-10-15-11 -->
<!-- sync: 2026-10-15-12 -->
<!-- sync: 2026-10-15-13 -->
<!-- sync: 2026-10-16-1 -->
<!-- sync: 2026-10-16-2 -->
<!-- sync: 2026-10-16-3 -->
<!-- sync: 2026-10-16-4 -->
<!-- sync: 2026-10-16-5 -->
<!-- sync: 2026-10-16-6 -->
<!-- sync: 2026-10-16-7 -->
<!-- sync: 2026-10-16-8 -->
<!-- sync: 2026-10-16-9 -->
<!-- sync: 2026-10-16-10 -->
<!-- sync: 2026-10-16-11 -->
<!-- sync: 2026-10-16-12 -->
<!-- sync: 2026-10-16-13 -->
<!-- sync: 2026-10-16-14 -->
<!-- sync: 2026-10-16-15 -->
<!-- sync: 2026-10-16-16 -->
<!-- sync: 2026-10-16-17 -->
<!-- sync: 2026-10-16-18 -->
<!-- sync: 2026-10-16-19 -->
<!-- sync: 2026-10-17-1 -->
<!-- sync: 2026-10-17-2 -->
<!-- sync: 2026-10-17-3 -->
<!-- sync: 2026-10-17-4 -->
<!-- sync: 2026-10-19-1 -->
<!-- sync: 2026-10-19-2 -->
<!-- sync: 2026-10-19-3 -->
<!-- sync: 2026-10-19-4 -->
<!-- sync: 2026-10-19-5 -->
<!-- sync: 2026-10-22-1 -->
<!-- sync: 2026-10-22-2 -->
<!-- sync: 2026-10-22-3 -->
<!-- sync: 2026-10-22-4 -->
<!-- sync: 2026-10-23-1 -->
<!-- sync: 2026-10-23-2 -->
<!-- sync: 2026-10-23-3 -->
<!-- sync: 2026-10-23-4 -->
<!-- sync: 2026-10-23-5 -->
<!-- sync: 2026-10-27-1 -->
<!-- sync: 2026-10-27-2 -->
<!-- sync: 2026-10-27-3 -->
<!-- sync: 2026-10-27-4 -->
<!-- sync: 2026-10-27-5 -->
<!-- sync: 2026-10-27-6 -->
<!-- sync: 2026-10-27-7 -->
<!-- sync: 2026-10-28-1 -->
<!-- sync: 2026-10-28-2 -->
<!-- sync: 2026-10-28-3 -->
<!-- sync: 2026-10-28-4 -->
<!-- sync: 2026-10-29-1 -->
<!-- sync: 2026-10-29-2 -->
<!-- sync: 2026-10-29-3 -->
<!-- sync: 2026-10-29-4 -->
<!-- sync: 2026-10-31-1 -->
<!-- sync: 2026-10-31-2 -->
<!-- sync: 2026-10-31-3 -->
<!-- sync: 2026-10-31-4 -->
<!-- sync: 2026-10-31-5 -->
<!-- sync: 2026-11-01-1 -->
<!-- sync: 2026-11-01-2 -->
<!-- sync: 2026-11-01-3 -->
<!-- sync: 2026-11-01-4 -->
<!-- sync: 2026-11-01-5 -->
<!-- sync: 2026-11-01-6 -->
<!-- sync: 2026-11-01-7 -->
<!-- sync: 2026-11-01-8 -->
<!-- sync: 2026-11-01-9 -->
<!-- sync: 2026-11-02-1 -->
<!-- sync: 2026-11-02-2 -->
<!-- sync: 2026-11-02-3 -->
<!-- sync: 2026-11-02-4 -->
<!-- sync: 2026-11-02-5 -->
<!-- sync: 2026-11-03-1 -->
<!-- sync: 2026-11-03-2 -->
<!-- sync: 2026-11-03-3 -->
<!-- sync: 2026-11-03-4 -->
<!-- sync: 2026-11-03-extra-1 -->
<!-- sync: 2026-11-03-extra-2 -->
<!-- sync: 2026-11-03-extra-3 -->
<!-- sync: 2026-11-03-extra-4 -->
<!-- sync: 2026-11-03-extra-5 -->
<!-- sync: 2026-11-03-extra-6 -->
<!-- sync: 2026-11-06-1 -->
<!-- sync: 2026-11-06-2 -->
<!-- sync: 2026-11-06-3 -->
<!-- sync: 2026-11-06-4 -->
<!-- sync: 2026-11-06-5 -->
<!-- sync: 2026-11-06-6 -->
<!-- sync: 2026-11-06-7 -->
<!-- sync: 2026-11-06-8 -->
