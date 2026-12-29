# AGENTS.md: rules for anyone committing articles

Read this before you commit. The site is read on a Kindle's built-in browser, so simple, plain articles are the goal.

## File layout

- Dated article: `<section>/YYYY-MM-DD-short-slug.md` (for example `liquidity/2026-12-04-fed-repo-usage.md`)
- Evergreen article: `<section>/short-slug.md` (for example `liquidity/lcr-basics.md`)
- `<section>` must be a folder listed in `_data/sections.yml`. Some sections are sub-sections inside a parent folder. Current sections:
  - `liquidity` (Liquidity)
  - `liquidity/news` (Liquidity News): dated news articles
  - `liquidity/information` (Liquidity Information): evergreen explainers
  - `liquidity/empyrean-project` (Liquidity Empyrean Project): project notes. Public site: nothing confidential.
  - `ai-best-practices` (AI Best Practices): a top-level section, for general use and not tied to liquidity. It holds the two sub-sections below, no articles of its own
  - `ai-best-practices/latest-trends` (Latest Trends): one dated edition per refresh, plus a tips page
  - `ai-best-practices/claude` (Claude): evergreen pages about using Claude
  - `product-management` (Product Management): a top-level section. One dated best-practices edition per refresh, plus three evergreen parts
- If you are asked to "refresh AI", "refresh trends", "refresh Claude" or "refresh product management", follow [REFRESH.md](REFRESH.md).
- For a sub-section, the file path and `section:` value both use the full path, for example `liquidity/news/2026-12-09-fed-proposal.md` with `section: liquidity/news`.
- Add new files, or overwrite only files you created. Do not edit anything else: no layouts (`_layouts/`, `_includes/`), no `_data/`, no `_config.yml`, and no `index.md` or `archive.md` files. The index pages are generated automatically from your front matter, so you never need to touch them.

## Front matter (required on every article)

```yaml
---
title: Plain, specific title
section: liquidity          # the section folder name
type: dated                 # or: evergreen
date: 2026-12-04            # required for dated, omit for evergreen
summary: One sentence shown on index pages.
---
```

- Write `date` as an unquoted `YYYY-MM-DD` that matches the file name. Dates are read as Chicago time.
- Do not add a `layout:` line. The article layout is applied automatically.
- `title` and `summary` are plain text with no markdown or HTML.

## Writing rules

- Plain markdown only: `##` headings, paragraphs, bullet lists, **bold**. No tables, images, HTML, footnotes or embedded media.
- Do not repeat the title as a heading. The layout prints it. Start sections with `##`.
- Keep articles under about 1,200 words. If an article is longer, split it into parts (for example `...-part-1.md` and `...-part-2.md`) and link each part to the next with a plain relative link.
- Open with a 2 to 3 sentence summary, then the detail.
- Keep paragraphs short (2 to 4 sentences). The e-ink screen redraws slowly.
- Cite sources as plain markdown links in a final `## Sources` section.
- **This site is public.** Never include credentials, private account details, or anyone's confidential information.

## Reading order (how Previous and Next work)

Within a section, articles are chained in this order: dated articles newest first, then evergreen articles A to Z. **Next** moves down that list (to older articles); **Previous** moves up it. The section page shows **Latest** (the newest dated article), then **Evergreen**, then **Archive** (newest 30 dated articles, with a link to the full archive).

## Commit rules

- Commit directly to `main`.
- Message format: `add: <section>/<filename>` or `update: <section>/<filename>`
  - Example: `add: liquidity/2026-12-04-fed-repo-usage.md`
- One article per commit where practical.
- GitHub Pages rebuilds the site within a minute or two of each push.
