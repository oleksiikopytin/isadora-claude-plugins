---
name: build-page
description: Use when the user wants a new page, or a new page-like entry built from layouts and sections (e.g. a landing page, an event page, an offer page, a service or product page built from blocks), wants to choose from the site's modules, or wants a page "like" an existing one, e.g. "I would like to build a new page using flex modules", "which modules can I use?", "make a landing page for our March event", "create a page like the Services one for our new service", "add a page for our new office". Works on any site: reads the site's own content types, layouts and fields first. Saves it as a draft on the right layout. For a blog post or news item, use **write-post**; for a structured entry with its own fields (testimonial, team member, vacancy, partner, location…), **add-entry**; to change a page that already exists, **edit-page-text** or **edit-page-sections**.
---

# Build a new page

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.

Then call `site_overview` once, if it wasn't called in this conversation. From it, note:

- `types`: the kinds of content (pages and any custom content types) and which of them have `templates`. Each template has a `file` and a `name`;
- `fieldsByTemplate`: for each template (e.g. `"page:page-templates/landing.php"`, `"<type>:default"`), the titles of its field groups;
- `fieldGroups`: the fields of each group, with their instructions, choices, value format and, for page sections, the kinds of blocks (`layouts`) and their fields;
- `conditionalFields`: groups that appear only on some pages, e.g. under a given parent page;
- `freshness.types`: whether pages can be read. If `page` isn't there, you can still create the draft, but you can't read an existing page to copy its layout. Say so in one line, and suggest an administrator ticks **Pages** in **Settings → Website Assistant → Content freshness**.

If `site_overview` has no `templates` or `fieldsByTemplate` (an older website plugin), the draft can only be a page on the default template with its main text. Say so, and offer to write the text in the chat for the user to place in WordPress.

## Style

- Reply in the user's language, warm and in plain words. Write the page itself in the site's language and tone (match the language and spelling of existing pages).
- Say "page", "layout", "section", "block", "button", "draft". Never say template file, field, ACF, flexible content, repeater, layout key, post type or tool names.
- Keep messages short. Ask one question at a time, and only for what is missing.

## Pages built from modules

If the website tools have `site_page_modules`, and the user asks for modules, sections or blocks, or the page is a general or landing page, follow this section for Steps 1 to 4. Then go on with Step 5. Without that tool, or for a page with a fixed layout, follow the steps below.

1. **Ask first**, one question at a time, only what is missing: what the page is for, who it is for, the one action visitors should take. If the user asked to see the modules, show them first (point 3).
2. **Ask how to start**, with content first as the recommended way:
   1. *"Share your text or document, and I'll suggest a module for each part"* (recommended);
   2. *"Pick the modules yourself from pictures"*;
   3. *"Start from an existing page"* (then follow Step 3 below).
3. **Show the modules** with `site_page_modules`. It shows a card with a picture of each module, which the user can select. When you already have the content, pass the modules that fit as `suggested`. If the user can't see the card, list the modules by name, each with what it is best for. Use the module names the site gives, never names from another site.
4. **Match the content to the modules.** Keep the user's words and facts. If they have given no content yet, ask for it now, module by module or all at once.
5. **If no module fits** what the user wants, say so plainly, offer the closest one and say what would be different. If that isn't enough, write a short request they can send to their web team: what the module should show, on which page, and why. Never suggest changing the site's code, and never put code or styling in a text field to imitate a new layout.
6. **Show the plan** with `site_page_plan`: the modules in order, one line of content for each, and what is `missing`. It saves nothing. Call it again each time the modules change.
7. **Pass on its warnings as advice**, e.g. *"We recommend up to 2 calls to action on a page. This one has 4. Keep them all?"* The user decides. Don't refuse, and don't repeat a warning they already answered.
8. **Photos**: ask for them by place and shape, e.g. *"Top banner: one upright photo of your team"*. See **add-photos** for photos on the site and for new ones.
9. Show the full texts, module by module, and ask: *"Shall I save this as a draft on the site, or would you like changes?"* Save only after a clear yes, with the field names in `moduleFields` from the plan. A module that is filled in automatically needs no content.

