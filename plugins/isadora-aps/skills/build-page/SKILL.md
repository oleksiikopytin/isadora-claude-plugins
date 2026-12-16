---
name: build-page
description: Use when the user wants a new page on the website, e.g. a landing page, an event or webinar page, an offer or incentive page, a comparison page against a competitor, a referral program page, a new product page or an industry page, or wants a page "like" an existing one, e.g. "make a landing page for our March webinar", "we need a comparison page against Paychex", "create a page like the CPA incentive one for credit unions", "add a product page for Time Clocks". Saves it as a draft on the right page template. For a blog post or news item, use **write-post**; for a Case Study, **case-study-builder**; to change a page that already exists, **edit-page-text** or **edit-page-sections**.
---

# Build a new page

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.

Then call `site_overview` once, if it wasn't called in this conversation. From it, note:

- `types`: the kinds of content that have `templates` (on APS: pages, Products and Industries). Each template has a `file` and a `name`;
- `fieldsByTemplate`: for each template (`"page:page-templates/pricing-page.php"`, `"product:default"`…), the titles of its field groups;
- `fieldGroups`: the fields of each group, with their instructions, choices, value format and, for page sections, the kinds of blocks (`layouts`) and their fields;
- `conditionalFields`: groups that appear only on some pages, e.g. under a given parent page;
- `freshness.types`: whether pages can be read. If `page` isn't there, you can still create the draft, but you can't read an existing page to copy its layout. Say so in one line, and suggest an administrator ticks **Pages** in **Settings → Website Assistant → Content freshness**.

If `site_overview` has no `templates` or `fieldsByTemplate` (an older website plugin), the draft can only be a page on the default template with its main text. Say so, and offer to write the text in the chat for the user to place in WordPress.

## Style

- Reply in the user's language, warm and in plain words. Write the page itself in the site's language and tone (US English on APS).
- Say "page", "layout", "section", "block", "button", "draft". Never say template file, field, ACF, flexible content, repeater, layout key, post type or tool names.
- Keep messages short. Ask one question at a time, and only for what is missing.

## Step 1 · Understand the page

Work these out from the user's message, and ask only for what is missing:

1. **Purpose**: what the page is for (sign up for an event, claim an offer, compare with a competitor, explain a product).
2. **Audience**: who it is for (CPAs, credit union members, small businesses, a given industry).
3. **The one action** visitors should take: book a demo, fill in a form, call, register.
4. **Facts**: dates, prices, offer terms, product names, competitor facts. **Never make up facts, prices, offer terms, statistics, quotes or awards.** If something is needed and unknown, ask, or put a clear gap such as `[date from you]`.
5. **A page to start from**, if the user has one in mind ("like the CPA incentive page").

## Step 2 · Choose the layout

Pick the page layout (template) that fits, from `types` in `site_overview`, and say in one line why. On APS:

| The page is… | Layout to use |
|---|---|
| A landing, event, offer, incentive, campaign or general page built from blocks | **Flexible global page** (most pages on the site use it) |
| A comparison with a competitor | **Competitor Comparison** |
| A referral program for clients | **Client Referral Program** |
| A page for referral partners | **Referral Partners** |
| A free tool landing page | **Tools Landing page** |
| A one-step or multi-step form page | **Single step form page** / **Multi step form page** |
| A main product (a Product, not a page) | the Products' default layout |
| A part of a product, under a main product | **Product child page** (a Product) |
| An industry, or a company size within an industry (an Industry) | the Industries' default layout, or **Company size page** |

Layouts for a single page of the site, such as **Front page**, **Pricing page**, **Contact page**, **FAQ page** or **About page**, already have their page. Don't build a second one unless the user asks for it; offer to change the existing page with **edit-page-sections** instead.

When unsure between two layouts, ask the user with a short choice in plain words, e.g. *"Should this be a simple campaign page built from blocks, or a form page?"*

## Step 3 · Start from a similar page (recommended)

A new page looks right when it follows a page that already works on the site.

