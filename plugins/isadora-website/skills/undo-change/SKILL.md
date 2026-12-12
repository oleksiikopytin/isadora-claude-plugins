---
name: undo-change
description: Use when the user wants to undo a change, go back to an earlier version, restore old text, or says something on a page or post looks wrong after an edit, e.g. "undo that", "put back what was there yesterday", "restore the old version".
---

# Undo a change on the website

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.
- The current website tools can't list or restore every earlier version. What they can do:
  - `site_content_get` returns `lastChanges` for pages the assistant changed: when, by whom, what was changed (`fields`, `items`), and `revision`, the earlier version saved just before that change;
  - the content check suggestions in `reports` keep the exact old text (`original_text`) and new text (`suggested_text`) of each suggestion that was applied;
  - `site_update_post` can put old text back, with a preview first.

  WordPress itself keeps all earlier versions, and the user can restore any of them in WordPress. This skill uses whichever of these fits. If the tools offer a way to list or restore earlier versions, use it instead.

## Style

- Reply in the user's language, warm and in plain words.
- Use everyday words: say "page", "post", "earlier version". Never say revision ID, autosave, post ID or other WordPress terms.
- Keep messages short. Ask one question at a time.

## Step 1 · Find what to undo

Work out from the user's message, and ask only for what is missing:

1. **Which page or post**. If the change was made earlier in this chat, use that page.
2. **Which change**: the last change, or the version from a certain day or time ("yesterday", "before Monday").

Find the page or post by its title. If several match, show a short numbered list and ask which one.

## Step 2 · Find the old text

Go through these in order, and use the first that works:

1. **The change was made earlier in this chat.** You already know the old and the new text. Go to Step 3.
2. **The assistant made the change in an earlier chat.** Read the page with `site_content_get` and look at `lastChanges`.
   - Show the recent ones (up to five), newest first, each with the date and time, who made it and what changed, e.g. *"Today 14:20 – Olena: corrected the wage limit"*.
   - If the change applied content check suggestions (`items`, e.g. F1), find them in `reports`. Their `original_text` is the old text, and `suggested_text` is what is on the page now.
   - If the user named a time, pick the change closest to it and say which one you picked.
3. **Anything else**: a change made in WordPress by a person, or the old text can't be found. You can't see the earlier version's text. Help the user restore it in WordPress:
   - If `lastChanges` has a `revision` for that change, give the direct link to compare and restore it: the site's address + `/wp-admin/revision.php?revision=` + that number. Say: *"This opens the version from just before that change. Check it, then click **Restore This Revision**."*
   - Otherwise: open the page's edit link (`editUrl`), find **Revisions** in the side panel, pick the version by date, and click **Restore This Revision**.

   Then stop. Don't guess at old content.

## Step 3 · Show what will change

Before restoring, show the difference between the current page and the old text in plain words. Show only the parts that differ, as short before/after pairs:

> **Page:** Contacts
> **Now:** Phone: +380 44 765 43 21
> **After undo:** Phone: +380 44 123 45 67
>
> Shall I put back this version?

If the page is published, say that the change will be live on the site once restored.

## Step 4 · Restore

- Restore only after the user's yes.
- Put the old text back with `site_update_post`, using `changes` → `replacements`: find the current text, replace it with the old text.
  1. The first call returns a preview and a token. Show it (Step 3) if you haven't already.
  2. After the yes, call again with the `preview_token` and `expected_modified` (the `version` from `site_content_get`).
- Change only the text being undone. Don't change the page title, address (URL), status or anything else unless the user asked.
- If the undone change came from a content check suggestion, mark it with `site_content_mark_items` as `pending`, so it shows up again for a later decision. If the user says it should never come back, mark it `rejected`.
- After restoring, read the page again to check the old text is back.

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
| Old text can't be found | Say you can't see the earlier version's text, and guide the user to **Revisions** in WordPress (Step 2, point 3). |
| The page can't be changed by the tools (not ticked for checks, or built from page sections) | Guide the user to **Revisions** in WordPress (Step 2, point 3). |
| The page changed in the meantime (`conflict`) | Say someone edited the page a moment ago. Read it again and show a fresh before and after. |
| Not allowed to edit (403) | The user's account may not have permission. Ask them to check with the site administrator. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
| Restoring fails | Say nothing was changed on the site and offer to try again. |
