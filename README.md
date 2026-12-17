# Hasviel SEO + GEO Audit Skill

![Hasviel SEO + GEO Audit Skill banner](assets/banner.svg)

An agent skill for auditing how findable a website is — in classic search results and in AI-generated answers. It walks an AI coding assistant through on-page and technical SEO, social preview metadata (including the WhatsApp/OpenGraph case), `llms.txt`, structured data, and the content signals that help AI search systems quote a site accurately.

All guidance in this repository is written from scratch for this skill. No third-party text or code is copied.

## What it does

- **On-page SEO:** titles, meta descriptions, heading structure, internal links, image alt text, and keyword intent matched to each page.
- **Technical SEO:** indexability, canonical tags, `robots.txt`, XML sitemaps, status codes, redirect chains, and mobile rendering.
- **OpenGraph and WhatsApp previews:** `og:title`, `og:description`, `og:image` sizing and absolute URLs, plus Twitter/X card tags, so shared links render a proper card instead of a bare URL.
- **GEO/AEO (AI search visibility):** clear entity information, answer-first content structure, quotable facts, and consistency between pages, structured data, and `llms.txt`.
- **`llms.txt`:** a concise, accurate map of the site for language models, kept in sync with real pages.
- **Structured data:** valid Schema.org markup that matches visible content — no invented ratings or reviews.
- **Off-page basics:** the fundamentals worth checking (consistent business details, quality references) without manipulative link schemes.

Findings are grouped by impact, each with the evidence observed and a concrete fix.

## Repository layout

| Path | Purpose |
| --- | --- |
| [`SKILL.md`](SKILL.md) | The skill itself: workflow, checks, and output format |
| [`references/seo-checklist.md`](references/seo-checklist.md) | Tick-box checklist for classic SEO |
| [`references/geo-checklist.md`](references/geo-checklist.md) | Tick-box checklist for AI search visibility |
| [`examples/sample-seo-audit.md`](examples/sample-seo-audit.md) | A fictional worked example showing the expected output |
| [`assets/banner.svg`](assets/banner.svg) | Animated banner used above |

## Install and use

This is a plain Markdown skill. There is nothing to build and no dependency to install.

**Generic skills folder:** copy this repository into the skills directory your agent reads, keeping `SKILL.md` at the top level of the skill folder.

**Claude Code:** place the folder under your project's `.claude/skills/` directory (or your user skills directory), then ask Claude Code to use the SEO + GEO audit skill on your site or codebase.

**Cursor:** add the folder to your project and reference `SKILL.md` from a Cursor rule, or paste its path into the chat when asking for an audit.

Then prompt your assistant with something like:

> Use the SEO + GEO audit skill to review this project. Check metadata, OpenGraph previews, sitemap, robots, structured data, and llms.txt. Report findings by impact with exact fixes.

## Example

See [`examples/sample-seo-audit.md`](examples/sample-seo-audit.md) for a complete sample report. The site, values, and findings in that file are fictional and exist only to show the format.

## Part of Hasviel Studio

This skill is published by [Hasviel Studio](https://hasvielstudio.site), a website scanner that checks a site or codebase with 11 engines across 19 areas — SEO and AI-search visibility among them — and produces 15 specialist prompts for fixing what it finds. The free plan includes 2 scans in total (lifetime), so you can run a full scan of your own site at [hasvielstudio.site](https://hasvielstudio.site) before deciding anything.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Original wording only, and no invented statistics or ranking promises, please.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Hasviel Studio.
