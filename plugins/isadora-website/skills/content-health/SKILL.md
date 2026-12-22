---
name: content-health
description: Use when the user wants to check or improve the content already on their website - broken or moved links, pages or posts that haven't been updated in a long time or need attention, information that may be outdated or wrong (facts, numbers, prices, rules, laws, dates, names), or suggestions to make existing text better - e.g. "can you check if there are any broken links?", "is any information on our website outdated?", "help me improve the content on our website", "which pages need attention?", "check our blog posts". Also when the user wants to apply, skip or look at suggestions from an earlier content check. Not for writing new posts or one-off text changes.
---

# Keep the website's content healthy

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.

Then:

1. If `site_overview` (or `start_web`) wasn't called in this conversation, call `site_overview` once. Its `freshness` part says which kinds of content can be checked, how many haven't been updated for a long time, and which suggestions from earlier checks are still waiting.
   If there is no `site_overview` tool, the site's website plugin is too old for content checks. Say plainly: *"Content checks need a newer version of the website plugin on your site. Your site administrator can update it."* Then offer what still works, such as **edit-page-text** or **seo-check**. Don't try to check content another way.
2. If `freshness.enabled` is false or no kind of content is listed, say plainly: *"Content checks aren't turned on for your site yet. An administrator can turn them on in **Settings → Website Assistant**, under **Content freshness**."* Give the link `freshness.settingsUrl`. Don't try to read content another way.

## Style

- Reply in the user's language, warm and in plain words. Write for someone who has never seen WordPress's admin.
- Say "page", "post" and the site's own names for its kinds of content, "link", "suggestion", "check". Never say post type, report, item ID, payload, HTTP code, 301, ACF, excerpt, meta description or tool names. If a word is unavoidable, explain it in a few words, e.g. "the short text under the title in Google".
- Lead with the answer: one summary line first, details after.
- Number suggestions 1, 2, 3 in the chat. Keep their saved IDs (F1, R2, L3…) to yourself, and use them with the tools. Mention an ID only if the user uses one.
- Check a few pages at a time and show results as you go. Never make the user wait for a long silent run.

## Text inside page sections

Many pages are built from page sections, not only from the main text. If `site_content_get` returns `sectionTexts`, check that text too, and quote it exactly in suggestions, like any other text. Use `field: "any"` when the text is in a section. The server finds it and applies the suggestion there. If there is no `sectionTexts`, the server is older: suggestions can only change the main text, title and summary. For text elsewhere, give the user the exact text to change and where.

## Pick the check

The user doesn't need to know these names. Work out the check from their words, then **read the matching reference file before you start** and follow it.

| What the user wants | Check (call it this in the chat) | Read |
|---|---|---|
| broken links, links that don't work, "404", links that go to the wrong place | 🔗 **Broken links** | `references/broken-links.md` |
| what needs attention, old pages, "what hasn't been updated?", "where do I start?", suggestions waiting from before | 🕒 **Content that needs attention** | `references/content-review.md` |
| outdated or wrong information, "are our numbers / prices / rules / dates still right?", "is this still true?" | ✅ **Check the facts** | `references/verify-facts.md` |
| improve, rewrite, make clearer, better for readers or for Google, "what's missing?" | ✍️ **Improve the text** | `references/improve-content.md` |

When the request is broad ("check our website", "is our content OK?"), offer the four checks in one short list with one line each, and recommend starting with **Content that needs attention**: it's quick, changes nothing and shows where the other checks matter most.

"Is any information outdated?" is a facts question: use **Check the facts**, and pick the pages with the help of **Content that needs attention**, as `verify-facts.md` says.

## How much to check

- If the user named a page or post, check only that one.
- Otherwise, take one kind of content at a time (ask which one if there are several and it matters) and work in small batches: 5 for facts and text, up to 10 for links. Start with the content that hasn't been updated for the longest time.
- Check one page fully, show the result, then ask whether to go on.

## Plain words for the results

| Saved status | Say |
|---|---|
| `up_to_date` | ✅ All good |
| `needs_review` | 👀 Worth a look |
| `potentially_outdated` | ⚠️ May be out of date |
| `outdated` | ❗ Out of date |
| `insufficient_information` | ❔ Nothing to check, or couldn't confirm |

| Priority | Say |
|---|---|
| `high` | Fix soon |
| `medium` | When you can |
| `low` | Nice to have |

## Show results visually

If you have the `show_report` tool, the card is part of every check's answer: call it right after the check, before you write the answer in the chat, also when the user asked a question and didn't ask for a chart. Don't wait to be asked. The reference file for each check says what goes in the card; **visual-reporting** has the details. Without the tool, or where no card shows (Claude Code, the mobile app), the chat answer is the whole report. Keep the one-line summary and the numbered list in the chat, numbered the same way as the card, so the user can answer "fix 1 and 3". When the user picks a fix for a live page, offer once to add before-and-after screenshots (take the "before" one before saving).

## Let the user decide

After any check, show the suggestions and ask what to do with each. Offer these choices in plain words:

1. **Fix it on the live page.** Call `site_update_post` with the suggestion IDs in `items`. The first call changes nothing: it returns the difference and a confirmation token. Show it as a short **Now / New** pair per change, and say the page is live so the change shows right away. **Only after the user's yes**, call again with the same `items`, the `preview_token` and `expected_modified` (the `version` from `site_content_get`). Then give the link to the page and say the change can be undone (the earlier version is saved; the **undo-change** skill can put it back).
2. **Make a draft copy to review first.** `site_create_draft` with `source_id` and `items`. The live page stays as it is. Give the edit and preview links.
   - If someone else approves changes (a manager, an editor, compliance), offer to **send it for review**, if the tool offers a `status` option: add `status: "pending"` and a short `review_note` saying what changed and why, with the sources. The copy then waits under **Pending** in WordPress, with the note shown at the top of its editor.
3. **Skip it.** `site_content_mark_items` with `status: "rejected"`. Say it won't come up again.
4. **Leave this page out of future checks.** Only when the user asks, or says the information will never change: `site_content_exclude` with their reason. It can be taken back any time.

The user can answer for all at once ("fix 1 and 3, skip the rest"). Repeat back what you'll do before doing it.

## Never

- Change a page without showing the before and after and getting the user's clear yes.
- Publish, unpublish or delete anything.
- Call something out of date just because it's old. Age only decides what to check first.
- Invent facts, numbers, sources, quotes, names or results. When a suggestion needs a fact only the user knows, write a clear gap such as `[number from you]` and ask.
- Show the user a suggestion whose quote isn't really on the page (the save tool warns about these: fix them or drop them).
- Check kinds of content that aren't turned on for checks.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Content checks aren't available (older website plugin) | Say the site administrator needs to update the website plugin. Offer other help meanwhile. |
| Content checks aren't turned on | Say an administrator can turn them on in **Settings → Website Assistant → Content freshness**, with the link. |
| The page changed in the meantime (`conflict`) | Say someone edited the page a moment ago. Read it again and show a fresh before and after. |
| Only editors can change live pages (`forbidden_live`) | Say the user's account can't change live pages, and offer a draft copy instead. |
| A suggestion can't be applied as it is (`item_not_applicable`) | Read the page again, write the exact change yourself and show it for a yes. |
| The link check runs out of time | Show what was checked and offer to go on with the rest. |
| Not allowed (403) | The user's account may not have permission. Ask them to check with the site administrator. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
