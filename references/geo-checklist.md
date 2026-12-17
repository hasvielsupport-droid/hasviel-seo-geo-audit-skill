# GEO/AEO Checklist — AI Search Visibility

Tick-box companion to [`../SKILL.md`](../SKILL.md), covering whether AI answer systems can find, understand, and quote the site accurately.

## Answer-first content

- [ ] Key pages open with a direct, self-contained answer to their main question.
- [ ] The first paragraph of each key page is quotable and true on its own.
- [ ] Question-shaped headings are followed immediately by their answers.
- [ ] Important facts are plain text, not locked inside images or demos only.

## Entity clarity

- [ ] What the product is, who it is for, and how it works are stated plainly.
- [ ] Pricing and limits are stated exactly and consistently everywhere.
- [ ] Name, description, and contact details match across site, structured data, `llms.txt`, and profiles.
- [ ] Real numbers are used; no invented statistics, ratings, or user counts.

## Quotable specifics

- [ ] Features are named and described concretely, not as superlatives.
- [ ] Steps, requirements, and limitations are written out, including honest limits.
- [ ] Claims link to primary sources where they exist.
- [ ] Original data or experience is labelled as such.

## Freshness

- [ ] Articles show published and updated dates.
- [ ] Stale pages are updated in place, not duplicated at new URLs.
- [ ] Changed facts (pricing, limits, features) are updated on every page that states them.

## llms.txt

- [ ] `llms.txt` exists at the site root with a concise site summary.
- [ ] Key pages are listed in priority order with one-line factual descriptions.
- [ ] Every listed URL resolves and matches the canonical sitemap.
- [ ] Pricing, limits, and feature claims in `llms.txt` match the live site.
- [ ] Removed or renamed pages are removed from `llms.txt` too.

## Crawler access

- [ ] `robots.txt` rules for AI crawlers are deliberate and documented.
- [ ] Public content intended for citation is not accidentally blocked.
- [ ] Structured data supports the same facts the visible copy states.
