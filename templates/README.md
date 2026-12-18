# SEO, GEO and AEO templates

Copy-ready starter files for technical SEO and AI search visibility. Replace every `example.com` placeholder, business name, date and description with real values before publishing — never ship placeholder text.

| File | Where it goes | What it does |
| --- | --- | --- |
| [`robots.txt`](robots.txt) | Site root: `/robots.txt` | Allows search and AI crawlers, blocks private/duplicate paths and points to the sitemap. |
| [`sitemap.xml`](sitemap.xml) | Site root: `/sitemap.xml` | Lists indexable canonical URLs with last-modified dates for search engines. |
| [`llms.txt`](llms.txt) | Site root: `/llms.txt` | A concise, linked summary of the business for AI assistants and answer engines (GEO/AEO). |
| [`meta-tags.html`](meta-tags.html) | Inside `<head>` on every page | Title, description, canonical, robots, OpenGraph and Twitter/X card tags. |
| [`structured-data.jsonld`](structured-data.jsonld) | Inside a `<script type="application/ld+json">` tag | Schema.org Organization, WebSite, WebPage, BreadcrumbList and FAQPage data. |

## Checklist after copying

1. Use one canonical domain (with or without `www`) everywhere.
2. Give every page a unique title and meta description.
3. Make sure FAQ structured data matches the visible page text.
4. Validate the JSON-LD and submit the sitemap in Google Search Console.
5. Re-run the SEO/GEO audit skill after deployment.

By [Hasviel Studio](https://hasvielstudio.site).