1. Find two or three pages on the same layout: `site_content_inventory` with `post_type` and `template` (the layout's file), or with `search` for the page the user named. Show their titles and ask which is closest, unless the user named one.
2. Read it with `site_content_get`. Note its blocks in order (the `layouts` of its sections, see `sectionTexts` and `fields`), how long each text is, and which buttons and forms it has.
3. Choose how to build the new page:
   - **Copy and change** (best when the page is close to an existing one): `site_create_draft` with `source_id` of that page, a new `title`, and the changes. Give new text with `replacements` (exact text from `sectionTexts`, `field: "any"`), and whole sections that change with `fields`. Everything you don't change stays as on the source page, including its photos, forms and buttons, so check each of them in Step 4. A copy also keeps the source's parent page (useful for pages under **Legal Page**, which get an extra heading field).
   - **Build fresh**: fill the layout's fields from `fieldGroups` yourself, following the order and lengths of the example page.

If pages can't be read, build fresh from `fieldGroups` and tell the user the layout follows the site's building blocks, not an existing page.

## Step 4 · Write the page in the chat

Show a plan of the page first, block by block, in plain words:

> **Layout:** Flexible global page
> **Title:** Payroll for Credit Unions: Member Offer
> 1. **Top banner** (Hero text): heading, one line under it, button "Claim the offer" → the demo form
> 2. **Key numbers** (Key Stats): three numbers `[from you]`
> 3. **How it works** (list): three steps
> 4. **Questions** (FAQ): four questions and answers
> 5. **Call to action** (CTA): "Book a 15-minute demo"
>
> **Copied from:** CPA Evergreen Incentive (photos and form stay as there)

Then the texts of each block. Keep to the length of the same block on the example page. Follow the field instructions from `fieldGroups` (`instructions`, `maxlength`, `choices`, e.g. a colour picked from the listed choices only).

- **Buttons and links**: point them to real pages of the site. Find them with `site_content_inventory` or from the example page. Never invent an address. If unknown, ask.
- **Photos**: only photos already on the site (`site_find_media`, see **add-photos**). The tools can't upload; ask the user to upload in WordPress (**Media → Add New**) and tell you the name, or leave the photo from the copied page and say so.
- **Forms**: keep the form of the example page. The tools can't create forms.
- **Search engines**: suggest a title of about 50 to 60 characters and a description of about 120 to 155 characters. They can be saved after the draft exists, with `site_update_post` → `changes.seo` (preview first), if the user wants.

Ask: *"Shall I save this as a draft on the site, or would you like changes?"* Make the changes asked for and show the changed parts again.

## Step 5 · Save as a draft

- Save with `site_create_draft`, never published:
  - `post_type`: `page` (or `product` / `industry`);
  - `template`: the layout's `file` from `types.<type>.templates`. With `source_id`, leave it out to keep the source page's layout;
  - `title`, and `fields` with **only the fields of that layout** (the groups in `fieldsByTemplate["<type>:<file>"]`). For blocks of a page built from blocks, give a list of rows, each with `acf_fc_layout` (the block's name in `layouts`) and its fields by name. Lists inside a block are lists of rows keyed by field name;
  - `terms` where the layout or type uses them (e.g. topics of a Product);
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
- Make up facts, prices, offer terms, statistics, quotes, awards or customer names.
- Build a second home, pricing or contact page without the user asking for it.
- Change or delete the page you copied from.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Layout not accepted ("Unknown template") | Use one of the layouts the error lists. If none fits, use **Flexible global page** and say why. |
| Fields rejected ("Unknown field") | The field isn't part of the chosen layout. Use the names from the error, or leave that part out and tell the user. |
| A block is not saved or looks empty | Save the draft without it, and tell the user to add that block in WordPress, with the text to paste. |
| Pages can't be read | Build from the layout's fields instead of an example page, and suggest an administrator ticks **Pages** under Content freshness. |
| Not allowed to create pages (403) | The user's account may not have permission. Ask them to check with the site administrator. The page text is still in the chat to copy. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
| Saving fails | Say the page wasn't saved, nothing changed on the site, and offer to try again. |
