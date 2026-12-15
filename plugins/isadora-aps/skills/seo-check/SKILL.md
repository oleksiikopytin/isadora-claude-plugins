---
name: seo-check
description: Use when the user wants to check or improve how a page or post shows up in Google and other search engines, or asks why a page isn't found, e.g. "check SEO of our Services page", "how can we rank better?", "is our home page good for Google?". To improve the text of many pages, or check links and facts, use **content-health** instead.
---

# Check a page for search engines

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.

## Style

- Reply in the user's language, warm and in plain words.
- Explain everything without jargon. Say "the title Google shows", "the short text under the title in Google", "headings", "photo descriptions", "links to your other pages". Never say meta description, H1, alt attribute, slug, canonical or schema without explaining them in plain words.
- Keep it short and practical: what to fix, why it matters, the suggested fix.

## Step 1 · Choose the page

- Use the page or post the user named. If none, ask which one, and suggest the home page or their most important service or product page.
- Ask one question if it isn't clear: **what should people search for to find this page?** e.g. *"dentist in Kyiv"*, *"wedding cakes Lviv"*. If the user doesn't know, suggest two or three phrases from the page content and let them pick.

## Step 2 · Check the page

This check only reads the page. Change nothing.

Check these, and note only real problems:

1. **Google title**: is there a clear title that includes the search phrase, about 50–60 characters?
2. **Short text under the title in Google**: is there one, about 120–155 characters, describing the page and inviting a click? (If `site_content_get` returns `seo`, use its `shownTitle` and `shownDescription` for checks 1 and 2: that is what Google gets.)
3. **Main heading**: is there one clear main heading on the page that matches the topic?
4. **Text**: does the page say clearly, early on, what it offers, for whom and where? Is the search phrase used naturally? Is there enough text (pages under about 150 words are often too thin)?
5. **Subheadings**: are longer texts broken into sections with subheadings?
6. **Photo descriptions**: do photos have descriptions?
7. **Links**: does the page link to the user's other relevant pages, e.g. contacts or related services?
8. **Contact details** (for local businesses): are the address, phone and city on the page or easy to reach?

Don't check things you can't see with the tools (such as page speed or Google rankings). If the user asks about them, say what you can't check and suggest a free tool such as Google Search Console or PageSpeed Insights.

## Step 3 · Report

Give a short report:

- Start with one line on the overall state, e.g. *"The page is in good shape, with 3 things to improve."*
- List up to five improvements, most important first. For each: what is missing, why it matters in one sentence, and a ready-to-use suggestion (the exact new title, the exact short text, a suggested heading).
- Mention one or two things that are already good, so the user knows what to keep.

Never invent facts for suggested text. Use only what is on the site or what the user told you.

Without waiting to be asked, if you have `show_report`, call it before your chat answer to show it as a `seo-scorecard` report (**visual-reporting** has the details): the eight checks as a checklist, and a preview of how the page may show in Google now and with your suggested title and short text.

## Step 4 · Offer to fix

Ask: "Would you like me to make these changes?" Let the user pick which ones.

- For text changes, use the **edit-page-text** rules: show before and after, save only after a yes, change only what was agreed.
- For photo descriptions, use the **add-photos** skill.
- For the title and short text shown in Google:
  - If `site_content_get` returns `seo`, the tools can change them: use `site_update_post` with `changes.seo` (`title`, `description`). Show the current and the new text first. Use `shownTitle` and `shownDescription` as "now", because they are what Google gets today. Save only after a yes.
  - The custom title can contain variables such as `%%sitename%%`. Keep them if the site's other titles use them, and explain them in plain words ("your site's name is added automatically").
  - If the tools can't set them, give the user the exact text to paste in WordPress, and say where: in the SEO box under the page editor, if the site has an SEO plugin. If it has none, say the site administrator may need to add one.

After saving, read the page again to check, and confirm with a link. Mention that Google usually takes from a few days to a few weeks to show changes.

## Never

- Change anything during the check.
- Promise rankings or a place in Google.
- Stuff the search phrase into the text unnaturally.
- Make up facts, reviews or locations.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Page not found | Show the closest titles and ask which one. |
| Can't read the SEO title or short text | Check the rest, and say these two couldn't be checked. Suggest the user looks in the SEO box under the page editor, if the site has one. |
| Not allowed to edit (403) | Give the suggestions as text so the user or the site administrator can paste them. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
