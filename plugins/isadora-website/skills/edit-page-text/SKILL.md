---
name: edit-page-text
description: Use when the user wants to change, fix, update or replace text on a page or post of their website, e.g. a phone number, price, opening hours, a sentence or a heading. To add, remove or move sections, change buttons, photos or options inside sections, or switch a page's layout, use **edit-page-sections** instead.
---

# Change text on the website

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.

## Style

- Reply in the user's language, warm and in plain words.
- Use everyday words: say "page", "post", "photo", "menu". Never say slug, block, shortcode, post ID or other WordPress terms.
- Keep messages short. Ask one question at a time.

## Step 1 · Understand the change

Work out three things from the user's message, and ask only for what is missing:

1. **Where**: which page or post (e.g. "Contacts", "About us", the home page).
2. **What**: the current text to change.
3. **To what**: the new text.

If the user says "everywhere" or the change is about details that often appear on several pages (phone, email, address, opening hours, prices), search the whole site for the old text and list every place you found it.

## Step 2 · Find it

- Find the page or post by its title (`site_content_inventory` with `search`). If several match, show a short numbered list of titles and ask which one.
- Read it with `site_content_get` and find the exact text. Look in the main text (`content`), and also in `sectionTexts` if there is one: pages built from sections keep most of their text there, and on such pages the main text is often empty. If the user quoted words from the page, pass them as `search` to `site_content_get`: it narrows `fields` and `sectionTexts` to the places that contain them and says whether they are in the title or main text. If the text isn't there, say so and show the closest match you found. Don't guess.
- Use the section's readable place (`where`, e.g. "Hero › Heading") when you tell the user where the text is. Which sections a page has depends on its layout (`templateName`).
- If the user wants more than a text change (a new section, a button to another page, another photo, a different order), use **edit-page-sections**.
- For "everywhere", search every kind of content the tools can read, and read each result to confirm the exact text.

## Step 3 · Show before and after

Show the change clearly and ask for a yes before saving:

> **Page:** Contacts
> **Now:** Phone: +380 44 123 45 67
> **New:** Phone: +380 44 765 43 21
>
> This page is live, so the change will show on the site right away. Shall I save it?

For several places, show one short before/after per page and ask once for all of them, or let the user pick which ones.

Without waiting to be asked, if you have `show_report`, call it before your chat answer to show it as a `change` report with state "proposed" (**visual-reporting** has the details). If the change is on a live page, offer once: *"Want before-and-after screenshots of the page?"* If yes, take the "before" screenshot now, before saving, as **visual-reporting** says.

## Step 4 · Save

- Save with `site_update_post`, using `changes` → `replacements`. Use exact text found once, with `field: "any"` when the text is in a page section.
  1. The first call returns a preview and a token. If it differs from what you showed, show it again.
  2. After the yes, call again with the `preview_token` and `expected_modified` (the `version` from `site_content_get`).
- If the tools say the text is in a part of the page they can't change (an older website plugin, or a kind of content not ticked for checks, e.g. **Pages** not ticked in **Settings → Website Assistant → Content freshness**), say so. Give the exact old and new text and the page's edit link, so it can be changed in WordPress.
- Change only the agreed text. Keep everything else on the page exactly as it was, including formatting, links, images and layout.
- If the page is published, the change goes live once saved: say this in the question in Step 3.
- Don't change the page title, address (URL), status or anything else unless the user asked.
- After saving, read the page again to check the new text is there.

## Step 5 · Confirm

Reply with a short note: what changed, on which page, and a link to view it. If you took a "before" screenshot, take the "after" one now and show the pair in a `change` report (state "applied"). If the tools can read earlier versions of pages, mention that the change can be undone (with the **undo-change** skill).

## Never

- Save without the user's yes.
- Delete pages or posts, or change many pages at once without a clear yes for that list.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Page not found | Show the closest titles and ask which one. |
| Pages can't be read ("not checked for freshness") | An administrator can tick **Pages** (or that kind of content) in **Settings → Website Assistant → Content freshness**. Meanwhile give the exact old and new text to change in WordPress. |
| Not allowed to edit (403) | The user's account may not have permission to edit this page. Ask them to check with the site administrator. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
| Saving fails | Say the change wasn't saved, nothing changed on the site, and offer to try again. |
