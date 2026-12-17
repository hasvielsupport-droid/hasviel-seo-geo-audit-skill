---
name: hasviel-seo-geo-audit-skill
description: Audit a website for classic SEO and AI-search visibility (GEO/AEO) — on-page metadata and headings, technical indexability, robots.txt and sitemaps, canonical tags, OpenGraph/WhatsApp link previews, structured data, llms.txt, and answer-first content structure. Use when reviewing a site or codebase for search findability, broken share previews, or absence from AI-generated answers.
version: 1.0.0
author: Hasviel Studio
license: MIT
---

# SEO + GEO/AEO Audit

## Purpose

A site can be invisible in two different ways: search engines cannot index or rank its pages, or AI answer systems cannot understand, trust, or quote its content. This skill audits both. It separates what is broken (fix it), what is missing (add it), and what is merely unproven (do not claim it), and it never promises rankings.

## When to use this skill

- A new site or redesign is about to launch and needs a findability pass.
- Pages exist but do not appear in search, or appear with wrong titles and descriptions.
- Links shared on WhatsApp or social platforms show no preview card, or the wrong image.
- AI assistants describe the product incorrectly, or never mention it.
- A sitemap, `robots.txt`, or `llms.txt` was generated once and never verified again.

## Ground rules

1. **Verify, do not assume.** Read the actual tags, files, and status codes. A framework default is a claim until you have seen the output.
2. **No invented proof.** Never add fake ratings, reviews, user counts, or awards to structured data or copy. Markup must match visible content.
3. **No ranking promises.** Report defects and gaps with expected effect described qualitatively ("this page cannot be indexed"), not as guaranteed positions.
4. **One canonical truth.** Titles, descriptions, structured data, `llms.txt`, and social profiles should describe the same entity the same way.
5. **Fix order matters.** Indexability first, then metadata and previews, then content depth. Polishing copy on a blocked page wastes the work.

## Workflow

1. **Inventory.** List the public routes, then fetch or read each page's rendered head: title, description, canonical, robots directives, OpenGraph/Twitter tags, and structured data.
2. **Crawl files.** Read `robots.txt`, the XML sitemap(s), and `llms.txt` if present. Cross-check them against the real route list.
3. **Run the checks** below.
4. **Group findings** as Critical (blocks indexing or sharing), Important (weakens ranking or quoting), and Improvements (worth doing, low urgency).
5. **Write fixes** as exact tag values, file lines, or copy edits — ready to paste, with placeholders clearly marked for owner-supplied facts.

## Checks: on-page SEO

- Each indexable page has a unique, descriptive `<title>` (roughly 50–60 characters) that names the topic and, where sensible, the brand.
- Meta descriptions are unique per page, written as an honest summary with a reason to click, not a keyword list.
- Exactly one `<h1>` per page stating the page's topic; heading levels descend in order without skipping for styling reasons.
- The page's primary keyword or question matches search intent: the content actually answers what the title promises.
- Internal links use descriptive anchor text and connect related pages; important pages are reachable within a few clicks of the homepage.
- Images carry meaningful `alt` text (empty `alt=""` only for pure decoration), sensible file names, and dimensions that prevent layout shift.
- URLs are short, readable, lowercase, and stable; changing a URL ships with a redirect from the old one.

## Checks: technical SEO

- Indexable pages return HTTP 200, are not blocked by `robots.txt`, and carry no accidental `noindex` (a common staging leftover).
- Every page declares a canonical URL pointing at its preferred version; parameter and tracking variants canonicalise to the clean URL.
- `robots.txt` allows the public site, blocks only genuinely private or duplicate areas, and references the sitemap location.
- The XML sitemap lists canonical, indexable URLs only — no redirects, no 404s, no `noindex` pages — and `lastmod` values are truthful, not regenerated daily for every URL.
- Redirects are single-hop 301s for permanent moves; chains and loops are flagged with the full path.
- The site works over HTTPS everywhere, with no mixed-content assets and no HTTP duplicates competing with the canonical.
- Pages render their main content without requiring interaction, and remain usable at mobile widths; content hidden behind tabs or accordions is still present in the HTML.
- Duplicate or near-duplicate pages (print views, filter combinations, tag archives) are canonicalised, consolidated, or kept out of the index deliberately.

