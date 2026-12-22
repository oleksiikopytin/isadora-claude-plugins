---
name: add-photos
description: Use when the user wants to add, replace or describe photos or images on their website, put a photo on a page or post, or fix missing image descriptions, e.g. "add this photo to the About us page", "replace the team photo", "our photos need descriptions".
---

# Add photos to the website

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.
- Check what the connector tools can do with photos, and offer only what is possible. With the current website tools:

  | Can do | Can't do |
  |---|---|
  | Find photos already on the site (`site_find_media`) and show their names and descriptions | Take a photo straight from the chat |
  | Give the user a link to upload new photos themselves (`site_media_upload_link`), if the tools have it | |
  | Use a photo already on the site as the main photo of a **new** draft (`site_create_draft`) | Change the main photo of a page or post that already exists |
  | Put a photo already on the site into the text of a page or post, with its description (`site_update_post`) | Change the description saved with the photo itself, for the whole site |
  | Swap or add a photo inside a page section, e.g. the top banner or a card (`site_update_post` → `changes.fields`, see **edit-page-sections**) | |

  If the tools offer more than this (for example an upload tool), use it.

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

- **Photo already on the site**: find it with `site_find_media` by name or description. If several match, show a short list with names and dates and ask which one.
- **New photo, with `site_media_upload_link`**: a photo sent in the chat can't be passed on to the website, so say so in one line and give an upload link instead:
  1. Call `site_media_upload_link` with the photos wanted, in plain words with the place and shape. Give the user the link as it is, and say they may need to sign in to WordPress. The link works for 24 hours.
  2. When they say the photos are uploaded, call `site_media_uploads` with the `batch`. If it is empty, ask whether the page said "Uploaded".
  3. Look at each photo with `site_view_image`, say which photo goes where, and suggest descriptions (Step 3). If a photo is marked `small`, say it may look blurry in a large place.
  4. After the user's yes, save the descriptions with `site_media_describe`.
- **New photo, without that tool**: say plainly that you can't upload it, and ask the user to upload it in WordPress (**Media → Add New**) with a clear file name in plain words, e.g. `team-kyiv-office.jpg`. Ask them to tell you the name, then continue from there.

If you can see the photo (e.g. it was sent in the chat), check it's suitable: not blurry or very small. If it is, say so and ask whether to use it anyway. Never put photos that look like private documents, IDs or other people's personal data on the site without asking first.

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
- **In the text of a page or post**: with `site_update_post`, insert the photo at the agreed place as an image with its address from `site_find_media` and the description from Step 3. Use a `replacements` change anchored on the nearby text. The first call shows a preview; save with the token after the yes. This works only for pages whose main text the tools can change and is shown on the page: kinds of content ticked for checks, and pages not built entirely from page sections.
- **Inside a page section** (many pages are built from sections, e.g. "Hero › Image"): read the page with `site_content_get`, find the photo's place in its `fields` (a part whose format is a photo number), and follow **edit-page-sections**: save the whole section with the new photo's number from `site_find_media`, everything else in it unchanged. The description of a photo in a section is the one saved with the photo itself; if it is missing, say so (see "Fixing missing descriptions").
- **As the main photo of a new draft**: pass its ID as `featured_image` to `site_create_draft` (see **write-post**).
- **As the main photo of an existing page or post**: the tools can't do this. Give the photo's name and say where to set it in WordPress (**Featured image** in the page editor).
- Change only what was agreed. Keep the rest of the page exactly as it was.
- When replacing a photo, don't delete the old photo from the site: just swap it on the page.
- After saving, read the page again to check the photo is there with its description.
- Reply with a short note and a link to the page. If the user wants to see it, show an "after" screenshot on desktop and mobile with **visual-reporting** (mark the text next to the photo, since a photo itself has no text to highlight).

## Fixing missing descriptions

If the user asks to fix photo descriptions on a page or the whole site:

1. Find photos without a description:
   - **on a page or post**: read it with `site_content_get` and look for images in its text with an empty or missing description;
   - **across the site**: `site_find_media` shows each photo's saved description. Report the most recent ones without one, up to 20 at a time.
2. Suggest a description, in a short numbered list, only for photos you can actually see (for example, ones sent in the chat, or ones you looked at with `site_view_image`). Never write a description from the file name, page text or surroundings alone. For photos you can't see, list them and ask the user what each shows.
3. Ask the user to approve all, or pick which ones.
4. Save only the approved descriptions:
   - **photos in a page's text**: add the description to each image with `site_update_post` (preview, then save after the yes);
   - **the description saved with the photo itself**: the current tools can't change it. Give the user a short list (photo name → description) to paste in WordPress (**Media**, open the photo, **Alternative text**).

   Then confirm what was updated and what is left for them.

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
| Upload link expired | Make a new one with `site_media_upload_link`. |
| Upload not possible from the chat | Give an upload link, or without that tool ask the user to upload it in WordPress (**Media → Add New**) and tell you the file name. |
| Page built from sections | Place the photo in the section (Step 5, **edit-page-sections**). If the section has no place for a photo, say so, and suggest the site administrator places it. Give the photo's name and the description to use. |
| Not allowed (403) | The user's account may not have permission. Ask them to check with the site administrator. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
