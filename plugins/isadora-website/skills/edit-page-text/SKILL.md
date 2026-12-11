---
name: edit-page-text
description: Use when the user wants to change, fix, update or replace text on a page or post of their website, e.g. a phone number, price, opening hours, a sentence or a heading.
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

- Find the page or post by its title. If several match, show a short numbered list of titles and ask which one.
- Read the current content and find the exact text. If the text isn't there, say so and show the closest match you found. Don't guess.

## Step 3 · Show before and after

Show the change clearly and ask for a yes before saving:

> **Page:** Contacts
> **Now:** Phone: +380 44 123 45 67
> **New:** Phone: +380 44 765 43 21
>
> This page is live, so the change will show on the site right away. Shall I save it?

For several places, show one short before/after per page and ask once for all of them, or let the user pick which ones.

## Step 4 · Save

- Change only the agreed text. Keep everything else on the page exactly as it was, including formatting, links, images and layout.
- If the page is published, the change goes live once saved: say this in the question in Step 3.
- Don't change the page title, address (URL), status or anything else unless the user asked.
- After saving, read the page again to check the new text is there.

## Step 5 · Confirm

Reply with a short note: what changed, on which page, and a link to view it. If the tools can read earlier versions of pages, mention that the change can be undone (with the **undo-change** skill).

## Never

- Save without the user's yes.
- Delete pages or posts, or change many pages at once without a clear yes for that list.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Page not found | Show the closest titles and ask which one. |
| Not allowed to edit (403) | The user's account may not have permission to edit this page. Ask them to check with the site administrator. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
| Saving fails | Say the change wasn't saved, nothing changed on the site, and offer to try again. |