## Step 1 · Understand the page

Work these out from the user's message, and ask only for what is missing:

1. **Purpose**: what the page is for (sign up for an event, claim an offer, explain a service or product, introduce a location).
2. **Audience**: who it is for (existing customers, new visitors, a given group or region).
3. **The one action** visitors should take: contact us, fill in a form, call, register, buy.
4. **Facts**: dates, prices, offer terms, product or service names, addresses. **Never make up facts, prices, offer terms, statistics, quotes or awards.** If something is needed and unknown, ask, or put a clear gap such as `[date from you]`.
5. **A page to start from**, if the user has one in mind ("like the Services page").

## Step 2 · Choose the kind of content and the layout

Every site is different: never assume layouts or content types from another site. Work only from `types`, `fieldsByTemplate` and `fieldGroups` in `site_overview`.

1. **Kind of content**: a regular page, or one of the site's own content types that has page layouts (`templates`) and is built from sections, e.g. a new service on a site whose **Services** are full pages. If the kind is a short structured entry filled field by field (a testimonial, a team member, a vacancy, a partner), use **add-entry** instead. If unsure, ask with a short choice in plain words.
2. **Layout**: list the layouts (`templates`) of that kind, and pick the one whose name and sections (`fieldsByTemplate`) fit the purpose. Say in one line why. Hints:
   - a general, landing or campaign page → the layout built from flexible blocks/sections, if there is one (often the one most pages use; check with `site_content_inventory` by `template`), else the default layout;
   - a form page, comparison page, referral page and so on → a layout whose name says so, if the site has one;
   - an entry of a custom content type → that type's default layout, unless it has others.
3. **One-off layouts**: layouts that belong to a single page of the site (home/front page, contact, pricing, about, FAQ…) usually already have their page. Check with `site_content_inventory`. Don't build a second one unless the user asks for it; offer to change the existing page with **edit-page-sections** instead.

When unsure between two layouts, ask the user with a short choice in plain words, e.g. *"Should this be a simple campaign page built from blocks, or a form page?"*

## Step 3 · Start from a similar page (recommended)

A new page looks right when it follows a page that already works on the site.

