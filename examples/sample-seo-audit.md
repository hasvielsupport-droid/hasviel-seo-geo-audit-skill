# Sample SEO + GEO Audit (Fictional Example)

> **Fictional example.** "Northwind Pantry", its domain, pages, and findings below are invented to demonstrate the output format of this skill. They are not measurements of any real website.

## SEO + GEO audit — northwind-pantry.example (fictional)

**Summary:** The site is indexable and its sitemap is clean, but shared links render without a preview image, two key pages share the homepage title, and pricing facts differ between the pricing page and `llms.txt`, which risks AI answers quoting the wrong price.

### Critical

- **WhatsApp preview image missing** — `og:image` on all pages uses a relative path (`/images/share.jpg`), which several scrapers ignore, so shared links show as bare URLs. Fix: use the absolute HTTPS URL and a 1200×630 image, then re-verify the preview after allowing for scraper caching.
- **Stale pricing in llms.txt** — `llms.txt` states a monthly price that the pricing page no longer shows. Fix: update `llms.txt` to the current price and add it to the checklist used whenever pricing changes.

### Important

- **Duplicate titles** — the menu and delivery pages both carry the homepage title. Fix: give each page a unique title naming its topic, for example "This Week's Menu — Northwind Pantry".
- **No answer-first opening** — the delivery page opens with brand storytelling and states delivery days only near the footer. Fix: open with one sentence stating where and when delivery happens, then keep the story below it.
- **Structured data claims unshown ratings** — product markup includes a star rating that appears nowhere on the visible page. Fix: remove the rating from markup until real, visible reviews exist.

### Improvements

- **Question headings** — the FAQ answers real questions but headings are single words ("Delivery", "Refunds"). Fix: phrase headings as the questions customers ask, with the answer directly underneath.
- **Sitemap lastmod noise** — every URL shows today's date on each deploy. Fix: emit `lastmod` only when page content actually changes.

### Verified healthy

- `robots.txt` allows the public site and references the sitemap.
- Canonical tags are present and consistent, including on parameterised URLs.
- Articles show published and updated dates, and updates happen in place.

---

Produced with the format defined in [`../SKILL.md`](../SKILL.md). Again, this example is fictional.
