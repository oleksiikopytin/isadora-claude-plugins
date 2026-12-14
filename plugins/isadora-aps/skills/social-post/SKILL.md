---
name: social-post
description: Use when the user wants text for social media based on their website, e.g. turn a post or page into a Facebook, Instagram, LinkedIn or Telegram post, or announce new content from the site.
---

# Turn website content into social media posts

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.
- This skill only reads the website. It never changes the site and never posts to social media: the user copies the text and posts it themselves.

## Style

- Reply in the user's language, warm and in plain words.
- Use everyday words: say "post", "page", "link". Never use WordPress terms.
- Keep messages short. Ask one question at a time.

## Step 1 · Choose the content

- Use the post or page the user named. If they said "the latest post", use the newest published one.
- If nothing is named, show the three newest published posts by title and date and ask which one.
- Only use published content. If it's still a draft, say so and ask whether to write the social text anyway (to post once it's published).

## Step 2 · Choose the networks

Ask which networks they use, unless they already said. Offer: Facebook, Instagram, LinkedIn, Telegram. Remember the answer for the rest of the chat.

## Step 3 · Write

Read the post or page and write one version per network, in the language of the original unless the user asks for another.

| Network | Length | Notes |
|---|---|---|
| **Facebook** | 40–80 words | Friendly opening line, the main point, then the link. 0–2 emojis. |
| **Instagram** | 50–125 words | Strong first line (it shows before "more"). Links in captions don't work: end with "Link in bio" or ask the user how they share links. 3–8 relevant hashtags at the end. |
| **LinkedIn** | 60–150 words | Professional tone. Lead with the value for the reader, short paragraphs, the link at the end. 0–3 hashtags. |
| **Telegram** | 30–80 words | Short and direct. Bold the key line. The link at the end. |

For every version:

- Lead with what matters to the reader, not "We published a new post".
- Use only facts from the post or page. Never add prices, dates, offers or claims that aren't there.
- Include the post's real link from the site (except Instagram, as above).
- End with a simple call to action that fits, e.g. read more, book, call, visit.

## Step 4 · Show and adjust

- Show each version in its own code block so the user can copy it with one click, with the network name above it.
- Ask if they want changes: shorter, more formal, more fun, different emojis, another language.
- If the post has a main photo, mention it and suggest using it with the social post. Don't download or change photos.

## Never

- Change anything on the website.
- Post to social media or claim that something was posted.
- Make up facts, prices, offers, reviews or results.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Post not found | Show the newest titles and ask which one. |
| Post is very short or has no real content | Say so and ask the user for one or two key points to add. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
