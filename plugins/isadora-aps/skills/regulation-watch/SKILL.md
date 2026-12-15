---
name: regulation-watch
description: Use when a payroll, tax, benefits or employment rule or yearly figure changes, or at year-end and the new year, to find every place on the APS website that still shows the old rule or number, correct it with an official source, get it reviewed, and tell customers, e.g. "the 2027 payroll tax limits are out, update our site", "is our year-end content ready for January?", "the Social Security wage base changed", "Texas raised its minimum wage, what do we need to fix?", "the DOL changed the overtime rule". For a general check of old content, broken links or text quality, use **content-health** instead.
---

# Keep payroll and tax figures current

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.

Then:

1. If `site_overview` (or `start_web`) wasn't called in this conversation, call `site_overview` once.
2. If `freshness.enabled` is false, or no kind of content is listed in `freshness.types`, say: *"To find and fix figures across the site, an administrator needs to turn on content checks in **Settings → Website Assistant**, under **Content freshness**."* Give the link `freshness.settingsUrl` and stop.
3. Note which kinds of content can be searched (`freshness.types`) and which kinds the site has but can't be searched (`types`). You'll tell the user about the second group in Step 4.

## Why this matters

APS sells payroll and compliance. A wrong tax rate, wage base or deadline on its own website hurts trust with customers, prospects and partners. People who review compliance will read your results. So every change needs an official source. Say plainly when something couldn't be confirmed, and offer a review step before anything goes live.

## Style

- Reply in the user's language, warm and in plain words, but precise: give exact figures, effective dates and sources.
- Say "page", "post", "Glossary entry", "figure", "rule", "source", "draft copy for review". Never say post type, report, item ID, ACF, payload or tool names.
- Lead with the answer: one summary line first, details after.
- Show progress as you go ("Searching for the old wage base… found it on 4 pages"). Never make the user wait through a long silent run.

## Step 1 · Pin down what changed

Work out which of these the user wants:

**A. A specific change** (e.g. "the 2027 Social Security wage base").
1. Find the official announcement with web search. Use the sources in `references/payroll-topics.md` first, and also `officialSources` from `site_content_get`.
2. Write down:
   - the new value and the date it takes effect;
   - the source page and its date;
   - the old values the site may still show. Usually that's last year's value, but older ones are often still around too, so list the last three or four years.
3. If you can't find an official source, say so and stop. Never fix a figure on the strength of a news article or a guess.

**B. A seasonal sweep** ("year-end", "new year", "what's out of date for 2027?").
1. Read `references/payroll-topics.md` and pick the yearly figures that are relevant now.
2. Check each one against its official source. Keep only the figures that have actually been announced for the coming year.
3. Show a short table and ask which ones to sweep. The default is all of them.

> **What changes on January 1, 2027** (official sources)
> | Figure | Old | New | Source |
> |---|---|---|---|
> | Social Security wage base | $… | $… | ssa.gov, Oct 2026 |

If a figure for the coming year hasn't been announced yet, say so instead of guessing.

## Step 2 · Find every mention

For each figure or rule:

1. Run `site_content_inventory` with `search` on each kind of content in `freshness.types`, with `limit` 100. Search for:
   - each old value in common spellings, e.g. `176,100`, `$176,100`, `176100`;
   - the name of the figure, e.g. `wage base`, `Social Security`, `minimum wage`;
   - year phrases near the topic, e.g. `for 2025`, `in 2026`, `2026 limit`.
2. Merge the results, and read each candidate with `site_content_get` and `purpose: "facts"`. Follow its `check.instructions`.
3. Keep only claims that present the old figure as **current**. Leave these alone:
   - history that is still true, e.g. *"In 2025, the limit was $176,100"*;
   - worked examples with made-up salaries, e.g. *"an employee earning $50,000"*;
   - quotes and dated news posts, e.g. *"APS announced in 2023…"*.

   If in doubt, list it under "worth a look", not as a change.
4. Look in the page sections too. Product, Industry and Glossary pages keep most of their text in sections, listed in `sectionTexts` with a place such as "Hero › Description". A figure there can be fixed like any other text.
5. Also check the search engine description (`seo` → `shownDescription`). If it repeats the old figure, include it as a change. It's applied with `changes.seo`, not as a suggestion (Step 5).

## Step 3 · Save the findings

For each page with changes, call `site_content_save_report` with `kind: "facts"`. Each item needs:

- `original_text`: copied exactly from the page (from `content` or `sectionTexts`);
- `field`: `"any"` when the text is in a page section;
- `suggested_text`: the same sentence with the corrected figure. Keep the page's wording and style, and change only what is wrong;
- `source`: the official page;
- `severity: "high"` for money, tax, legal and deadline figures.

If the tool warns that a quote isn't on the page, fix the item and save again. Never show the user an item it warns about.

## Step 4 · Show the results

Start with one line, e.g. *"The old wage base still appears on 5 pages: 3 posts, 1 Glossary entry and 1 Product page section."*

Then a numbered list, one block per change:

> **1. "9 Payroll Questions Your Employees Will Ask You"** · post · Fix soon
> **Now:** "…6.2% in Social Security taxes on wages up to $132,900…"
> **Correct for 2027:** "…6.2% in Social Security taxes on wages up to $[new value]…"
> **Source:** Social Security Administration, [page title], [date] (link)

