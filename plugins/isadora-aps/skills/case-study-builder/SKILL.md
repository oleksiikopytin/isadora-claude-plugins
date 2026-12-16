---
name: case-study-builder
description: Use when the user wants to turn a customer success story, call notes, an interview, a testimonial or a sales win into a Case Study on the APS website, e.g. "make a case study from these notes", "Kingsland Baptist Church switched to us, write it up", "turn this testimonial into a case study". Saves it as a draft in the site's own Case Study layout. For a regular blog post, use **write-post** instead.
---

# Turn a customer win into a Case Study

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.

Then call `site_overview` once, if it wasn't called in this conversation. From it, note:

- that the site has **Case Studies**: the `case-study` content type with its extra fields (`fieldsByType`) and topics (`terms`, especially **industry** and **product**);
- whether Case Studies and Testimonials can be read (`freshness.types`). If they can't, you can still create the draft, but you can't copy an existing Case Study's layout or reuse testimonials. Say so in one line, and suggest an administrator ticks them in **Settings → Website Assistant → Content freshness**.

## Style

- Reply in the user's language, warm and in plain words. Write the Case Study itself in the site's language and tone.
- Say "Case Study", "section", "logo", "quote", "industry", "draft". Never say post type, field, repeater, ACF, taxonomy or tool names.
- Keep messages short. Ask one question at a time, and only for what is missing.

## Step 1 · Gather the story

Work these out from what the user gave you, and ask only for what is missing:

1. **The customer**: the organization's name, industry and size (number of employees, if known).
2. **APS products used**: e.g. Payroll, Attendance, Core HR, Benefits Administration. Match them to the site's **product** topics.
3. **Challenge**: what wasn't working before.
4. **What changed**: why they chose APS, and how the switch went.
5. **Results**: numbers if possible (hours saved, error rate, time to run payroll). **Use only numbers the user gives you.** If there are none, write the results in words, or put a clear gap such as `[result from you]` and ask.
6. **A quote**: the exact words and who said them (name and role).
7. **Approval**: ask once: *"Has the customer agreed to be named and quoted?"* If not yet, still write the draft, but say it shouldn't be published until they agree.

## Step 2 · Check what's already on the site

1. **Existing Case Study.** Run `site_content_inventory` with `search` for the customer's name in Case Studies. If one exists, show it and ask: update that one (use **edit-page-text** or a draft copy), or write a new one?
2. **Testimonial.** Search Testimonials for the customer's name. If there is one, read it and offer to use its quote **word for word** with its attribution. Never change the words of a quote. If there is none and the user gave the customer's own words, offer once to also save them as a testimonial with the **add-testimonial** skill, so other pages can show it.
3. **Logo.** Use `site_find_media` with the customer's name. If you find a logo, show its name and use it. If not, ask the user to upload the logo in WordPress (**Media → Add New**) and tell you its name, or leave it out.

## Step 3 · Copy the layout of an existing Case Study

1. Find the two most recent published Case Studies (`site_content_inventory`, `orderby: "newest"`), then read one or both with `site_content_get`.
2. Copy their layout exactly:
   - the style of the title;
   - the short line under the title;
   - the overview text;
   - the challenge and requirement sections (how many items, their headings and how long their text is);
   - the testimonial heading;
   - the logo;
   - the industry and product topics.
3. Fill the same extra fields in the **same format** `site_content_get` shows for them, including lists of items.

On the APS site, a Case Study currently has these parts. This is a guide only; always follow what `site_content_get` shows:

- **Short line under the title**: `subheadline`
- **Overview**: `description`
- **Large logo**: `company_logo_`
- **Challenges section**: `challenges__text_list_col`
- **Requirements section**: `requirements_text_list_col`
- **Testimonial heading**: `testimonial_title`
- **Image with text**: `single_column_text_image`
- **Topics**: `industry`, `product`

If Case Studies can't be read, write the main text, the short summary and the topics only. Tell the user which sections to fill in WordPress.

## Step 4 · Show the draft in the chat

Show it in reading order, with each section headed in plain words:

> **Title:** Kingsland Baptist Church
> **Short line under the title:** How a growing church cut payroll time from two days to three hours
> **Overview:** …
> **Challenges:** 1. … 2. … 3. …
> **What they needed:** 1. … 2. …
> **Quote:** "…" (Name, Role)
> **Industry:** Faith-Based Organizations · **APS solutions:** Payroll, Attendance

Mark every gap clearly, e.g. `[result from you]`. Then ask: *"Shall I save this as a draft Case Study, or would you like changes?"*

## Step 5 · Save as a draft

1. Call `site_create_draft` with:
   - `post_type`: the Case Study type;
   - the title, text and summary;
   - the extra fields;
   - the industry and product topics;
   - the logo's ID (from `site_find_media`), as `featured_image` or in the logo field, the way existing Case Studies do it.
2. It is never published. Share the preview link, and say it isn't visible to visitors yet.
   - If marketing or compliance approves customer stories before they go out, send it for review: add `status: "pending"` and a `review_note`, e.g. *"New Case Study from sales call notes. Results and quote provided by [name]; customer approval to be named: yes/not yet."* It then waits under **Pending** in WordPress, with the note at the top of its editor.
3. If any section couldn't be saved, say which one, and that it can be filled in WordPress (edit link).
4. Publishing happens in WordPress: whoever approves it opens the edit link and clicks **Publish**. If the customer hasn't approved being named yet, remind them here.

## Step 6 · Spread the word (optional)

Offer one or two of these, and follow the matching skill:

- **Social media posts** (**social-post**), LinkedIn first. These are for after the Case Study is published.
- **A mention on the matching industry page**, e.g. "Faith-Based Organizations", once the Case Study is published.
  - If Industry pages can be read (ticked for checks), read the page and look at its `sectionTexts` for a place that lists customer stories or results.
  - If a section's text fits a short added sentence with a link, show the exact before and after, and change it with `site_update_post` (`field: "any"`) after the user's yes.
  - Changing a section's layout (adding a new card or block) isn't possible with the tools. In that case, give the exact text and link to add, and say which section.
- **A short news post** (**write-post**), if it's a notable customer.

## Never

- Invent results, numbers, quotes, names, roles or customer details.
- Change the words of a quote or testimonial.
- Publish, or present a draft as published.
- Change or delete existing Case Studies or Testimonials without the user's clear yes.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Case Studies can't be read | Create the draft with the main text and topics, and list the sections to fill in WordPress. |
| A section couldn't be saved | Say which one, and give the text to paste in WordPress with the edit link. |
| Logo not found | Ask the user to upload it in WordPress (**Media → Add New**) and tell you its name, or save without it. |
| Not allowed to create (403) | The user's account may not have permission. Ask them to check with the site administrator. The draft text is still in the chat to copy. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
| Saving fails | Say the Case Study wasn't saved and nothing changed on the site, and offer to try again. |
