# CI/CD & automation

## 🚀 Why automate a static site?

The site was built in 2025 and given its SEO and GEO pass in June 2026: two pages, a stylesheet and a script. In September 2026, I applied to it the CI/CD, automation and security setup first built on my [jpeg-compression](https://github.com/BnRomain/jpeg-compression) project, then on [tracker-powerlifting](https://github.com/BnRomain/tracker-powerlifting), [dog-breed-classification](https://github.com/BnRomain/dog-breed-classification) and [himalayan-expedition-success](https://github.com/BnRomain/himalayan-expedition-success): linters, a consistency check of the site, dependency updates and security scanning. For a client site, the check matters most: a broken image, a stale URL in the sitemap or a 6 MB photograph can no longer reach `main`.

---

## 🔄 Continuous integration with GitHub Actions

On every `push` to `main` and on every **pull request**, the following jobs run:

| Job | File | Purpose |
| --- | --- | --- |
| `lint` | `ci.yml` | html-validate on the two pages, stylelint on the stylesheet, ESLint on the scripts |
| `site` | `ci.yml` | `scripts/check-site.mjs`: valid JSON and JSON-LD, well-formed sitemap listing only files of the repository, every referenced file exists, a single site URL, every image under 700 kB. The page weight goes to the job summary |
| `docs` | `ci.yml` | markdownlint on every Markdown file, then lychee in offline mode for the links to files, the heading anchors and the images of the Markdown and HTML files |
| `dependency-review` | `dependency-review.yml` | blocks a pull request that adds a dependency with a known vulnerability of moderate severity or higher |
| CodeQL | GitHub default setup | security analysis of the JavaScript and of the workflows |

```text
        Push / Pull Request
                 ↓
           GitHub Actions
     ↙       ↓        ↓       ↘
   lint     site     docs   dependency-review
     ↘       ↓        ↓       ↙
              CodeQL
                 ↓
              ✅ / ❌
                 ↓
          GitHub Pages (main)
```

## 🔒 Branch protection

A ruleset protects `main`:

* no deletion, no force push;
* every change goes through a pull request;
* the pull request can only be merged once `lint`, `site`, `docs` and `dependency-review` pass.

## 🤖 Dependabot

Dependabot checks every week:

* the development tools pinned in `package.json` (html-validate, stylelint, ESLint and their configurations), none of which ships with the site;
* the GitHub Actions used by the workflows.

Patch and minor updates are grouped in one pull request per ecosystem, major ones get their own. The `dependabot-automerge.yml` workflow enables auto-merge on all of them: GitHub merges the pull request once the required checks of `main` pass, and a failing check keeps the pull request open. The files Dependabot updates have no code owner in `CODEOWNERS`, so its pull requests request no review. Dependabot security updates are also enabled.

## 🛡️ Security

* **CodeQL** on JavaScript and GitHub Actions.
* **Secret scanning** with push protection: a commit containing a credential is rejected.
* **Private vulnerability reporting**, described in the [security policy](https://github.com/BnRomain/ophelie-malorey-photographe/blob/main/SECURITY.md).
* **Least privilege**: the workflows only get read access to the repository, except the auto-merge workflow, which needs to write to pull requests.
* The site is static, with no server-side code, no form, no cookie and no third-party script; external links open with `rel="noopener noreferrer"`.

## 📦 Releases

Versions follow [Semantic Versioning](https://semver.org/) and are published as [GitHub releases](https://github.com/BnRomain/ophelie-malorey-photographe/releases) with a `vX.Y.Z` tag. GitHub generates the release notes from the merged pull requests, grouped by label (`.github/release.yml`), and `CHANGELOG.md` keeps the history in the [Keep a Changelog](https://keepachangelog.com/) format.

* **v1.0.0** (June 12, 2026): the version delivered to the client after the SEO and GEO pass.
* **v1.1.0** (September 16, 2026): the repository renamed `ophelie-malorey-photographe`, the photographs resized, the linters, the site check and the automation.

## 🤝 Community standards

The repository provides everything GitHub lists in its community profile: a README, a `LICENSE` (MIT, for the code), a [contributing guide](https://github.com/BnRomain/ophelie-malorey-photographe/blob/main/CONTRIBUTING.md), a [code of conduct](https://github.com/BnRomain/ophelie-malorey-photographe/blob/main/CODE_OF_CONDUCT.md) (Contributor Covenant 2.1), a [security policy](https://github.com/BnRomain/ophelie-malorey-photographe/blob/main/SECURITY.md), issue forms, a pull request template and `CODEOWNERS`.
