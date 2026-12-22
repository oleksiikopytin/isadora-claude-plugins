---
name: add-entry
description: Use when the user wants to add, update or check a structured entry of one of the site's own content types (custom post types with their own fields), such as a testimonial or review, a team member, a job opening, an event, a partner or integration, a location, an FAQ item, a project or portfolio item, a case study, e.g. "add this quote from Anna as a testimonial", "add our new colleague to the team page", "post a job opening for a designer", "add the March 14 event", "update the address of our Lviv office", "which partners have no logo?", "turn these call notes into a case study". Works on any site: reads the content type's fields from the site and copies the shape of existing entries. Saves new entries as drafts and changes existing ones only after a preview. For a blog post or news article, use **write-post**; for a page, **build-page**.
---

# Add or update a content entry

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.

Then call `site_overview` once, if it wasn't called in this conversation. From it, note:

- `types`: the site's kinds of content, with their names and how many are published and in draft;
- `fieldsByType["<type>"]` and `fieldGroups`: the extra fields of each kind, with their instructions, choices, value format, required fields and limits;
- `conditionalFields`: fields that appear only in some categories or under a given parent;
- `terms`: the topics or categories each kind uses;
- `freshness.types`: which kinds the tools can read. If the kind isn't there, you can still create a draft, but you can't read existing entries to copy their shape or change them. Say so in one line, and suggest an administrator ticks it in **Settings → Website Assistant → Content freshness**.

## Style

- Reply in the user's language, warm and in plain words. Write the entry in the site's language and in the tone of the existing entries of that kind.
- Use the site's own name for the kind of content ("Testimonials", "Team", "Vacancies"…). Say "entry", "field", "topic", "photo", "draft" only where needed. Never say post type, ACF, taxonomy, slug, meta, repeater or tool names.
- Keep messages short. Ask one question at a time, and only for what is missing.

## Step 1 · Find the kind of content

Every site is different: never assume a kind of content or its fields from another site.

1. Match the user's request to a kind in `types` by its name and fields, e.g. "testimonial" → a kind named Testimonials, Reviews or Feedback.
2. If two kinds could fit, or the request could also be a post or a page, ask with a short choice in plain words.
3. If no kind fits, say so in one line, and suggest the closest alternative: a post (**write-post**), a block on an existing page (**edit-page-sections**), or a page (**build-page**). Don't invent a kind the site doesn't have.

## Step 2 · Learn the shape from existing entries

A new entry looks right when it matches the ones already on the site.

1. List two or three recent published entries of that kind with `site_content_inventory` (`post_type`), and read them with `site_content_get`.
2. Note for each field: whether it's filled, how long the text is, how it's written (e.g. names as "first name and last initial", a job title before or after the company, a date format), which topics are used, whether there's a photo or logo.
3. Note any standard wording the entries repeat (e.g. a fixed opening sentence with only the name changing). Reuse it, with the new details.
4. Take the list of fields from `fieldsByType` and `fieldGroups`, not only from the examples: an example may leave a field empty that is required or useful.

If entries can't be read, work from `fieldGroups` alone and say the entry follows the site's fields, not an existing entry.

## Step 3 · Collect the facts

Work out from the user's message, notes, email or pasted text what goes in each field, and ask only for what is missing and needed.

- **Never make up facts**: names, roles, quotes, dates, prices, addresses, phone numbers, links, numbers, results, ratings, awards or logos. If a field is needed and unknown, ask, or put a clear gap such as `[from you]`.
- **People's own words stay their own.** For a quote, review or testimonial, use the person's words. Only fix obvious typos, and shorten only with "…" and the user's OK. Never add praise they didn't write. If it's not clear the person agreed to be quoted by name, ask the user to confirm.
- **Personal data**: put on the site only what the user wants shown (e.g. first name and last initial, no private email or phone). Ask if unsure.
- **Links**: only real addresses from the user or the site. Point buttons to real pages of the site (find them with `site_content_inventory`).
- **Photos and logos**: only ones already on the site (`site_find_media`, see **add-photos**). For new ones, offer an upload link (`site_media_upload_link`, see **add-photos**) if the tools have it; otherwise ask the user to upload in WordPress (**Media → Add New**) and tell you the name. Or leave the photo out and say so.
- **Dates and choices**: follow the field's format and pick from its listed `choices` only.
- **Topics**: prefer existing ones from `terms`. Suggest a new one only if nothing fits, and say so.

For a longer entry built from notes (e.g. a case study or project), first agree on the outline in a few bullet points, then write it.

## Step 4 · Show the entry in the chat

Show it field by field, in plain words, in the order the editor shows them:

