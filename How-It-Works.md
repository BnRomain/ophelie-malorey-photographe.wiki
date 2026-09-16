# How it works

## 📄 The pages

`index.html` is the whole site: seven sections, each with an `id` used by the navigation.

| Section | `id` | Content |
| --- | --- | --- |
| Hero | `hero` | "Récit du vivant", the title PHOTOGRAPHE typed letter by letter, the name, a subtitle, the "COLLABORONS" call to action and a portrait |
| Mon travail | `travail` | The photographer's statement, with a gold drop cap, next to a scene of life |
| Oeuvres et travaux | `oeuvres` | A featured image, then three sessions of three photographs each ("Séance automnale", "En pleine campagne", "Matin Vintage"), opened in a lightbox |
| Call to action | `commandes` | "Les commandes sont ouvertes !" and a contact button |
| Contact | `contact` | E-mail, phone, where she shoots, and her portrait |
| Témoignages | `temoignages` | Three testimonials with round photographs |
| FAQ | `faq` | Five questions in a native `<details>` accordion, the same as the `FAQPage` schema |

`mentions-legales.html` is the legal notice: publisher, hosting (GitHub Pages), intellectual property, personal data (GDPR), cookies (none) and credits.

The `<head>` of the home page holds the metadata: description, canonical URL, Open Graph and Twitter cards with a real image, `robots` and geo tags, the SVG favicon, the PWA manifest and the JSON-LD graph described in [SEO and GEO](SEO-and-GEO).

## 🎨 The stylesheet

`css/style.css` defines the design with custom properties for the colours (olive, gold, black, off-white) and the fonts (Cormorant Garamond for the text, Playfair Display for the titles), then the layout section by section, mobile-first, with Grid and Flexbox.

The details that make the site feel editorial: a subtle grain overlay generated in SVG, a thin gold scrollbar, gold-tinted text selection, gold frames offset behind the photographs, French quotation marks on the testimonials, diamond separators between sections, and a "paint brush" fill effect on the buttons.

Every animation is in CSS (reveal from four directions, typing cursor, fade-in of the lazy-loaded images) and every one of them is disabled under `prefers-reduced-motion`.

The stylesheet follows [stylelint-config-standard](https://github.com/stylelint/stylelint-config-standard) with three deliberate exceptions: the legacy `(min-width: ...)` media query notation is kept for browser support, `-webkit-backdrop-filter` is kept for older Safari, and the `.btn--white` BEM modifiers are allowed.

## ⚙️ The script

`js/main.js` runs in strict mode after `DOMContentLoaded` and only enhances what already works without it:

* **Navbar**: transparent at the top of the page, opaque with a blur after 50 px, hidden while scrolling down and shown again on the way up; hamburger menu on mobile that turns into a cross and locks the body scroll.
* **Reveal on scroll**: an `IntersectionObserver` adds a class to the elements entering the viewport, with a 120 ms stagger between the elements of a section.
* **Typing effect** on the title PHOTOGRAPHE and **parallax** on the hero image, both disabled on mobile and under `prefers-reduced-motion`.
* **Lightbox**: opens a photograph full screen, previous and next within the same session, closes with the cross, Escape or a click on the background, keyboard arrows, and a focus trap for accessibility.
* **Back-to-top** button after 500 px of scroll.

Scroll handlers are throttled with `requestAnimationFrame`. The script passes ESLint with the recommended rules and the browser globals.

## 🖼️ The images

The 17 photographs of `assets/images/` are named after the section they illustrate (`hero-portrait.jpg`, `seance-automnale-1.jpg`, `temoignage-julia.jpg`...). They are resized to 2000 px on their longest side (800 px for the testimonial avatars), re-encoded as progressive JPEG at quality 85 with the EXIF metadata removed, and loaded lazily except the hero portrait. `npm run check` fails if an image exceeds 700 kB.

## 🗂️ Repository structure

```text
ophelie-malorey-photographe/
├── index.html, mentions-legales.html
├── css/style.css
├── js/main.js
├── assets/images/
├── sitemap.xml, robots.txt, llms.txt, entities.json, ai-index.json, humans.txt
├── manifest.json, favicon.svg
├── scripts/check-site.mjs
├── docs/                         the brief and the improvements (French), screenshots
├── .github/                      workflows, templates, Dependabot
└── package.json                  linters, pinned versions
```
