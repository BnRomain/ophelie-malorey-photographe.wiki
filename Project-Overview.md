# Project overview

## 👩‍🎨 The client

Ophélie Malorey is an independent photographer based in Toulouse (Occitanie, France). She shoots portraits, everyday life, landscapes and travel, and is open to weddings. She works in the Lot and anywhere reachable by train. Her Instagram is [@ophe_les_photos](https://www.instagram.com/ophe_les_photos/).

## 📋 The brief

Ophélie provided a PDF mockup of the site she wanted. The brief, kept in French in [`docs/cahier-des-charges-fr.md`](https://github.com/BnRomain/ophelie-malorey-photographe/blob/main/docs/cahier-des-charges-fr.md), fixed:

* the sections, in the order of the mockup: hero, "Mon travail", "Oeuvres et travaux" with three photo sessions, contact and testimonials;
* the palette (dark olive background, gold accents, off-white text) and the typography (elegant serif, uppercase titles with a wide letter-spacing, italic descriptions);
* the technical constraints: semantic HTML, mobile-first CSS without a framework, vanilla JavaScript for progressive enhancement only, a site usable without JavaScript, optimized images, accessibility.

## 📦 What was delivered

| Date | Delivery |
| --- | --- |
| February 2026 | First complete version of the one-page site, faithful to the mockup, with the animations, the lightbox and the responsive layout |
| June 2026 | SEO and GEO pass: JSON-LD graph, visible FAQ, sitemap with images, `llms.txt` and entity files, legal notice page, single site URL |
| September 2026 | Repository brought to the standard of the other projects: photographs renamed and resized, linters, site check, CI, security and community files (see [CI/CD & automation](CI-CD-and-Automation)) |

Everything added on top of the mockup (grain texture, gold frames, reveal animations, typing effect, parallax, smart navbar, lightbox, accessibility details) is listed in French in [`docs/ameliorations-fr.md`](https://github.com/BnRomain/ophelie-malorey-photographe/blob/main/docs/ameliorations-fr.md).

## 🧭 Choices

* **No framework, no build step.** A one-page showcase does not need one: the files are served as they are, the site loads fast and stays easy to maintain years later.
* **GitHub Pages.** Free, reliable hosting with HTTPS, deployed on every merge to `main`. The site is a project site served under a path, which has one consequence for crawling explained in [SEO and GEO](SEO-and-GEO).
* **Photographs resized for the web.** The camera files (up to 6000 px and 6 MB) are resized to 2000 px at most and re-encoded as progressive JPEG: 5.1 MB in total for the 17 images, down from 44 MB, with no visible loss on a screen.
* **The content belongs to the client.** The code is MIT licensed; the photographs and the texts stay the property of Ophélie Malorey.

## 🏢 Context

The site is a freelance realization delivered under the [OptimizIA.xyz](https://www.optimizia.xyz) brand, and one of its showcased references.