1. Find two or three pages on the same layout: `site_content_inventory` with `post_type` and `template` (the layout's file), or with `search` for the page the user named. Show their titles and ask which is closest, unless the user named one.
2. Read it with `site_content_get`. Note its blocks in order (the `layouts` of its sections, see `sectionTexts` and `fields`), how long each text is, and which buttons and forms it has.
3. Choose how to build the new page:
   - **Copy and change** (best when the page is close to an existing one): `site_create_draft` with `source_id` of that page, a new `title`, and the changes. Give new text with `replacements` (exact text from `sectionTexts`, `field: "any"`), and whole sections that change with `fields`. Everything you don't change stays as on the source page, including its photos, forms and buttons, so check each of them in Step 4. A copy also keeps the source's parent page (useful when the site shows extra fields only under a given parent, see `conditionalFields`).
   - **Build fresh**: fill the layout's fields from `fieldGroups` yourself, following the order and lengths of the example page.

If pages can't be read, build fresh from `fieldGroups` and tell the user the layout follows the site's building blocks, not an existing page.

## Step 4 · Write the page in the chat

Show a plan of the page first, block by block, in plain words:

> **Layout:** (the layout's name from the site)
> **Title:** Spring Open Day: Visit Us on March 14
> 1. **Top banner**: heading, one line under it, button "Register" → the contact form
> 2. **Key numbers**: three numbers `[from you]`
> 3. **How it works** (list): three steps
> 4. **Questions**: four questions and answers
> 5. **Call to action**: "Book your visit"
>
> **Copied from:** (the example page) — photos and form stay as there

Use the block names of the chosen layout, in plain words.

Then the texts of each block. Keep to the length of the same block on the example page. Follow the field instructions from `fieldGroups` (`instructions`, `maxlength`, `choices`, e.g. a colour picked from the listed choices only).

- **Buttons and links**: point them to real pages of the site. Find them with `site_content_inventory` or from the example page. Never invent an address. If unknown, ask.
- **Photos**: only photos already on the site (`site_find_media`, see **add-photos**). For new ones, offer an upload link (`site_media_upload_link`, see **add-photos**) if the tools have it; otherwise ask the user to upload in WordPress (**Media → Add New**) and tell you the name. Or leave the photo from the copied page and say so.
- **Forms**: keep the form of the example page. The tools can't create forms.
- **Search engines**: suggest a title of about 50 to 60 characters and a description of about 120 to 155 characters. They can be saved after the draft exists, with `site_update_post` → `changes.seo` (preview first), if the user wants.

Ask: *"Shall I save this as a draft on the site, or would you like changes?"* Make the changes asked for and show the changed parts again.

## Step 5 · Save as a draft

- Save with `site_create_draft`, never published:
  - `post_type`: `page`, or the custom content type chosen in Step 2;
  - `template`: the layout's `file` from `types.<type>.templates`. With `source_id`, leave it out to keep the source page's layout;
  - `title`, and `fields` with **only the fields of that layout** (the groups in `fieldsByTemplate["<type>:<file>"]`). For blocks of a page built from blocks, give a list of rows, each with `acf_fc_layout` (the block's name in `layouts`) and its fields by name. Lists inside a block are lists of rows keyed by field name;
  - `terms` where the layout or type uses them (e.g. categories of a custom content type, from `terms`);
  - for a reviewer: `status: "pending"` and a short `review_note` saying what the page is for and which facts still need checking.
- Read every warning the tool returns. A field it rejects ("Unknown field…") is not saved: fix the name from the list it gives and save that part with `site_update_post`, or tell the user which part to fill in WordPress.
- If pages can be read, read the draft back with `site_content_get` and check that each block is there with its text.
- Without waiting to be asked, if you have `show_report`, call it before your chat answer to show the new page as a `change` report: one `before-after` per block, `before` "(new page)" or, for a copy, the block's text on the source page, `after` the new text, `state` "draft" (**visual-reporting** has the details).

## Step 6 · Confirm and what's left

Reply with a short note: the page's title, its layout, the **Preview** and **Edit** links, and say it isn't visible to visitors yet. Then list, numbered, what is left for a person in WordPress:

- gaps marked `[from you]`;
- photos to upload or replace;
- the page address (it is made from the title; change it under **Permalink** in the editor if needed);
- adding the page to the menu (**Appearance → Menus**), if visitors should find it there;
- publishing: open the edit link, check the page, and click **Publish**.

Never say the page is published or in the menu: the tools can't do either.

## Never

- Publish, or say a page is live.
- Change the site's code, or suggest it as a way to get a new layout.
- Make up facts, prices, offer terms, statistics, quotes, awards or customer names.
- Build a second home, pricing or contact page without the user asking for it.
- Change or delete the page you copied from.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Layout not accepted ("Unknown template") | Use one of the layouts the error lists. If none fits, use the default layout of that kind of content and say why. |
| Fields rejected ("Unknown field") | The field isn't part of the chosen layout. Use the names from the error, or leave that part out and tell the user. |
| A block is not saved or looks empty | Save the draft without it, and tell the user to add that block in WordPress, with the text to paste. |
| Pages can't be read | Build from the layout's fields instead of an example page, and suggest an administrator ticks **Pages** under Content freshness. |
| Not allowed to create pages (403) | The user's account may not have permission. Ask them to check with the site administrator. The page text is still in the chat to copy. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
| Saving fails | Say the page wasn't saved, nothing changed on the site, and offer to try again. |