Then, in a line each:

- what you confirmed is still correct;
- what you couldn't confirm, and why;
- kinds of content you couldn't search (from Before you start, step 3), e.g. *"I can't search Products and Industry pages. Ask your administrator to turn them on, or check these pages by hand: …"* List their titles if `site_overview` gives them.

Without waiting to be asked, if you have `show_report`, call it before your chat answer to show the changes as a `suggestions` report (**visual-reporting** has the details): a before/after card per change with its official source, numbered as in the chat.

## Step 5 · Review and apply

Offer these choices, and **recommend the first** for anything about tax, legal or money:

1. **Send for review** (recommended). For each page, call `site_create_draft` with:
   - `source_id` and the item IDs;
   - `status: "pending"`;
   - a `review_note`: one or two sentences on what changed and why, with the official source and its date, e.g. *"Updated the Social Security wage base to the 2027 figure. Source: ssa.gov, Oct 2026."*

   The live pages stay as they are. The copies wait under **Posts → Pending** in WordPress, each with the note and the before/after with sources shown at the top of its editor. The reviewer approves a copy by publishing its changes in WordPress. Give each preview and edit link. If the tool has no `status` option (older website plugin), make plain draft copies and send the links instead.
2. **Fix the live pages now.** Only when the user says they're allowed to approve these changes.
   1. Call `site_update_post` with the item IDs for every page first. The first call only returns a preview.
   2. Show all the Now/New pairs together and ask once: *"These pages are live, so the changes will show right away. Shall I save all of them?"*
   3. After the yes, apply each one with its `preview_token` and `expected_modified` (the `version` from `site_content_get`).
   4. Say that each page's earlier version is saved and can be put back (**undo-change**).
3. **Skip.** Call `site_content_mark_items` with `status: "rejected"`.

The user can mix choices ("fix 1 and 2 live, drafts for the rest"). Repeat back what you'll do before doing it.

**The search engine description**, if it needs the new figure: include it in the same live fix with `changes.seo.description`, or list it in the review note of the draft copy. A draft copy doesn't carry SEO fields, so the reviewer sets them on publishing, or you change them on the live page once the copy is approved.

**When a change can't be applied** (the tool says the text isn't there exactly once, or the website plugin is older and has no `sectionTexts`):
- give the exact old and new text;
- name the section it's in;
- give the page's edit link, so someone can paste the change in WordPress;
- mark the item as `pending`.

## Step 6 · A summary for sign-off

When done, give a short change log the user can paste into an email to their compliance reviewer. If the tools have `site_change_log`, build it from that, for today and these pages (see **change-report**). It records who confirmed each change, the before and after, the sources, and the links to drafts and earlier versions. Otherwise, build it from this session:

> **Website update: 2027 payroll figures** · [today's date]
> | Page | Change | Source | Status |
> |---|---|---|---|
> | 9 Payroll Questions… | Wage base $132,900 → $[new] | ssa.gov (link) | Live, earlier version saved |
> | FICA Taxes (Glossary) | Wage base $176,100 → $[new] | ssa.gov (link) | Draft for review (link) |
> | Payroll (Product) | Hero › Description: wage base $176,100 → $[new] | ssa.gov (link) | Waiting for review (link) |

Without waiting to be asked, if you have `show_report`, call it before your chat answer to show it as a `change-log` report (**visual-reporting** has the details), so the reviewer sees the status of every page at a glance.

Say the user can ask for this list again any time, e.g. *"show me everything we changed this month"*.

## Step 7 · Tell customers (optional)

Offer once: *"Want a short news post for your customers about these changes?"*

If yes, follow the **write-post** skill:
- read two or three recent posts in the same category to match their tone;
- use only the official figures and sources from this session;
- add links to the pages you updated;
- save it as a draft only.

Then offer social media versions with **social-post**, LinkedIn first. If the post is still a draft, say the social posts are for after it's published.

## Step 8 · Next time

If a tool for scheduled tasks or reminders is available, offer a reminder for when the next figures are usually announced (see `references/payroll-topics.md`). Otherwise say they can ask any time: *"Check our site for the new [figure]."*

## Never

- Change a figure without an official source, or on the strength of a news article alone.
- Call a figure wrong only because the post is old, or "fix" history that is correctly dated.
- Invent a figure for a year that hasn't been announced.
- Change, publish or delete anything without the user's clear yes.
- Give legal or tax advice beyond what the official source says. If the user asks what a change means for their own business, say to check with their tax adviser.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Content checks aren't turned on | Say an administrator can turn them on in **Settings → Website Assistant → Content freshness**, with the link. |
| No official source found | Say so, list what you searched, and don't suggest a change. |
| The page changed in the meantime (`conflict`) | Say someone edited the page a moment ago. Read it again and show a fresh before and after. |
| Only editors can change live pages (`forbidden_live`) | Offer draft copies for review instead. |
| A suggestion can't be applied (`item_not_applicable`) | Read the page again: the text may have changed, or it appears more than once. Fix the quote, or give the exact text to paste and the edit link, as in Step 5. |
| Not allowed (403) | The user's account may not have permission. Ask them to check with the site administrator. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
