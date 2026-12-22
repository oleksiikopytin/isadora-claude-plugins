---
name: weekly-summary
description: Use when the user asks for an overview or report of their website, e.g. "what happened on the site this week?", "weekly summary", "give me a site update". For a full check of content that needs attention, use **content-health** instead.
---

# Weekly website summary

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.
- This skill only reads the website. It never changes anything.

## Style

- Reply in the user's language, warm and in plain words.
- Use everyday words: say "page", "post", "draft", "notice". Never use WordPress terms.
- Keep it short: the whole summary should fit on one screen. Skip empty sections instead of writing "nothing".

## Period

Cover the last 7 days unless the user asks for another period (e.g. "this month", "since Monday"). State the period at the top with dates, e.g. *"December 4–11"*.

## What to check

Check only what the tools can read. Leave out anything they can't.

1. **Published**: posts and pages published in the period, with titles and links.
2. **Changed**: pages and posts updated in the period, and by whom if known.
3. **Waiting**: drafts not yet published, oldest first, with how long they've waited. Scheduled posts with their publish date.
4. **Notices**: notices on the home page (see **site-notice**) whose end date has passed or ends in the next 7 days. Find them by their `isadora-notice ends YYYY-MM-DD` markers; for notices without markers, read the dates from the text.

For checks 5 and 6, look only at the home page, the main menu pages and the 10 most recently changed pages or posts. Don't read the whole site.

5. **Out of date**: up to three pages or posts that mention a date, year, price or offer that looks past, e.g. "Summer sale 2025" or last year's opening hours.
6. **Needs a look**: up to three quick SEO issues on the most important pages, e.g. a missing description under the title in Google or photos without descriptions (see **seo-check** and **add-photos**).
7. **Site updates** (if the tools can read them): plugins, themes or WordPress itself waiting for updates. Only report them: never update anything.

## Show the summary

Use this shape, keeping only sections with something in them:

> **📊 Your website, December 4–11**
>
> **✅ Published:** 2 posts: *Holiday opening hours*, *New winter menu*
> **✏️ Changed:** Contacts page (phone number)
> **⏳ Waiting:** 1 draft, *Spring workshop*, waiting 12 days
> **📢 Notices:** Holiday notice ends January 2, remember to remove it after
> **🕰️ Out of date:** *Summer sale 2025* page still mentions last summer's prices
> **🔍 Worth a look:** Services page has no description under the title in Google
>
> **Next step:** Shall I publish the *Spring workshop* draft or update the *Summer sale* page?

End with one or two suggested next steps the user can say yes to, using the matching skill: **write-post** to finish or publish a draft, **edit-page-text** to fix out-of-date text, **site-notice** to remove a notice, **seo-check** for a full check of one page, **content-health** to check facts, links or content that needs attention.

Without waiting to be asked, if you have `show_report`, call it before your chat answer to show the summary as a `weekly` report (**visual-reporting** has the details): the numbers as tiles, and the out-of-date and worth-a-look items as a short list.

If nothing happened in the period, say so in one friendly line and suggest one useful thing to do, e.g. writing a short news post.

## Regular summaries

If the user wants this every week and a tool for scheduled tasks is available, offer to set one up, e.g. every Monday at 9:00 in their time zone, and say what it will do (read the site and send this summary). If no such tool is available, say they can ask for it any time with "weekly summary".

## Never

- Change, publish, update or delete anything while making the summary.
- Guess at numbers you can't read: leave them out.
- Show visitors' or customers' personal data.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Some information can't be read | Show what you could read and say in one line what's missing. |
| Not allowed (403) | The user's account may not have permission to see everything. Show what's available and suggest checking with the site administrator. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
