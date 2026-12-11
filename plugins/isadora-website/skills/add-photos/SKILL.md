---
name: add-photos
description: Use when the user wants to add, replace or describe photos or images on their website, put a photo on a page or post, or fix missing image descriptions, e.g. "add this photo to the About us page", "replace the team photo", "our photos need descriptions".
---

# Add photos to the website

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.
- Check what the connector tools can do with photos: upload a new photo, find photos already on the site, place a photo on a page or post, set a photo's description. Offer only what is possible.

## Style

- Reply in the user's language, warm and in plain words.
- Use everyday words: say "photo", "page", "post", "description". Never say media library, attachment ID, alt attribute, block or other WordPress terms.
- Keep messages short. Ask one question at a time.

## Step 1 · Understand the request

Work out from the user's message, and ask only for what is missing:

1. **Which photo**: a photo the user sent in the chat, or one already on the site.
2. **Where**: which page or post, and where on it (top, after a certain paragraph, replacing an existing photo). For a post, it can also be the main photo shown in previews.
3. **What it shows**, if it isn't clear from the photo itself: people's names, the place, the product.

## Step 2 · Get the photo onto the site

- **Photo sent in the chat**: upload it if the tools can. Give it a clear file name in plain words, e.g. `team-kyiv-office.jpg`.
- **Photo already on the site**: find it by name or description. If several match, show a short list with names and dates and ask which one.
- **Can't upload from the chat**: say so plainly. Ask the user to upload it on the site themselves (in WordPress, **Media → Add New**), then tell you its name, and continue from there.

Before uploading, check the photo is suitable: not blurry or very small. If it is, say so and ask whether to use it anyway. Never upload photos that look like private documents, IDs or other people's personal data without asking first.

## Step 3 · Write a description

Every photo gets a short description that says what it shows, for visitors who can't see images and for search engines.

- One plain sentence, about 5–15 words, in the language of the site.
- Describe what is in the photo, e.g. *"Our team of five in the Kyiv office"*. Don't start with "Image of" or "Photo of".
- Never guess names of people or places. If they matter and are unknown, ask.

## Step 4 · Show the plan and ask

Show the user:

> **Photo:** team-kyiv-office.jpg
> **Where:** About us page, at the top, replacing the old team photo
> **Description:** Our team of five in the Kyiv office
>
> Shall I add it?

If the page is published, say the photo will be live once saved.

## Step 5 · Place it

- Place the photo only after the user's yes.
- Change only what was agreed. Keep the rest of the page exactly as it was.
- When replacing a photo, don't delete the old photo from the site: just swap it on the page.
- After saving, read the page again to check the photo is there with its description.
- Reply with a short note and a link to the page.

## Fixing missing descriptions

If the user asks to fix photo descriptions on a page or the whole site:

1. Find photos without a description (on that page, or the most recent ones on the site, up to 20 at a time).
2. Suggest a description, in a short numbered list, only for photos you can actually see (for example, ones sent in the chat or ones the tools let you view). Never write a description from the file name, page text or surroundings alone. For photos you can't see, list them and ask the user what each shows.
3. Ask the user to approve all, or pick which ones.
4. Save only the approved descriptions, then confirm how many were updated.

## Never

- Save, replace or delete without the user's yes.
- Delete photos from the site.
- Guess people's names in descriptions.
- Describe a photo you can't see.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Photo too large or wrong format | Say so and ask for a JPG or PNG under about 5 MB, or a smaller version. |
| Upload not possible from the chat | Ask the user to upload it in WordPress (**Media → Add New**) and tell you the file name. |
| Page can't be edited safely (e.g. built with a page builder) | Say so, and suggest the site administrator places it. You can still upload the photo and set its description. |
| Not allowed (403) | The user's account may not have permission. Ask them to check with the site administrator. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