## Checks: OpenGraph and WhatsApp previews

WhatsApp, Facebook, LinkedIn, and similar apps build link previews from OpenGraph tags. A missing or broken tag is why a shared link shows as a bare URL.

- `og:title` and `og:description` are present per page and match the page's real topic — not the homepage text pasted everywhere.
- `og:image` uses an **absolute** HTTPS URL (relative paths are ignored by several scrapers) pointing at a real, publicly reachable image.
- The preview image is large enough to render as a card — 1200×630 pixels is the widely supported target — and stays legible at thumbnail size.
- `og:url` matches the canonical URL, and `og:type` fits the page (`website`, `article`, and so on).
- Twitter/X card tags (`twitter:card`, `twitter:title`, `twitter:description`, `twitter:image`) are present, or consciously rely on the OpenGraph fallback.
- After changing tags, note that scrapers cache previews; verify with the platform's own debugger or a fresh URL parameter rather than assuming the fix failed.

## Checks: structured data

- Schema.org markup (usually JSON-LD) describes what is visibly on the page: organisation, product, article, FAQ, breadcrumb, as applicable.
- Required properties for the chosen type are present and correctly typed; URLs are absolute; dates are real.
- No invented ratings, review counts, prices, or availability. If the page does not show it, the markup must not claim it.
- One entity, one description: name, logo, and URL in structured data match the site header, footer, and social profiles.

## Checks: GEO/AEO — AI search visibility

Generative engine optimisation (GEO) and answer engine optimisation (AEO) concern whether AI systems can find, understand, and quote the site accurately.

- **Answer-first structure:** key pages open with a direct, self-contained answer to their main question, then expand. A model quoting the first paragraph should quote something true and complete.
- **Clear entity facts:** what the product is, who it is for, what it costs, and how it works appear as plain statements, not only inside images, videos, or interactive demos.
- **Quotable specifics:** real numbers, named features, and concrete steps are stated exactly, and kept consistent everywhere they appear. Vague superlatives give a model nothing to cite.
- **Question-shaped headings:** sections that answer real user questions use those questions (or close paraphrases) as headings, with the answer immediately below.
- **Freshness signals:** articles show published and updated dates; stale pages are updated in place rather than duplicated with a new URL.
- **Source-worthiness:** claims link to primary sources where they exist, and original data or experience is labelled as such.
- **Crawler access:** `robots.txt` decisions about AI crawlers are deliberate and documented, not accidental side effects of a copied template.

## Checks: llms.txt

- An `llms.txt` file at the site root gives language models a concise map: what the site is, its key pages with one-line descriptions, and links to the most useful content.
- Every URL in it resolves, is canonical, and matches the live sitemap; removed pages are removed from `llms.txt` too.
- Descriptions are factual and current — pricing, limits, and feature claims match the site itself. An outdated `llms.txt` teaches models outdated facts.
- It stays a map, not a dump: the pages that matter, in priority order, without marketing filler.

## Checks: off-page basics

- Business name, description, and contact details are consistent across the site, directories, and social profiles.
- The site is referenced by relevant, genuine sources; flag manipulative link schemes as a risk, never recommend them.
- Branded search results show the correct site with a sensible title; if not, treat it as an entity-clarity problem first.

## Output format

```markdown
## SEO + GEO audit — <site or project>

**Summary:** <three or four sentences: indexable or not, preview health, AI-visibility state>

### Critical
- **<Finding>** — <evidence: tag, file, or URL> · Fix: <exact change>

### Important
- ...

### Improvements
- ...

### Verified healthy
- <checks that passed, so they are not re-litigated next audit>
```

## Companion files

- [`references/seo-checklist.md`](references/seo-checklist.md) — tick-box list for classic SEO.
- [`references/geo-checklist.md`](references/geo-checklist.md) — tick-box list for AI search visibility.
- [`examples/sample-seo-audit.md`](examples/sample-seo-audit.md) — a fictional worked example of the output format.
