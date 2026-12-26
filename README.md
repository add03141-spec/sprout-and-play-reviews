# Sprout & Play — Static Amazon Affiliate Review Site

A fast, zero-build, pure HTML5/CSS3/Vanilla JavaScript editorial buying-guide website designed for **US Amazon Associates** review readiness in two niches: **Educational & Wooden Toys** and **Baby & Toddler Gear**.

Live site: https://add03141-spec.github.io/sprout-and-play-reviews/

No frameworks, no npm build step, no product images, and no backend server required — deployed directly to **GitHub Pages**. Visually distinct from its sister sites Desk & Paw, Tech & Tails, Kettle & Skillet, Trail & Rep, and Page & Ink: warm oatmeal background with sage green (`#2D6A4F`) branding, warm sun gold (`#D97706`) CTAs, a blocks-and-sprout logo, and Fraunces headings.

**Audience & COPPA:** Sprout & Play is written for **Adult Parents, Caregivers, and Gift-Givers**. It is not directed to children and does not knowingly collect personal information from children under the age of 13.

## Features

- **Data/Layout Separation**: Homepage ([`index.html`](index.html)) dynamically fetches [`data/articles.json`](data/articles.json) to render the featured showcase, category filter buttons (`All Reviews`, `Educational & Wooden Toys`, `Baby & Toddler Gear`), and instant keyword search.
- **14 In-Depth English Reviews**: 7 Educational & Wooden Toys guides and 7 Baby & Toddler Gear guides inside [`posts/`](posts/), each ~1,100–1,380 words with an FTC/Amazon disclosure banner, buying guide, responsive spec comparison table, 4 product reviews with Pros/Cons/Best For, Related Guides internal links, and 4 `Check Latest Price on Amazon` buttons.
- **Compliance Built In**:
  - Zero `<img>` tags and zero external product images (pure CSS gradients + inline SVG vector art).
  - Price tiers (`$ Budget`, `$$ Mid-Range`, `$$$ Premium`) instead of hardcoded dollar figures.
  - Mandatory Amazon disclosure sentence at the top of every article and in every page footer: *"As an Amazon Associate I earn from qualifying purchases."*
  - All Amazon CTA links use the live Associates tag `01zheming20-20` with `rel="nofollow sponsored noopener"`.
  - Conservative child-safety language: follow manufacturer age ranges and instructions, adult supervision, no safety guarantees.
  - Dedicated [`about.html`](about.html), [`privacy.html`](privacy.html), and [`disclaimer.html`](disclaimer.html) pages linked sitewide. Contact: `add03141@gmail.com`.
- **Search-Engine Ready**: [`sitemap.xml`](sitemap.xml) lists the homepage, static pages, and all 14 reviews (18 URLs) for Google Search Console submission; [`robots.txt`](robots.txt) allows crawling and points to the sitemap.
- **Multi-Agent Ready**: Complete authoring standards and handoff instructions live in [`AGENT_GUIDE.md`](AGENT_GUIDE.md).

## Project Structure

```text
.
├── index.html                  # Magazine-style homepage (loads data/articles.json)
├── about.html                  # Editorial methodology & transparency page
├── privacy.html                # Privacy policy (COPPA, cookies, future AdSense)
├── disclaimer.html             # Affiliate & FTC disclaimer
├── favicon.svg                 # Blocks-and-sprout brand mark
├── css/
│   └── style.css               # Warm oatmeal / sage / sun-gold design system
├── js/
│   ├── main.js                 # Homepage JSON loader, filtering, search, SVG art
│   └── post.js                 # Article reading progress bar & mobile nav
├── data/
│   └── articles.json           # Central metadata index for all reviews
├── posts/                      # 14 full-length product review articles
├── sitemap.xml                 # Search engine sitemap (18 URLs)
├── robots.txt                  # Crawler directives pointing to sitemap.xml
├── AGENT_GUIDE.md              # Strict handoff rules for future AI Agents
└── README.md                   # Setup and deployment guide
```

## Amazon Associates Tag

All product CTA links use the live US Amazon Associates tracking ID `01zheming20-20`:

```text
https://www.amazon.com/s?k=<keywords>&tag=01zheming20-20
```

Contact emails in `about.html` and `privacy.html` are configured to `add03141@gmail.com`.

## Local Preview

Because `index.html` loads `data/articles.json` via `fetch()`, preview the site through any local HTTP server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploying to GitHub Pages

1. Push this repository to GitHub (default branch `main`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. All asset and article paths are relative, so the site works on `https://add03141-spec.github.io/sprout-and-play-reviews/` and custom domains.

## Adding New Articles (For Humans & AI Agents)

Read [`AGENT_GUIDE.md`](AGENT_GUIDE.md) before adding or editing posts to preserve the design system, JSON schema validity, sitemap sync, and Amazon Associates compliance.
