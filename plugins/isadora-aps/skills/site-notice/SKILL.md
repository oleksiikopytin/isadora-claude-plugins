---
name: site-notice
description: Use when the user wants to tell visitors about something temporary, e.g. holiday closing, changed opening hours, a sale, an event or an important announcement, or wants to remove such a notice, e.g. "we're closed for the holidays", "add an announcement", "take the notice down".
---

# Add or remove a notice on the website

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.
- If the user wants to remove a notice, go to **Removing a notice** below.

## Style

- Reply in the user's language, warm and in plain words.
- Use everyday words: say "notice", "home page", "post". Never say block, widget, shortcode, post ID or other WordPress terms.
- Keep messages short. Ask one question at a time.

## Step 1 · Understand the notice

Work out from the user's message, and ask only for what is missing:

1. **What**: the message (e.g. closed, changed hours, sale, event).
2. **When**: start and end dates, and times if they matter. Repeat dates back with the weekday to avoid mistakes, e.g. *"Wednesday, December 31 to Friday, January 2"*.
3. **Details**: anything visitors need, e.g. who to contact meanwhile or when you reopen. Never make up details: ask.

## Step 2 · Choose where it goes

Offer only the options the connector tools can actually do, and recommend one:

1. **Top of the home page** (recommended for closings and changed hours): a short notice added at the very top of the home page content.
2. **A news post**: for announcements with more detail, such as an event or a sale. Use the **write-post** skill for this.
3. **Both**: a short notice on the home page that links to the news post.

If the site has a special notice or banner feature the tools can use, offer it as the first choice instead.

**Check the home page before offering option 1.** Find it with `site_content_inventory` (`search` for its title), then read it with `site_content_get`. Offer option 1 only if all of these are true:

- pages can be read and changed (pages are ticked for checks, and `canUpdate` is true);
- the page's main text (`content`) isn't empty;
- that text is what visitors see at the top of the page.

Many sites build the home page from page sections instead: the main text is empty or unused, and the page is made of extra fields. The APS home page is like this (its layout, `templateName`, is **Front page**, with sections such as the top banner, services and a call to action). A notice added to the main text of such a page would not show. In that case, say so in one line, and recommend a news post (option 2). Also mention that the site's developer can add a banner area the assistant can use later.

Only if the user insists on the home page: offer to add one short line to the text of its top banner (see **edit-page-text**; the text is in `sectionTexts`, e.g. "Hero › Description"), and say that this changes the banner's own text, has no hidden markers, and must be put back by hand later (note the original text, so **undo-change** or you can restore it).

## Step 3 · Write and show the notice

Write it short: one or two sentences, with the dates and the most important detail. Example:

> 🎄 **Holiday hours:** we're closed from Wednesday, December 31 to Friday, January 2. We'll be back on Monday, January 5. For urgent questions, email info@example.com.

Show where it will go and ask: "Shall I add this to the top of your home page?" If the page is published, say the notice will be live once saved.

## Step 4 · Add it

- Add the notice with `site_update_post`, as a `replacements` change that puts it before the first piece of the page's text. The first call shows a preview; save with the token after the user's yes.
- Add only the notice. Keep everything else on the page exactly as it was.
- Make the notice easy to find later: keep it as one separate piece at the top of the page, and put a hidden marker right before it and right after it, with the end date in `YYYY-MM-DD` form:

  ```
  <!-- isadora-notice ends 2027-01-02 -->
  …the notice…
  <!-- /isadora-notice -->
  ```

  Visitors don't see the markers. They let you, and the **weekly-summary** skill, find the notice and its end date later. If the tools can't keep hidden markers in the page, say the notice will have to be found by its text.
- After saving, read the page again to check the notice is there and the rest of the page is unchanged.

## Step 5 · Confirm and plan removal

- Reply with a short note and a link to the page.
- Offer once to show how the notice looks, on desktop and mobile, with **visual-reporting** screenshots (the notice is new, so an "after" screenshot is enough).
- Remind the user of the end date and say they can ask you to remove it any time ("Remove the holiday notice").
- If a tool for scheduled tasks or reminders is available, offer to set a reminder for the day after the end date. Don't promise automatic removal unless a tool can really do it.

## Removing a notice

1. Find the notice on the home page (or the page the user names) by its `isadora-notice` markers, or by its text if it has none. If there are several notices, list them and ask which one.
2. Show the notice text and ask: "Shall I remove this notice?"
3. Remove only the notice and its markers. Keep everything else exactly as it was.
4. Read the page again to check, and confirm with a link.

If the notice was a news post, don't delete it. Old news is usually fine to leave as is. If the user wants visitors to stop seeing it, the tools can't unpublish posts. Give the post's edit link and say: open it, and next to **Status** choose **Draft** (or click **Switch to Draft**), then **Update**. Alternatively, offer to add a line at the top of the post, e.g. *"Update: we're open as usual again."*

## Never

- Save or remove anything without the user's yes.
- Make up dates, hours, contact details or offers.
- Change other parts of the page.
- Delete pages or posts.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Home page can't be edited (e.g. it's built with a page builder the tools can't change safely) | Say so, and offer a news post instead, or suggest the site administrator adds the notice. |
| Not allowed to edit (403) | The user's account may not have permission. Ask them to check with the site administrator. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
| Saving fails | Say nothing was changed on the site and offer to try again. |
