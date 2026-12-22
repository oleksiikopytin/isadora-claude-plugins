# Isadora website plugin for Claude

Work with any WordPress website that runs the Website Assistant plugin by chatting with Claude, in plain words. The skills are generic: they learn each site's own content types, layouts and fields from the site itself, so the same plugin is reused across client sites.

## Install

1. In Claude, open **Customize → Plugins**.
2. Click **Add → Add marketplace → Add from a repository**.
3. Enter this repository's address.
4. Install **isadora-website**.
5. Ask Claude: "Help me connect my website".

Claude will guide you step by step: your site address, your personal key, and adding the connector. You only do this once. Once connected, Claude gives you a short tour of your site and what you can ask.

## What you can ask

| Task | Try saying |
|---|---|
| See what's possible | "What can you do with my website?" |
| Interactive welcome card with buttons | "Show me the interactive overview" |
| Change text on a page | "Change our phone number on the Contacts page" |
| Change the sections of a page | "Add a questions block to the Careers page" |
| Update details everywhere | "We moved to a new office, update the address everywhere" |
| Write a post or news item | "Write a short post: we're closed from December 31 to January 2" |
| Add a testimonial, team member, vacancy, event or other entry | "Add this quote from Anna as a testimonial" |
| Find entries with missing details | "Which team members have no photo?" |
| Build a new page | "Make a landing page for our March event" |
| Undo a change | "Put back what was on the Contacts page yesterday" |
| Add a temporary notice | "Add a holiday notice to the home page" |
| Add photos | "Add this photo to the top of the About us page" |
| Check a page for Google | "Check the SEO of our Services page" |
| Social media posts | "Make a LinkedIn post from our latest article" |
| Weekly overview | "What happened on the site this week?" |
| Report of changes for a review | "List everything we changed this month, with sources" |
| See results as charts | "Show our link check as a chart" |
| Before-and-after screenshots | "Show me the Contacts page before and after, on desktop and mobile" |
| Find broken links | "Check the links on our blog posts" |
| Find content that needs attention | "Which pages haven't been updated in a long time?" |
| Check facts are still correct | "Is any information on our website outdated?" |
| Improve existing content | "Help me improve the content on our website" |

## Before using

An administrator should, in WordPress under **Settings → Website Assistant → Content freshness**:

- tick **Pages**, **Posts** and every custom content type Claude should read and check (e.g. services, products, locations). Without **Pages**, Claude can't read or change any page (text, sections, notices, photos, SEO);
- add the official sources that matter for the site's topic (e.g. government or regulator sites), used when checking facts.

The content checks (links, facts, content that needs attention, improving text) only work on the content types ticked there.

Charts and before-and-after screenshots need the newer website plugin (the `show_report` and `site_capture_prepare` tools). Screenshots are taken in your own browser with Claude in Chrome and kept on your website for 30 days; no outside service is used.

The skills work best with the newer website plugin on the server, which has text inside page sections, page layouts and their sections, send-for-review, the change log and earlier versions. Choosing modules from pictures, the page plan and the photo upload link need the version with `site_page_modules` and `site_media_upload_link`. Building pages on a layout and changing sections need the version with page templates (`templates` and `fieldsByTemplate` in the site overview). With an older one they still work, but text inside page sections has to be changed by hand in WordPress.

## Safe by default

- Claude shows every change before saving and waits for your yes.
- New posts and pages (and entries of other content types) are saved as drafts. Claude never publishes: you publish in WordPress when you're happy with it.
- Fixes from a content check go on the live page only after your yes, or into a draft copy, which can be sent to a reviewer first. Every change can be undone, and every change made with Claude is listed in the change report.
- Facts and figures are checked against an official source before they're changed.
- Claude never deletes pages, posts or photos.
- Claude never asks for passwords or keys in the chat.

## Skills

| Skill | What it does |
|---|---|
| connect-website | Connects Claude to your website |
| onboarding | Shows what you can ask, with examples, or an interactive welcome card |
| edit-page-text | Changes text on pages and posts, including text inside page sections |
| edit-page-sections | Adds, removes and moves sections and list items, changes buttons, photos and options in sections, and switches a page's layout, with a preview first |
| write-post | Writes posts and other article-like entries, filling the site's own extra fields, and saves them as drafts or sends them for review |
| add-entry | Adds and updates entries of the site's own content types (testimonials, team, vacancies, events, partners, locations…) by their fields and in the shape of existing entries, as drafts, and finds entries with missing details |
| build-page | Builds a new page or custom content entry on the site's own layouts and fields, from the user's content, from modules chosen by picture or from a similar page, checks the plan against the site's layout rules, and saves it as a draft or sends it for review |
| undo-change | Puts back earlier text or a whole earlier version, with a preview first |
| site-notice | Adds or removes temporary notices |
| add-photos | Places photos on pages and posts, gives you a link to upload new ones, and writes their descriptions |
| seo-check | Checks a page for search engines and suggests fixes |
| social-post | Turns website content into social media posts |
| weekly-summary | Gives a short overview of the site |
| visual-reporting | Shows results as a card with charts, before/after text and before-and-after screenshots of pages, on desktop and mobile, used by the other skills |
| change-report | Lists the changes made with Claude, with before/after, sources and who confirmed them, for a review or sign-off |
| content-health | Finds broken links, outdated facts and content that needs attention, and suggests improvements |

Some skills keep detailed steps in a `references/` folder next to their `SKILL.md` (for example, one file per check in **content-health**).

## For maintainers

- Each skill is a folder at `plugins/isadora-website/skills/<skill-name>/SKILL.md`.
- Keep skills generic: no client names, page names, layouts or field lists (see `CLAUDE.md`). Site-specific skills go in a separate plugin.
- Raise `version` in `plugins/isadora-website/.claude-plugin/plugin.json` with every change, so users get the update.
- Skills that need the website must start with the **Before you start** guard from `CLAUDE.md`, which sends the user to **connect-website** if the connector isn't available.
- Add every new skill to the menu in **onboarding** and to both tables in this README.
- Never put keys or other secrets in this repository.
