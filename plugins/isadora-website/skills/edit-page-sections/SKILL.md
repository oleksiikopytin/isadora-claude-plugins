---
name: edit-page-sections
description: Use when the user wants to change how a page is built rather than one piece of text, e.g. add, remove, move or duplicate a block or section, add or remove items in a list, cards, steps, questions or logos, change a button's link or label, swap a photo inside a section, change a section's colour or option, or switch a page to another layout, e.g. "add an FAQ block to the Careers page", "move the testimonials above the pricing cards", "add a fourth step to How it works", "change the Book a demo button to the new form", "replace the photo in the hero of the Solutions page", "remove the awards section". For a text change only, use **edit-page-text**; for a new page, **build-page**.
---

# Change the sections of a page

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.

Then check, from `site_overview` (call it once if it wasn't called in this conversation):

- `freshness.types` includes the kind of content (`page` or a custom content type). If it doesn't, the tools can't read or change it. Say so in one line, and suggest an administrator ticks it in **Settings → Website Assistant → Content freshness**. Offer to write out the change for the user to make in WordPress instead.
- `fieldGroups` has the building blocks of each layout: for a page built from blocks, the kinds of blocks (`layouts`) and the fields of each, with instructions, choices and value formats.

## Style

- Reply in the user's language, warm and in plain words.
- Say "page", "section", "block", "list", "card", "button", "photo", "layout". Never say field, sub field, row, repeater, flexible content, `acf_fc_layout`, template file, JSON, key or tool names.
- Keep messages short. Ask one question at a time.

## Step 1 · Understand the change

Work out from the user's message, and ask only for what is missing:

1. **Where**: which page, and which section on it ("the hero", "the FAQ", "the second block").
2. **What**: add, remove, move, duplicate, change a link, swap a photo, change an option, or switch the layout.
3. **The new content**: texts, the page a button should go to, the photo. Never make up facts, numbers, quotes or links. If something is needed and unknown, ask.

## Step 2 · Read the page

1. Find the page by its title (`site_content_inventory` with `search`). If several match, show a short numbered list and ask which one.
2. Read it with `site_content_get`. Note:
   - `templateName`: the page's layout;
   - `fields`: its sections. Each has a `label`, a `group` and its current `value`;
   - `sectionTexts`: every text with a readable place (`where`, e.g. "Modules › 3 (faq_module) › Heading") and a `path`.
3. If the user quotes words from the page, call `site_content_get` with `search` set to those words: it narrows the fields and texts to the ones that contain them.
4. Tell the user what the section looks like now, in a short numbered list of blocks or items, so you agree on which one is meant, e.g.:

   > The Careers page has these blocks: 1. Top banner, 2. Image and text, 3. Key numbers, 4. Questions, 5. Call to action.

## Step 3 · Prepare the change

A section's whole value is saved at once, so build the complete new value from the current one:

- Start from the field's current `value` as `site_content_get` returned it. Keep every part you don't change **exactly** as it was, including the order, the hidden names of its parts, links, photos and options.
- **Add a block** (on a page built from blocks): add a new item to the list at the agreed place. It needs the block's kind (`acf_fc_layout`, one of the `layouts` of that field in `fieldGroups`) and its parts by name, as listed there. When the same kind of block is already on this page or a similar page, copy its shape and change only the texts.
- **Remove a block or an item**: take it out of the list. Nothing else changes.
- **Move a block or an item**: change its place in the list.
- **Duplicate**: copy the item and change what the user asked.
- **Add to a list** (cards, steps, questions, logos): add an item with the same parts as the others. Respect the limits in `fieldGroups` (`max`, e.g. at most 3 cards): if the list is full, say so and ask what to replace.
- **Change a button**: the button's address must be a real page of the site (`site_content_inventory`) or a page the user gave. Keep its label and how it opens unless asked.
- **Swap a photo**: find it with `site_find_media` (see **add-photos**). A photo in a section is saved as the photo's number from `site_find_media`. For a new photo, offer an upload link (`site_media_upload_link`, see **add-photos**) if the tools have it; otherwise ask the user to upload in WordPress (**Media → Add New**) and tell you the name.
- **Change an option** (a colour, a style): use only the `choices` listed in `fieldGroups` for that part. Show their labels to the user, not their values.
- **Change a single text inside a section**: that's simpler with a replacement; follow **edit-page-text**.

### Switching the layout

When the user wants the page on another layout (e.g. from a fixed layout to one built from flexible blocks):

1. Call `site_update_post` with `changes.template` set to the new layout's file (from `types.<type>.templates`), without other changes. The first call only returns a preview.
2. The preview lists `fieldsRemoved` and `fieldsAdded`. Tell the user plainly: the sections of the old layout disappear from the page (their content is kept in WordPress, but no longer shown), and the new layout's sections start empty. Offer to fill the new sections in the same change, from the old texts.
3. Never switch the layout of the home page, or of a page with a single special layout (Pricing, Contact, FAQ, About), without a very clear yes, and suggest a draft copy first (see Step 4).

## Step 4 · Show the change and ask

Show the change in plain words, before and after, block by block or item by item:

> **Page:** Careers
> **Now:** 1. Top banner · 2. Image and text · 3. Key numbers · 4. Call to action
> **New:** 1. Top banner · 2. Image and text · 3. Key numbers · **4. Questions (new, 4 questions)** · 5. Call to action
>
> This page is live, so the change will show on the site right away. Shall I save it?

Then the texts of anything new. For a large change, or a change on an important page (home, pricing, a main service or product), offer a safer way first: *"Or I can make a draft copy with this change, so you can preview it before it goes live."* That is `site_create_draft` with `source_id` and the same `fields` (and `status: "pending"` with a `review_note` to send it to a reviewer).

Without waiting to be asked, if you have `show_report`, call it before your chat answer to show it as a `change` report with state "proposed": one `before-after` per block or item that changes, with `where` set to the section's place (**visual-reporting** has the details). If the page is live, offer once: *"Want before-and-after screenshots of the page?"* If yes, take the "before" screenshot now, before saving, as **visual-reporting** says.

## Step 5 · Save

- Save with `site_update_post`, `changes.fields`: the section's name → its complete new value (and `changes.template` when switching the layout).
  1. The first call returns a preview and a token. Check that the preview changes only the sections you meant. If it differs from what you showed, show it again.
  2. After the yes, call again with the same changes, the `preview_token` and `expected_modified` (the `version` from `site_content_get`).
- One section per change is easiest to check and to undo. Several sections of one page may go in one change when the user agreed to all of them.
- If the tools reject a part ("Unknown field…"), it isn't part of this page's layout: use the names from the error, or say which part can't be changed here.
- After saving, read the page again with `site_content_get` and check that the section is as agreed and the other sections are unchanged.

## Step 6 · Confirm

Reply with a short note: what changed, on which page, and a link to view it. If you took a "before" screenshot, take the "after" one now and show the pair in a `change` report (state "applied"). Mention that the change can be undone with the **undo-change** skill; a layout switch is undone by switching back, since earlier versions don't keep the layout.

## Never

- Save without the user's yes.
- Change sections, options or links the user didn't ask about, or drop parts of a section while rewriting it.
- Delete pages, or delete photos from the site.
- Make up texts, numbers, quotes, awards or links.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Page not found | Show the closest titles and ask which one. |
| Kind of content can't be read | Say an administrator can tick it under **Settings → Website Assistant → Content freshness**, and give the change to make in WordPress. |
| Part rejected ("Unknown field") | It isn't part of this page's layout. Use the names from the error, or leave it out and tell the user. |
| A list is full (its limit is reached) | Say how many items it allows and ask which one to replace. |
| "The post was changed since it was read" | Someone edited the page meanwhile. Read it again, rebuild the change from the new value and show it again. |
| Not allowed to edit (403) | The user's account may not have permission. Offer a draft copy instead, or ask them to check with the site administrator. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
| Saving fails | Say the change wasn't saved, nothing changed on the site, and offer to try again. |
