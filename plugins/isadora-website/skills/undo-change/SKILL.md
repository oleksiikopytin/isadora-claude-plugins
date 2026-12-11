---
name: undo-change
description: Use when the user wants to undo a change, go back to an earlier version, restore old text, or says something on a page or post looks wrong after an edit, e.g. "undo that", "put back what was there yesterday", "restore the old version".
---

# Undo a change on the website

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.
- If the connector tools can't read earlier versions of pages or posts, say so plainly and offer the next best option: if you know the old text (for example from earlier in this chat), offer to put it back with the **edit-page-text** skill.

## Style

- Reply in the user's language, warm and in plain words.
- Use everyday words: say "page", "post", "earlier version". Never say revision ID, autosave, post ID or other WordPress terms.
- Keep messages short. Ask one question at a time.

## Step 1 · Find what to undo

Work out from the user's message, and ask only for what is missing:

1. **Which page or post**. If the change was made earlier in this chat, use that page.
2. **Which change**: the last change, or the version from a certain day or time ("yesterday", "before Monday").

Find the page or post by its title. If several match, show a short numbered list and ask which one.

## Step 2 · Show earlier versions

- Get the saved earlier versions of that page or post.
- Show the most recent few (up to five), newest first, each with the date and time and, if known, who made it, e.g. *"Today 14:20 – Olena"*.
- If the user named a time, pick the version closest to it and say which one you picked.

If there are no earlier versions, say so and stop. Don't guess at old content.

## Step 3 · Show what will change

Before restoring, show the difference between the current page and the chosen version in plain words. Show only the parts that differ, as short before/after pairs:

> **Page:** Contacts
> **Now:** Phone: +380 44 765 43 21
> **After undo:** Phone: +380 44 123 45 67
>
> Shall I put back this version?

If the page is published, say that the change will be live on the site once restored.

## Step 4 · Restore

- Restore only after the user's yes.
- Restore the content of the chosen version. Don't change the page title, address (URL), status or anything else unless the user asked.
- After restoring, read the page again to check it matches the chosen version.

## Step 5 · Confirm

Reply with a short note: what was restored, on which page, and a link to view it. Mention that the version they just replaced is also saved, so this undo can itself be undone.

## Never

- Restore without the user's yes.
- Delete earlier versions.
- Undo changes on other pages or posts the user didn't ask about.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| No earlier versions | Say there's nothing saved to go back to. If the old text is known, offer to put it back by hand with **edit-page-text**. |
| Not allowed to edit (403) | The user's account may not have permission. Ask them to check with the site administrator. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
| Restoring fails | Say nothing was changed on the site and offer to try again. |
