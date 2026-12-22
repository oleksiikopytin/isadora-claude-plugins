# ✅ Check the facts

Checks that numbers, prices, rules, laws, deadlines, dates and names on a page are still correct today, against current official sources on the web.

## 1. Choose the pages

- A page the user named: that one.
- "Is anything outdated?" with no page: start with the content that hasn't been updated for the longest time (`site_content_inventory`, `filter: "stale"`, `orderby: "oldest"`, `limit: 5`). Tell the user which pages you'll check first and why, in one line.
- One page at a time. Show its result, then ask whether to go on.

## 2. Check one page

1. Read it with `site_content_get` and `purpose: "facts"`. Follow `check.instructions` exactly: they carry today's date, the site's own official sources and what matters for this kind of content.
2. Find the time-sensitive claims: numbers and statistics, rates and prices, thresholds, laws and rules, deadlines and dates, "this year", "currently", "the latest", product names and versions, people in their roles.
3. Check each one with web search. Trust the site's official sources first, then other official sites (government, regulator, the company itself), then well-known publications. Keep the address of every source.
4. Save with `site_content_save_report`, `kind: "facts"`. Every suggested change needs the exact current text copied from the page and the corrected text. If it returns warnings that a quote isn't on the page, fix the suggestion and save again. Never show the user a suggestion it warns about.

Still correct → not a problem. Changed → a suggestion with the source. Couldn't confirm → say so, don't guess.

## 3. Show the result

Start with one line, with the plain status (see **Plain words for the results** in `SKILL.md`), e.g. *"❗ Out of date: 2 things have changed since this was written. Everything else is still correct."*

Then a numbered list, one block per change:

> **1. Yearly energy grant limit** · Fix soon
> **Now on the page:** "The limit is €40,000 a year."
> **Correct today:** "The limit is €50,000 a year."
> **Source:** Official government page, updated March 2026 (link)

Then, in one or two lines:

- what you confirmed is still correct ("The 3 deadlines on the page are still right.");
- what you couldn't confirm, so the user can check it ("I couldn't find a current source for the 15% figure. Do you know if it's still right?").

Without waiting to be asked, if you have `show_report`, call it before your chat answer to show the changes as a `suggestions` report (**visual-reporting** has the details): a before/after card per change, with its source, numbered as in the chat.

Then follow **Let the user decide** in `SKILL.md`.

## Rules

- Always give the source for every change. No source, no change.
- Never call a page out of date because of its age.
- Wrong legal, money or safety information, or the page's key numbers, are **Fix soon**.
- If the user knows better ("that rate is still right for our clients"), believe them and skip the suggestion.
