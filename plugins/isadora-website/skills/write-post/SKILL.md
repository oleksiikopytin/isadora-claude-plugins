---
name: write-post
description: Use when the user wants to write, draft or publish a new blog post, news item or article on their website, or turn notes, a topic or an announcement into a post.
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

## Step 3 · Write the draft in the chat

Show the draft in the chat first:

- **Title**: short and clear, under about 60 characters.
- **Text**: a short opening that says the main point, then short paragraphs. Use subheadings only in longer posts. End with a clear next step for the reader if it fits (call, book, visit, read more).
- **Short summary**: one or two sentences for previews and search results.
- **Category and tags**: from Step 2.

Then ask: "Shall I save this as a draft on the site, or would you like changes?"

Make any changes the user asks for and show the updated parts.

## Step 4 · Save as a draft

- Save the post as a **draft**. Never publish in this step.
- Set the title, text, summary, category and tags.
- If the user sent photos, add them following the **add-photos** skill (it uploads them and writes their descriptions). If photos can't be added, say so and suggest adding them on the site.
- After saving, read the post back to check it saved correctly.
- Share the preview link and say it is not visible to visitors yet.

## Step 5 · Publish (only when asked)

- Publish only after a clear yes, such as "publish it". "Looks good" alone is not enough: ask "Shall I publish it now?"
- If the user wants it published later, schedule it for the date and time they give, and repeat that date and time back.
- After publishing, share the live link.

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
| Photo upload fails | Save the post without the photo and tell the user which photo to add on the site. |
