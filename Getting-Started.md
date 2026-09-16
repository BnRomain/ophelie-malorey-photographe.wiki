# Getting started

## 👀 See the site

The site is online at [bnromain.github.io/ophelie-malorey-photographe](https://bnromain.github.io/ophelie-malorey-photographe/). Every merge to `main` deploys it.

## 💻 Run it locally

The site is static and has no build step. Clone the repository and open `index.html`, or serve the folder to get the same behaviour as GitHub Pages:

```bash
git clone https://github.com/BnRomain/ophelie-malorey-photographe.git
cd ophelie-malorey-photographe
python -m http.server 8000      # then open http://localhost:8000/
```

## 🧪 Linters and site check

Node.js 22 is only needed for the development tools, pinned in `package.json`:

```bash
npm ci
npm run lint                    # html-validate, stylelint and ESLint
npm run check                   # scripts/check-site.mjs
```

| Command | What it checks |
| --- | --- |
| `npm run lint:html` | `index.html` and `mentions-legales.html` with html-validate (recommended rules, no inline style) |
| `npm run lint:css` | `css/style.css` with stylelint-config-standard |
| `npm run lint:js` | `js/main.js` and `scripts/` with ESLint (recommended rules) |
| `npm run check` | The JSON files and the JSON-LD parse, the sitemap is well formed and only lists files of the repository, every file referenced by the pages exists, a single site URL is used, every image stays under 700 kB |

To check the Markdown files like the CI does:

```bash
npx markdownlint-cli2
lychee --offline --include-fragments .
```

## 🖼️ Add or replace a photograph

1. Resize it to 2000 px on its longest side at most and export it as a progressive JPEG (quality 85 is enough), under 700 kB.
2. Save it in `assets/images/` with a kebab-case name after the section it illustrates.
3. Reference it in `index.html` with a descriptive `alt`, `loading="lazy"` and, in a session grid, the `data-lightbox` attribute of its session.
4. If it is a featured image, add it to `sitemap.xml` and, if relevant, to the JSON-LD.
5. Run `npm run lint` and `npm run check`.

## ✏️ Change the content

The texts are in `index.html`; the contact details also appear in the JSON-LD, in `llms.txt` and in the legal notice, so update them together. The FAQ answers must stay identical in the section and in the `FAQPage` schema.
