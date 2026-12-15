---
name: change-report
description: Use when the user wants to see, review, approve or report what was changed on the website with Claude, e.g. "what did we change this month?", "give me a list of changes for our compliance review", "who approved the change on the pricing page?", "send me a summary of all updates since Monday", "what's waiting for review?". Read-only. For an overview of the whole site, use **weekly-summary**.
---

# Report what was changed on the website

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.
- This skill needs the `site_change_log` tool. If it isn't there, the website plugin is older. Say: *"A full change report needs a newer version of the website plugin. Your site administrator can update it."* Offer what still works: for one page, its recent changes (`lastChanges` in `site_content_get`).
- This skill only reads. It never changes anything.

## Style

- Reply in the user's language, plain and precise. Reviewers (managers, legal, compliance) may read it.
- Say "page", "change", "draft copy", "waiting for review", "source". Never say revision ID, report item, post type or tool names. Keep suggestion IDs (F1, R2) out, unless the user uses them.
- Give exact dates, the exact before and after text, and every source.

## Step 1 · What period and which pages

Work out from the user's message, and ask only if it isn't clear:

- **Period**: "this month", "since Monday", "last quarter". The default is the last 30 days. Repeat it back with dates, e.g. *"December 1–12"*.
- **Pages**: all, one page, or one kind of content (e.g. only posts).

## Step 2 · Read the log

Call `site_change_log` with `since` and `until` (`YYYY-MM-DD`), and `id` or `post_type` if the user narrowed it. Use `limit` 200 for longer periods.

## Step 3 · Show the report

Start with one summary line, e.g. *"December 1–12: 7 changes on 5 pages. 4 are live, 2 are waiting for review, 1 was undone."*

Then a table, newest first:

> | Date | Page | What changed | Source | Status | Confirmed by |
> |---|---|---|---|---|---|
> | Dec 11 | Pricing | "from $49 a month" → "from $59 a month" | (no source given) | Live | Olena |
> | Dec 10 | Tax guide for small businesses | Yearly limit updated | official tax office page (link) | Waiting for review (link) | Olena |

How to fill it:

- **What changed**: from `changes` (before → after, shortened), or from the suggestions applied (`items`: description, before, after).
- **Source**: the `source` of each suggestion. If a change has no source, write "no source given". Reviewers need to see that.
- **Status**:
  - `updated` → **Live**;
  - `drafted` → **Draft copy** (link);
  - `sent_for_review` → **Waiting for review** (link), or **Published** if the copy's `status` is now `publish`;
  - `restored` → **Earlier version restored**.
- **Confirmed by**: `by`, the person whose yes saved it.

Under the table, in one line each, only if there are any:

- copies still waiting for review, with links;
- changes without a source;
- that only changes made with the assistant are listed, and edits made directly in WordPress are in each page's **Revisions**. Say this once.

Without waiting to be asked, if you have `show_report`, call it before your chat answer to show it as a `change-log` report (**visual-reporting** has the details): the totals, a timeline of the changes and the same table. Reviewers can read it at a glance, and the table stays in the chat to copy.

## Step 4 · Offer next steps

Offer one or two, by number:

1. **A version to send**: the same report as plain text, ready to paste into an email, with a title such as *"Website changes, December 1–12"*.
2. **Open a change**: the details of one entry, with full before and after and the link to the earlier version.
3. **Undo a change**: use **undo-change**.
4. **Remind about copies waiting for review**: list them with their links, so the user can forward them.

## Never

- Change, publish, approve or undo anything in this skill.
- Leave out changes because they look small, or invent sources, names or dates.
- Show visitors' or customers' personal data.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| No `site_change_log` tool | Say a newer website plugin is needed, and offer `lastChanges` for one page. |
| No changes in the period | Say so in one line, and offer a longer period. |
| Not allowed (403) | The user's account may not have permission to see all pages. Show what's available, and suggest asking the site administrator. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
