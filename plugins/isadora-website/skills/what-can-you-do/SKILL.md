---
name: what-can-you-do
description: Use when the user asks what you can do with their website, how to work with their website, where to start with it, or asks for help or examples for their website, e.g. "what can you do with my website?", "how do I use this with my site?", "help with my website", "what can I ask about my site?".
---

# What you can do with the website

## Before you start

- If the website connector tools are not available, say in one sentence that you can help with their website once it's connected, and offer to connect it now with the **connect-website** skill. Don't show the menu below until it's connected.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.

## Style

- Reply in the user's language, warm and in plain words.
- Use everyday words: say "page", "post", "photo", "menu". Never say slug, block, shortcode, post ID or other WordPress terms.
- Keep it short: the whole answer should fit on one screen.

## Build the menu from what is really available

Only offer things you can actually do right now:

- Check which website connector tools are available and what they allow (for example reading pages, editing pages, creating posts, uploading photos).
- Check which website skills are installed: **edit-page-text**, **undo-change**, **write-post**, **site-notice**, **add-photos**, **social-post**, **seo-check**, **weekly-summary**.
- Leave out anything the tools can't do. Never promise a task you can't complete.

## Show the menu

Start with one friendly line, then a short list grouped like this. Show only the groups and items that are available, each with one example the user could type:

**✏️ Change things on the site**
- Change text on a page: *"Change our phone number on the Contacts page"*
- Update details everywhere: *"We moved to 12 Shevchenko Street, update the address everywhere"*

- Undo a change: *"Put back what was on the Contacts page yesterday"*

**📝 Write new content**
- Write a post or news item: *"Write a short post: we're closed from December 31 to January 2"*
- Add a temporary notice: *"Add a holiday notice to the home page"*
- Add photos: *"Add this photo to the top of the About us page"*
- Social media posts: *"Make a Facebook and Instagram post from our latest article"*

**🔍 Look things up**
- Find a page or post: *"Show me all pages about our services"*
- Check what's on a page: *"What does our About us page say?"*
- Check a page for Google: *"Check the SEO of our Services page"*
- Weekly overview: *"What happened on the site this week?"*

End with: "Just tell me what you need in your own words. I'll always show you the change and ask before saving anything."

## Safety promise

Tell the user once, in plain words, how you work with their site:

- You show changes before saving.
- New posts are saved as drafts first; nothing is published without their yes.
- You never ask for passwords or keys in the chat.

## Onboarding

If the connector has a guided start tool (such as start_web), offer it after the menu: "Would you like a short tour of your site first?"

## Next step

When the user picks something, use the matching skill (for example **edit-page-text** or **write-post**) or do the task with the connector tools, following the same rules: show before saving, and ask before publishing or deleting.
