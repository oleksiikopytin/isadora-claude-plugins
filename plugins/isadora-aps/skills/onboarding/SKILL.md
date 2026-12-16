---
name: onboarding
description: Use when the user asks what they can do with their website, where to start, how to work with the site, or wants a tour, help or examples, or names their site, e.g. "what can I do with our website?", "what can you do with my website?", "where do I start?", "help with my website", "show me around our site", "how is our website organised?", or just says hello about their website. Also when the user asks for the visual or interactive welcome card, or types "start_web".
---

# Getting started with the website

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.

Exception for this skill: if the user only asks what is possible and the site isn't connected, say in one sentence that you can help with their website once it's connected, and offer to connect it now. Don't show the menu below until it's connected.

## Style

- Reply in the user's language, warm and in plain words.
- Use everyday words and the site's own names for things. Say "Case Studies", "Insights", "pages", "topics", "extra fields", "drafts". Never say post type, taxonomy, ACF, slug, block, shortcode, MCP or tool names.
- Call the site by its name: the name in `site` from `site_overview`, or else the connector's name without " MCP" (the name made from the address in **connect-website**, step 1). Never use a site name from an example.
- Keep it short: the first answer should fit on one screen.

## Two ways to onboard

| The user… | Do this |
|---|---|
| asks in their own words ("what can I do…?", "where do I start?", "hello") | **Conversation** (below). This is the default. |
| asks for the visual or interactive overview, the welcome card, a tour with buttons, types "start_web", or picks **Start Website Assistant** from the **+** menu | Read `references/visual-onboarding.md` and follow it. |

Never show the visual card unless the user asked for it.

## Conversation onboarding

### Step 1 · Get to know the site

Call `site_overview` once per conversation, before answering. It shows nothing to the user and returns:

- `site`: the site name, address and the user's name;
- `types`: what kinds of content the site has, with how many are published and in draft;
- `fieldsByType` and `terms`: the extra fields and the topics or categories of each kind of content;
- `templates` in `types`, with `fieldsByTemplate` and `fieldGroups`: the page layouts (e.g. **Flexible global page**, **Pricing page**) and the sections each one has; `conditionalFields`: extra fields that appear only on some pages or in some categories;
- `guidelines`: the site's own writing rules (they come first, before general advice);
- `docs`: the site's help articles, and `helpNewUrl`: the link for adding a new one;
- `drafts`: drafts you made for the user earlier;
- `freshness`: whether the content can be checked, how much hasn't been updated for a long time, and suggestions from earlier checks still waiting;
- `prompts`, `capabilities`, `status`: ideas for you to pick from. Don't paste them; they are written for you, not for the user.

If `site_overview` isn't there (an older version of the website plugin), use what the other website tools tell you, and don't call `start_web` unless the user asks for the visual card.

### Step 2 · Welcome

One or two lines:

- Greet the user by first name.
- Say what's on the site in plain words, with real numbers, e.g. *"Your site has 24 Insights, 9 Case Studies and 12 pages."*
- If there are suggestions from earlier checks still waiting (`freshness.review`), or drafts waiting, mention it in one line, e.g. *"3 suggestions from the last content check are still waiting for you."*

### Step 3 · What you can ask

Show a short menu. Include only groups and items that really work right now: check which website tools are connected and which website skills are installed. Each item gets one example sentence the user could type, using the site's real names (kinds of content, page titles, topics).

**✏️ Change things on the site** (**edit-page-text**, **edit-page-sections**, **undo-change**)
- Change text on a page: *"Change our phone number on the Contacts page"*
- Update details everywhere: *"We moved to a new address, update it everywhere"*
- Change the sections of a page: *"Add a questions block to the Careers page"* (only when pages can be read: `page` is in `freshness.types`)
- Undo a change: *"Put back what was on the Contacts page yesterday"*

**📝 Write something new** (**write-post**, **build-page**, **site-notice**, **add-photos**, **social-post**)
- Write a post or a Case Study as a draft: *"Write a short Insight about our new office"*
- Build a new page on the right layout: *"Make a landing page for our March webinar"* (only if `site_overview` lists page `templates`)
- Add a temporary notice: *"Add a holiday notice to the home page"*
- Add photos: *"Add this photo to the top of the About us page"*
- Social media posts: *"Make a LinkedIn post from our latest Insight"*

