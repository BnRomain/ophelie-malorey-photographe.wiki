# SEO and GEO

SEO makes the site understandable by search engines. GEO (generative engine optimization) does the same for the AI assistants that now answer questions like "a photographer in Toulouse for a portrait session": the site must give them clean, consistent facts to cite.

## 🧩 Structured data

The `<head>` of the home page embeds a JSON-LD `@graph` with four nodes:

| Node | What it says |
| --- | --- |
| `LocalBusiness` and `ProfessionalService` | Name, description, address (Toulouse, Occitanie), area served (Toulouse, the Lot, Occitanie), the services offered, price range on quotation, phone, e-mail, social profiles (`sameAs`) |
| `Person` | Ophélie Malorey, photographer, her portrait, her profiles, linked to the business as its founder |
| `WebSite` | The site itself, in French, published by the person |
| `FAQPage` | The five questions and answers of the FAQ section |

The FAQ is **visible on the page** (a native `<details>` accordion) with the same answers as the schema: where she shoots, what she offers, weddings, pricing on quotation, how to book. Long-tail questions are what visitors and assistants ask.

## 🏷️ Metadata

* A title of about 60 characters with the keywords: "Ophélie Malorey - Photographe Portrait & Mariage à Toulouse".
* A description, `robots` with `max-image-preview:large`, geo tags (`FR-31`, Toulouse).
* Open Graph and Twitter cards with a real photograph, its size and an alternative text.
* A canonical URL on both pages.
* A monogram SVG favicon and a PWA manifest.

## 🤖 Machine-readable files

| File | Role |
| --- | --- |
| `sitemap.xml` | The two pages and the featured images, with captions |
| `robots.txt` | Everything allowed, with explicit entries for the AI crawlers (GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended) and the sitemap URL |
| `llms.txt` | A summary of the photographer for language models: about, services, area, contact, and instructions (cite the site, never invent prices or contact details) |
| `entities.json`, `ai-index.json` | The entities and the endpoints of the site in JSON |
| `humans.txt` | Who made the site |

## 🔗 One URL everywhere

The canonical URL, Open Graph, JSON-LD, sitemap, `robots.txt`, `llms.txt` and the entity files all point to `https://bnromain.github.io/ophelie-malorey-photographe/`. `npm run check` fails on any other `bnromain.github.io` URL, so a future change of URL cannot be half done.

GitHub does not redirect the URL of a project site when its repository is renamed: after the rename of September 2026, the old address returns a 404 and every external link must point to the new one.

## 📈 Measured result

The RoastMyUrl audit of June 2026 rated the site 79 out of 100 after this pass, up from 67 before it.

## ⚠️ Known limit

The site is a GitHub Pages *project* site, served under a path. Crawlers only read `robots.txt` and `sitemap.xml` at the root of a domain (`bnromain.github.io/robots.txt`), so these two files are best-effort. Pointing a custom domain at the repository would serve the site at the root of that domain and lift the limit; it was not part of the delivery.
