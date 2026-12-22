# 🕒 Content that needs attention

A quick overview of what deserves a look: content that hasn't been updated for a long time, and suggestions from earlier checks still waiting. It reads only, and changes nothing.

## 1. Gather

1. From `site_overview` → `freshness`:
   - `types`: per kind of content, how many are published, not updated for `staleMonths`+ months, already checked, left out;
   - `review`: pages with suggestions still waiting, how many, and how important.
2. For each kind of content with old pages: `site_content_inventory` with `filter: "stale"`, `orderby: "oldest"`, `limit: 10`. Each result has the title, link and how long since it was last edited.

## 2. Show it

Start with one line, e.g. *"Most of your content is in good shape. 7 posts haven't been updated for over a year, and 3 suggestions from the last check are waiting."*

Then, only the sections that have something:

> **⏳ Waiting from earlier checks**
> - *"Energy-saving tips for small offices"* · 2 suggestions · Fix soon
>
> **🕒 Not updated for a long time** (oldest first)
> 1. *"Our 2022 services guide"* · last updated 2 years ago
> 2. *"Meet the team"* · 18 months ago

Say how long ago in words ("2 years ago", "8 months ago"), not dates.

Without waiting to be asked, if you have `show_report`, call it before your chat answer to show it as a `content-overview` report (**visual-reporting** has the details): how much of each kind of content is up to date, not updated for a long time, or left out, and the waiting suggestions by priority.

Add one sentence, so the list isn't read as a list of mistakes: *"Being old doesn't mean being wrong. These are just the best places to look first."*

## 3. Suggest what to do next

For each old page, offer in plain words, and let the user pick by number:

- **Check the facts**: are numbers, prices, rules and dates still right? → `verify-facts.md`
- **Improve the text** → `improve-content.md`
- **Check the links** → `broken-links.md`
- **Leave it out of future checks**: when the user says the page will never need updating (e.g. a past event). `site_content_exclude` with their reason.

For suggestions still waiting: read the page (`site_content_get`), show its waiting suggestions in plain words, then follow **Let the user decide** in `SKILL.md`.

## 4. Nothing to show

If nothing is old and nothing is waiting, say so in one cheerful line and suggest a quick links check.
