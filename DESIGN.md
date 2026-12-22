---
name: Raquel Viegas — Psicóloga Clínica — design system
based_on: Airbnb DESIGN.md (https://getdesign.md/airbnb/design-md)
colors:
  primary: #33709F (sky blue, darkened from #3F7FB0 for AA)
  primary-active: #285A80
  sun: #E58A4E (sunset accent)
  sky: #EEF5FB
  ink: #1F2D3A
  canvas: #FFFFFF
typography: Lora (display) + Mulish (body)
---

## Concept
**O primeiro passo** — full-bleed sunset sky hero with her own line; 'Como funciona' drawn as literal stairs; a working PT/ES/EN language switch (her differentiator) that translates the whole page and remembers the choice.

## Kept from Airbnb
White canvas, one accent, rounded cards with the single soft shadow, pill segmented control.

## Changed
- Palette taken from the client's own brand/Instagram, accent checked for WCAG AA with white text.
- Font substitutes chosen for the client's tone (open-source, Google Fonts).

## Motion (shared `motion.js`, GSAP 3 + ScrollTrigger)
- Load: headline lines rise from a mask (1.05s, power3.out, 90ms stagger); hero photo un-clips from the bottom while settling 1.16→1; intro items fade up 22px.
- Scroll: fade + 28px rise once; groups cascade at 90ms; gentle parallax ≤ 8%; scroll-lit words where marked.
- Hover: image zoom ≤ 1.05, ≤ 4px lift, underline draws.
- No bounce, no spin, no scroll-jacking. Fully disabled under `prefers-reduced-motion` (add `?motion` to the URL to preview anyway). The page is complete if GSAP fails to load.


## v3 (dez 2026) — current
- **Palette:** Ultramarine #1E2A78 · sunset orange #FF6B2C · white (CSS rising sun, no pastel photo). No beige, cream or pastel backgrounds.
- **Typography:** Gloock + Figtree.
- **Slogan policy:** only the client's own words from Instagram. Real bio line verbatim: "Dê o primeiro passo… que eu estarei consigo para dar os seguintes." (ES/EN translated).
- Section titles are plain labels (Áreas, Como funciona, Horário & morada) — no invented taglines.
- Motion unchanged: calm GSAP reveals, no bounce/spin, off under reduced motion (`?motion` to preview).

## v4 (20 dez 2026) — current
- Instagram @raquel_viegas_psicologa checked: no consistent brand palette (photos only), so the v3 palette stays.
- **SEO (googleopt):** canonical, Open Graph complete, JSON-LD (only confirmed facts), `sitemap.xml`, `robots.txt`, width/height on every image. `noindex` is ON while the client hasn't approved the prototype — remove it at launch.
- **60fps:** no backdrop blur on sticky/fixed bars; motion.js v6 (rAF nav, diffed word reveal, force3D, scrub .4 parallax, layers released after reveals).

## v5 (22 dez 2026)
Current design. Ultramarine and one orange (#F05A1C), Gloock and Figtree. The sun rises once over the slogan and rests on the last of three steps. "Olá / Hola / Hello" are real buttons that switch the site between PT, ES and EN, like the switch in the bar.