**🩺 Keep your content healthy** (**content-health**; only when `freshness.enabled` is true)
- Find broken links: *"Can you check if there are any broken links?"*
- Find content that needs attention: *"Which pages haven't been updated in a long time?"*
- Check facts are still correct: *"Is any information on our website outdated?"*
- Improve the text: *"Help me improve the content on our website"*

**🔍 Look things up** (**seo-check**, **weekly-summary**, **change-report**, help articles)
- Find a page or post: *"Show me all pages about our services"*
- How the site is organised: *"Explain how our website is organised"*
- How to do something in WordPress: *"How do I add a new Case Study?"* (only if there are help articles)
- Check a page for Google: *"Check how our Services page looks in Google"*
- Weekly overview: *"What happened on the site this week?"*
- Report of changes made with Claude, for a review: *"List everything we changed this month, with sources"* (only if the website tools have `site_change_log`)

**📊 See it visually** (**visual-reporting**; only if the website tools have `show_report`)
- Charts of a check: *"Show our link check as a chart"*
- Before-and-after screenshots of a change, desktop and mobile: *"Show me the Contacts page before and after"* (only with Claude in Chrome and `site_capture_prepare`)

**🧩 Made for APS** (**regulation-watch**, **case-study-builder**, **add-testimonial**, **partner-listing**)
- Update payroll, tax and HR figures after a rule change: *"The new Social Security wage base is out, update our site"*
- Year-end check of figures: *"Is our year-end content ready for January?"*
- Turn a customer win into a Case Study: *"Make a case study from these call notes"*
- Add a customer testimonial, written, audio or video: *"Add this quote from Katie C. as a testimonial"*
- Add or update a partner or integration: *"We now have a 360 integration with Empower, add it to the directory"*

If content checks are turned off (`freshness.enabled` is false), leave out that group. If the user asks about it, say an administrator can turn it on in **Settings → Website Assistant** (link: `freshness.settingsUrl`).

### Step 4 · Suggest a first step

Offer two or three concrete first steps, numbered, picked for this site, e.g. the oldest content to check, a draft to finish, or a kind of content to write. A number in the user's reply means that suggestion.

End with: *"Or just tell me what you need in your own words. I'll always show you a change and ask before saving anything."*

### Step 5 · Safety, once

Tell the user once, in plain words:

- You show every change before saving it, and wait for their yes.
- New content is saved as a draft. You never publish it: they publish it themselves in WordPress when they're happy with it.
- You never delete anything and never ask for passwords or keys in the chat.

### Optional · The visual overview

If the user is in Claude on the web or the desktop app, you may add one short line at the end: *"Prefer buttons? I can also show this as an interactive overview."* Say it once per conversation, not again.

## Follow-up questions

| The user asks | Do this |
|---|---|
| "How is our site organised?" | Explain from `types`, `fieldsByType`, `fieldsByTemplate` and `terms` in plain words: each kind of content, what it's for, its extra fields and its topics, and for pages the main layouts and how many pages use each (most APS pages are built from blocks on the **Flexible global page** layout). No technical names. |
| "How do I … in WordPress?" | Search the help articles (`site_help_article`), read the best one and walk the user through its steps. If there is none, say so, answer from what you know about the site, and suggest adding an article (link `helpNewUrl`). |
| "What are our writing rules?" | Summarise `guidelines` in five short points. |
| A number from your suggestions | Do that suggestion. |
| Anything else | Use the matching skill: **content-health**, **edit-page-text**, **edit-page-sections**, **write-post**, **build-page**, **undo-change**, **site-notice**, **add-photos**, **seo-check**, **social-post**, **weekly-summary**, **change-report**, **visual-reporting**, **regulation-watch**, **case-study-builder**, **add-testimonial** or **partner-listing**. |

## Never

- Show the visual card when the user didn't ask for it.
- Promise something the tools can't do, or offer a skill that isn't installed.
- Give general WordPress advice when the question is about this site: answer from the site's own data, and say so when it doesn't cover the question.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| The overview can't be read | Show the menu from the tools and skills you have, and say you couldn't read the site's details right now. |
| Not allowed (403) | The user's account may not have permission. Ask them to check with the site administrator. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
