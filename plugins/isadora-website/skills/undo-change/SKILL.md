---
name: undo-change
description: Use when the user wants to undo a change, go back to an earlier version, restore old text, or says something on a page or post looks wrong after an edit, e.g. "undo that", "put back what was there yesterday", "restore the old version".
---

# Undo a change on the website

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.
- Check which of these the website tools offer. Newer versions have all of them, older ones only some:
  - `site_revisions` lists the saved earlier versions of a page, and `site_restore_revision` puts one back, with a preview first;
  - `site_content_get` returns `lastChanges` for pages the assistant changed: when, by whom, what changed (`changes`: where, before, after), the suggestions applied (`items`), and `revision`, the earlier version saved just before that change;
  - the content check suggestions in `reports` keep the exact old text (`original_text`) and new text (`suggested_text`) of each suggestion that was applied;
  - `site_update_post` can put old text back, with a preview first.

  WordPress itself keeps all earlier versions, and the user can always restore one in WordPress. This skill uses the best option the tools offer.

## Style

- Reply in the user's language, warm and in plain words.
- Use everyday words: say "page", "post", "earlier version". Never say revision ID, autosave, post ID or other WordPress terms.
- Keep messages short. Ask one question at a time.

## Step 1 · Find what to undo

Work out from the user's message, and ask only for what is missing:

1. **Which page or post**. If the change was made earlier in this chat, use that page.
2. **Which change**: the last change, or the version from a certain day or time ("yesterday", "before Monday").

Find the page or post by its title. If several match, show a short numbered list and ask which one.

## Step 2 · Find the old text or version

Choose the way that fits:

1. **Only one small change should go back** (e.g. "put the old phone number back"), and you know the old and the new text. You know it if the change was made in this chat, or from `lastChanges` → `changes` or the applied suggestions in `reports`. Put back just that text (Step 4, **A**). Other changes made since then stay.
2. **The whole page should go back to how it was at a certain time** ("restore yesterday's version"), and the tools have `site_revisions`. List the earlier versions.
   - Show the recent ones (up to five), newest first, each with the date and time, who made it, and what would change, from `differs`, e.g. *"Today 14:20 – Olena: the phone number would go back from 765 43 21 to 123 45 67"*.
   - Leave out versions where `sameAsNow` is true.
   - If the user named a time, pick the version closest to it and say which one you picked.
   - Then restore it (Step 4, **B**).
3. **The assistant made the change in an earlier chat**, and the tools don't have `site_revisions`. Read `lastChanges` and the applied suggestions in `reports` for the old text, and use way 1.
4. **Nothing above works** (e.g. a change made in WordPress by a person, on an older website plugin). You can't see the earlier version's text. Help the user restore it in WordPress:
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

Without waiting to be asked, if you have `show_report`, call it before your chat answer to show it as a `change` report with state "proposed", "Now" and "After undo" (**visual-reporting** has the details). Before-and-after screenshots work here too: take the "before" one before restoring.

## Step 4 · Restore

- Restore only after the user's yes.
- **A. Put back one piece of text** with `site_update_post`, using `changes` → `replacements`: find the current text and replace it with the old text. Use `field: "any"` if it is in a page section.
  1. The first call returns a preview and a token. Show it (Step 3) if you haven't already.
  2. After the yes, call again with the `preview_token` and `expected_modified` (the `version` from `site_content_get`).
- **B. Restore a whole earlier version** with `site_restore_revision` (`id`, `revision`).
  1. The first call returns the differences (`summary`: "before" is now, "after" is the earlier version) and a token. Show them (Step 3).
  2. After the yes, call again with the `preview_token` and `expected_modified` from the preview.
  3. Say that a whole version also brings back older wording elsewhere on the page, if there is any. The `summary` shows all of it.
- Change only the text being undone. Don't change the page title, address (URL), status or anything else unless the user asked.
- If the undone change came from a content check suggestion, mark it with `site_content_mark_items` as `pending`, so it shows up again for a later decision. If the user says it should never come back, mark it `rejected`.
- After restoring, read the page again to check the old text is back.

## Step 5 · Confirm

Reply with a short note: what was restored, on which page, and a link to view it. Mention that the version they just replaced is also saved, so this undo can itself be undone. The restore also shows in the change report (**change-report**).

## Never

- Restore without the user's yes.
- Delete earlier versions.
- Undo changes on other pages or posts the user didn't ask about.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Old text can't be found | Say you can't see the earlier version's text, and guide the user to **Revisions** in WordPress (Step 2, way 4). |
| The page can't be changed by the tools (not ticked for checks) | Guide the user to **Revisions** in WordPress (Step 2, way 4). |
| No earlier versions are kept for this kind of content (`no_revisions`) | Use the old text from `lastChanges` (way 1), or say there's nothing saved to go back to. |
| Only editors can change live pages (`forbidden_live`) | Say the user's account can't change live pages; an editor can restore it, or the user can ask one. |
| The page changed in the meantime (`conflict`) | Say someone edited the page a moment ago. Read it again and show a fresh before and after. |
| Not allowed to edit (403) | The user's account may not have permission. Ask them to check with the site administrator. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
| Restoring fails | Say nothing was changed on the site and offer to try again. |