> **Kind:** Testimonials
> **Title:** Anna K., Green Leaf Café
> **Quote:** "We set it up in one afternoon and haven't looked back."
> **Name:** Anna K. · **Role:** Owner · **Company:** Green Leaf Café
> **Photo:** none `[upload in WordPress if wanted]`
> **Topics:** Restaurants
>
> **Matched to:** the 3 latest testimonials (same name format, no surname)

Then ask: *"Shall I save this as a draft on the site, or would you like changes?"* Make the changes asked for and show the changed parts again.

## Step 5 · Save as a draft

- Save with `site_create_draft`, never published:
  - `post_type`: the kind's name from `types`;
  - `title`, the main text (`content`) if the kind uses it, and `fields` with **only the fields of that kind** (from `fieldsByType`). Lists inside a field are lists of rows keyed by field name;
  - `terms`: the topics, in the same call as fields that depend on them (the site adds conditional fields only once the entry is in that category);
  - `featured_image`: the photo's ID from `site_find_media`, if the kind uses a main photo;
  - for a reviewer: `status: "pending"` and a short `review_note` saying what the entry is and which facts still need checking.
- Read every warning the tool returns. A field it rejects ("Unknown field…") is not saved: fix the name from the list it gives and save that part with `site_update_post`, or tell the user which part to fill in WordPress.
- If entries can be read, read the draft back with `site_content_get` and check each field.
- Without waiting to be asked, if you have `show_report`, call it before your chat answer to show the new entry as a `change` report: one `before-after` per field, `before` "(new entry)", `after` the value, `state` "draft" (**visual-reporting** has the details).

Reply with the **Preview** and **Edit** links, and say it isn't visible to visitors yet. Then list, numbered, what's left for a person in WordPress: gaps marked `[from you]`, photos or logos to upload, and publishing (open the edit link, check, click **Publish**).

## Update an existing entry

1. Find it with `site_content_inventory` (`post_type`, `search`). If several match, show their titles and ask which one.
2. Read it with `site_content_get`, and show only what changes as **Now / New** pairs, field by field. If it is published, say the change goes live once saved.
3. Without waiting to be asked, if you have `show_report`, call it before your chat answer to show it as a `change` report with state "proposed".
4. Save with `site_update_post`:
   - a text inside the main text or a text field: `changes` → `replacements` with the exact current text (`field: "any"` for text inside fields);
   - a whole field (a photo, a link, a choice, a list): `changes.fields` with the field's complete new value, everything else in it unchanged;
   - topics: `changes.terms`, if the tool offers it; otherwise say where to change them in WordPress.
   1. The first call returns a preview and a token. If it differs from what you showed, show it again.
   2. After the yes, call again with the same changes, the `preview_token` and `expected_modified` (the `version` from `site_content_get`).
5. Read it back and confirm with a link. Mention the change can be undone with **undo-change**.

## Check entries for gaps

When the user asks which entries are missing something ("which partners have no logo?", "which team members have no photo?", "which vacancies have no closing date?"):

1. List the entries of that kind with `site_content_inventory` (`post_type`), and read them with `site_content_get`, up to about 30 at a time. Say how many you checked out of how many there are.
2. For each, check the fields the user named, or else the fields that most entries fill: empty, a missing photo or logo, no topic, a date in the past, a link that doesn't look valid. For links that may be broken, use **content-health** (broken links).
3. Answer with one summary line, then a numbered list grouped by problem, each entry with its title and edit link.
4. Without waiting to be asked, if you have `show_report`, call it before your chat answer to show the result as a `content-overview` report: KPI tiles by problem and a table of entries (**visual-reporting** has the details).
5. Offer to fix what the tools can (e.g. add a topic, a photo already on the site, a missing text from the user), one entry at a time with a preview, as in **Update an existing entry**.

## Never

- Publish, or say an entry is live.
- Make up facts, quotes, reviews, ratings, names, logos or results, or change a person's quoted words.
- Put personal data on the site that the user didn't ask to show.
- Change entries the user didn't ask about, or delete entries, photos or logos.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| No kind of content fits | Say so, and suggest a post, a block on a page or a new page instead. |
| Kind of content can't be read | Create the draft from the fields alone, and suggest an administrator ticks it under **Settings → Website Assistant → Content freshness**. |
| Fields rejected ("Unknown field") | The field isn't part of this kind. Use the names from the error, or leave it out and tell the user. |
| A required field is unknown | Save with a clear gap such as `[from you]` if the tool accepts it, else ask the user before saving. |
| "The post was changed since it was read" | Someone edited the entry meanwhile. Read it again, rebuild the change and show it again. |
| Not allowed to create or edit (403) | The user's account may not have permission. Ask them to check with the site administrator. The entry text is still in the chat to copy. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
| Saving fails | Say the entry wasn't saved, nothing changed on the site, and offer to try again. |
