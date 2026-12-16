---
name: add-testimonial
description: Use when the user wants to add a customer testimonial, review, quote, audio clip or video testimonial to the APS website, or fix an existing one, e.g. "add this quote from Katie at Wahlburgers", "we have a new video testimonial on YouTube", "turn this customer email into a testimonial", "tag our testimonials with the right products", "fix the name on the Arnaud's testimonial". Saves new testimonials as drafts. To write a full customer story, use **case-study-builder**.
---

# Add a customer testimonial

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.

Then call `site_overview` once, if it wasn't called in this conversation. From it, note:

- the **Testimonials** content type (`testimonial`) and its topics in `terms`: **testimonial-type** (Text, Audio, Video), **person** (who it speaks to, e.g. HR Professionals), **product**, **industry**, **company-size** and **solution-benefit**;
- `conditionalFields`: a testimonial's extra fields depend on its kind (`Testimonial Text`, `Testimonial Audio`, `Testimonial Video` in `fieldGroups`);
- whether Testimonials can be read (`freshness.types` has `testimonial`). If not, you can still create a new one, but you can't check for duplicates or fix existing ones. Say so in one line, and suggest an administrator ticks **Testimonials** in **Settings → Website Assistant → Content freshness**.

## Style

- Reply in the user's language, warm and in plain words. The testimonial itself stays in the customer's own words, in English.
- Say "testimonial", "quote", "customer", "company", "logo", "photo", "topics", "draft". Never say post type, field, taxonomy, term, attachment or tool names.
- Keep messages short. Ask one question at a time, and only for what is missing.

## Step 1 · Gather the testimonial

Work these out from what the user gave you, and ask only for what is missing:

1. **Kind**: a written quote (Text), an audio clip (Audio) or a video (Video).
2. **The quote**: the customer's exact words. **Never write or invent a quote, and never change its meaning.** You may fix an obvious typo or trim it to a shorter passage only with the user's yes, and show both versions. If the user gives notes or a summary instead of the customer's words, say that a testimonial must be their real words and ask for them.
3. **Who said it**: the person's name as the site shows it (on APS usually first name and last initial, e.g. "Katie C."), their role, and the organization.
4. **Permission**: ask once: *"Has the customer agreed to be quoted on the website?"* If not yet, still save the draft, but say it shouldn't be published until they agree, and put that in the `review_note`.
5. **For a video**: the YouTube link and a title. **For audio**: the audio file's name on the site.

## Step 2 · Check what's already on the site

1. **Duplicates**: if Testimonials can be read, run `site_content_inventory` with `post_type: "testimonial"` and `search` for the person's and the organization's name. If one exists, show it and ask: fix that one (Step 6), or add a new one?
2. **Match the style**: read two recent testimonials of the same kind with `site_content_get`, and follow them:
   - **title**: "Name, Role" (e.g. "Katie C., Senior VP of Human Resources"), or the organization's name when that is what the site uses for this kind;
   - **main text**: the quote, nothing else;
   - **customer** field: the person's name;
   - **company** field: what the existing ones put there (on APS often the industry, e.g. "Education", or a description such as "APS Small Business Customer"; use the organization's name only if the user wants it shown).
3. **Photos and files**, with `site_find_media` (only files already on the site; the tools can't upload):
   - Text: the company logo (optional);
   - Audio: the person's photo (avatar) and the audio file (`type: "audio"`);
   - Video: a poster image shown before the video plays.

   If a file is missing, ask the user to upload it in WordPress (**Media → Add New**) and tell you its name, or save without it and say so. An audio testimonial without its audio file doesn't play: say it can't be published until the file is added.

## Step 3 · Pick the topics

Pick topics only from the existing ones in `terms`, and only what the testimonial supports:

- **testimonial-type**: exactly one, the kind from Step 1. It decides which extra fields the testimonial has, so it is required.
- **person**: who the quote speaks to (e.g. HR Professionals, Business Owners, Payroll Admins).
- **product**: only APS products the customer uses or names.
- **industry** and **company-size**: only when known.
- **solution-benefit**: the benefit the quote shows (e.g. Ensure Accurate Payroll, Simplify Compliance), one to three.

Topics decide where the testimonial can show up on the site, so don't add topics the quote doesn't support.

## Step 4 · Show it and ask

Show the testimonial as it will be saved:

> **Kind:** Written quote
> **Title:** Katie C., Senior VP of Human Resources
> **Quote:** "As an HR department of one, I need to be able to move through several different areas quickly. APS allows me to tackle it all."
> **Customer:** Katie C. · **Company:** APS Small Business Customer · **Logo:** none
> **Topics:** Small · HR Professionals, Business Owners · Payroll, Core HR · Reduce Manual Processes
> **Permission:** confirmed by you
>
> Shall I save this as a draft on the site?

## Step 5 · Save as a draft

- Save with `site_create_draft`, never published:
  - `post_type: "testimonial"`, `title`, `content`: the quote only;
  - `terms`: the topics from Step 3, with `testimonial-type` **in the same call**: the extra fields of that kind exist only once the kind is set;
  - `fields`: those of the kind's group in `fieldGroups`:
    - Text: `customer`, `company`, `company_logo` (photo number from `site_find_media`);
    - Audio: `customer`, `company`, `avatar` (photo number), `audio` (file number);
    - Video: `customer`, `company`, `video_title`, `youtube_video_url`, `video_poster` (photo number);
  - `status: "pending"` and a `review_note` when someone approves testimonials, or when permission is still open.
- Read every warning the tool returns. "Unknown field" usually means the kind wasn't set: check `terms` and save again.
- If Testimonials can be read, read the draft back with `site_content_get` and check the quote is word for word what the user gave.

Reply with the **Preview** and **Edit** links, and say it isn't visible to visitors yet. Then explain in one line where it can appear: testimonials are shown inside sections of pages, Products and Partners that point to them, not on a page of their own. Offer to place it in a section, e.g. the testimonials block of a page, with **edit-page-sections** once it's published.

## Step 6 · Fix an existing testimonial

For a wrong name, role, company, link, photo or topic:

1. Read it with `site_content_get`.
2. Show the change before and after, and ask for a yes.
3. Save with `site_update_post`: text and names with `replacements`, extra fields with `changes.fields`, topics with `changes.terms` (the complete new list for each kind of topic). Changing the kind (`testimonial-type`) changes the extra fields: say which ones will no longer show. The first call is a preview; save with the token after the yes.
4. Never change the words of a published quote unless the customer asked for it; say so if the user wants to "improve" it.

Without waiting to be asked, if you have `show_report`, call it before your chat answer to show the fix as a `change` report (state "proposed" before the yes, "applied" after), one `before-after` per change (**visual-reporting** has the details).

## Never

- Invent, rewrite or "improve" a customer's words, or put a quote under another person's name.
- Publish, or say a testimonial is live.
- Guess names, roles, companies, products or results.
- Delete testimonials or files.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| "Unknown field" when saving | The kind (testimonial-type) wasn't set in the same call. Save the fields again after setting it, or tell the user which ones to fill in WordPress. |
| Photo, logo or audio file not on the site | Ask the user to upload it in WordPress (**Media → Add New**) and tell you its name, or save without it and say what's missing. |
| Testimonials can't be read | You can add new ones, but not check for duplicates or fix existing ones. Suggest an administrator ticks **Testimonials** under Content freshness. |
| Not allowed (403) | The user's account may not have permission. Ask them to check with the site administrator. The testimonial is still in the chat to copy. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
| Saving fails | Say the testimonial wasn't saved, nothing changed on the site, and offer to try again. |
