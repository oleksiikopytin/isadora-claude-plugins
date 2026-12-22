---
name: write-post
description: Use when the user wants to write, draft or publish a new blog post, news item, article or an article-like entry of another content type the site has (e.g. a glossary term, a resource article) on their website, or turn notes, a topic or an announcement into a post. For a new landing, campaign or service page, use **build-page**; for a structured entry with its own fields (testimonial, team member, vacancy, event, partner…), **add-entry**.
---

# Write a post for the website

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.

## Style

- Reply in the user's language, warm and in plain words.
- Use everyday words: say "post", "photo", "category", "draft". Never say slug, block, excerpt field, post ID or other WordPress terms.
- Keep messages short. Ask one question at a time.

## Step 1 · Understand the post

Work out these things from the user's message, and ask only for what is missing:

1. **Topic**: what the post is about.
2. **Key facts**: dates, prices, names, places, links. Never make up facts, numbers, quotes or contact details. If something is needed and unknown, ask.
3. **Reader**: who it is for (customers, partners, everyone). Assume customers if not said.
4. **Length**: short news (about 150 words) or a fuller article (about 500–800 words). Assume short news for announcements, fuller for advice or guides.

If the user already gave enough to write, don't ask. Go to Step 2.

## Step 2 · Match the site

- Read two or three recent posts on the site to match their tone, language and length.
- Write the post in the language the site's posts use, unless the user asks for another.
- Look at the existing categories and tags. Prefer existing ones; suggest a new one only if nothing fits.
- Check the extra fields in `site_overview`: the fields every post has (`fieldsByType["post"]`), and fields that appear only in some categories (`conditionalFields`, with their groups in `fieldGroups`). Fill the ones that fit the post; read an existing post of the same category to see how they are used.
- If the site has its own article-like content types in `types` (e.g. a glossary, FAQ, news or resources type) and the user's request clearly fits one, write it as that type: use its fields (`fieldsByType["<type>"]`) and topics (`terms`), and read one or two existing entries to match their shape. If unsure whether it's a post or that type, ask with a short choice.

## Step 3 · Write the draft in the chat

Show the draft in the chat first:

- **Title**: short and clear, under about 60 characters.
- **Text**: a short opening that says the main point, then short paragraphs. Use subheadings only in longer posts. End with a clear next step for the reader if it fits (call, book, visit, read more).
- **Short summary**: one or two sentences for previews and search results.
- **Category and tags**: from Step 2.

Then ask: "Shall I save this as a draft on the site, or would you like changes?"

Make any changes the user asks for and show the updated parts.

## Step 4 · Save as a draft

- Save the post as a **draft** with `site_create_draft`. Never publish in this step.
- If someone else approves posts before they go out, and the tool offers a `status` option, offer to send it for review: `status: "pending"` and a short `review_note`. It then waits under **Pending** in WordPress, with the note at the top of its editor.
- Set the title, text, summary, category and tags (`terms`), and the extra fields (`fields`). Give the category in the same call as the fields that depend on it: the site adds those fields only once the post is in that category. If the tool warns "Unknown field", the field isn't part of this kind of post or category: fix the name from the list in the warning, or leave it out and say so.
- For the main photo, follow the **add-photos** skill. The tools can use a photo that is already on the site as the post's main photo. They can't take a photo straight from the chat: give an upload link (`site_media_upload_link`) if the tools have it, or ask the user to upload it in WordPress (**Media → Add New**) first and tell you its name, or add it themselves after saving.
- After saving, check the result: read the post back if the tools can read this kind of content. Otherwise check what the save returned.
- Share the preview link and say it is not visible to visitors yet.

## Step 5 · Publish (only when asked)

The website tools save new posts only as drafts. They can't publish or schedule. Someone with permission publishes in WordPress, which also gives the site owner a final check.

When the user wants it published:

- Give the edit link and say: open it, check the post, and click **Publish**.
- To publish later, they can set the date and time next to **Publish immediately** (or **Publish** → the date, depending on the editor) and click **Schedule**. Repeat the date and time they want back to them, with the weekday.
- Never say a post is published or scheduled. You can't see that until it happens. If they ask later, you can check whether it's live by opening its link.

If a future version of the tools can publish, publish only after a clear yes such as "publish it". "Looks good" alone is not enough: ask "Shall I publish it now?" Then share the live link.

## Never

- Publish without the user's clear yes.
- Make up facts, prices, dates, quotes, reviews or contact details.
- Change or delete other posts.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Not allowed to create or publish (403) | The user's account may not have permission. Ask them to check with the site administrator. The draft text is still in the chat to copy. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
| Saving fails | Say the post wasn't saved, nothing changed on the site, and offer to try again. |
| Photo can't be added | Save the post without the photo and tell the user which photo to add on the site. |
