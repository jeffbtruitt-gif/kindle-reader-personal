# REFRESH.md: refreshing the AI Best Practices and Product Management pages on command

Use this when the site owner asks for a refresh, in words such as:

- **"Refresh AI"**: Latest Trends and Claude, below
- **"Refresh trends"**: Latest Trends only
- **"Refresh Claude"**: the Claude pages only
- **"Refresh product management"**: Product Management only

Follow AGENTS.md for writing, front matter, privacy and commits. This is the one case where an article written by an earlier session may be overwritten. A refresh never needs changes to layouts, `_data/` or index pages.

## Scope

The AI pages are about the best general uses of AI, for anyone. They are not specific to liquidity, banking or finance. Mix home, school, nonprofit and workplace examples across many fields. Include a finance item only when it matters to a general reader.

## Before writing

1. Pull the latest `main` and read the current pages. Note the "Last refreshed" date or newest edition date.
2. Research online for what changed since then. Do not rely on memory for product names, plans, models or numbers.
3. Prefer original sources. Say so in the text when a number comes from a company selling AI, or only from a secondary source.

## Latest Trends (`ai-best-practices/latest-trends/`)

- Add a **new dated edition**: `YYYY-MM-DD-ai-trends-<month>-<year>.md`, titled "AI Trends: <Month> <Year>". Older editions stay as the archive. If an edition already has today's date, update it instead.
- Cover about six or seven trends with what each means in practice, including public attitudes and new rules that affect ordinary people or most businesses, then "Articles worth reading" and "Sources".
- Lead with what is new since the last edition. Do not repeat an old item unless it changed.
- Update `ai-best-practices-and-tips.md` in place if advice changed, and its "Last refreshed" date.

## Claude (`ai-best-practices/claude/`)

Overwrite these in place, keep the file names, and update "Last refreshed" on every page you rechecked:

- `claude-1-best-practices.md`: current models, effort advice, advice that is now outdated
- `claude-2-tips-and-tricks.md`: settings, menu names, plans
- `claude-3-products-and-whats-new.md`: keep about the last two months of changes, drop older ones, remove expired offers
- `claude-4-how-people-use-it.md`: add new examples from a mix of fields and everyday life, and retire the weakest
- `claude-5-further-reading.md`: test every link, remove dead ones

Good places to check:

- https://claude.com/changelog
- https://www.anthropic.com/news
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- https://code.claude.com/docs/en/best-practices
- https://claude.com/docs/cowork/safety
- https://academy.claude.com/tutorials
- https://claude.com/customers
- https://www.anthropic.com/research (Economic Index reports)

## Product Management (`product-management/`)

- Add a **new dated edition**: `YYYY-MM-DD-product-management-best-practices-<month>-<year>.md`, titled "Product Management Best Practices: <Month> <Year>". If an edition already has today's date, update it instead.
- Cover about six practices with what each means in practice and how strong the evidence is. Lead with what changed since the last edition.
- Update the three evergreen parts in place if advice changed, and their "Last refreshed" dates. Keep the file names.
- Check survey field dates, not just the year in a report's title. Say when a source sells training or software.
- Good places to check: https://www.svpg.com/, https://www.producttalk.org/, https://www.mindtheproduct.com/, https://www.nngroup.com/ and the yearly Product Focus and State of Product Management surveys.

## Before finishing

- Each article is under about 1,200 words and each built page is under 30 KB.
- Push to `main`, wait for the Pages build, then open the live pages and check that the new text and dates show.
- Tell the owner in a few lines what changed, and what could not be tested.
