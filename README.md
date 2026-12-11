# Isadora plugins for Claude

Work with your WordPress website by chatting with Claude, in plain words.

## Install

1. In Claude, open **Customize → Plugins**.
2. Click **Add → Add marketplace → Add from a repository**.
3. Enter this repository's address.
4. Install **isadora-website**.
5. Ask Claude: "Help me connect my website".

Claude will guide you step by step: your site address, your personal key, and adding the connector. You only do this once.

## What you can ask

| Task | Try saying |
|---|---|
| See what's possible | "What can you do with my website?" |
| Change text on a page | "Change our phone number on the Contacts page" |
| Update details everywhere | "We moved to 12 Shevchenko Street, update the address everywhere" |
| Write a post or news item | "Write a short post: we're closed from December 31 to January 2" |
| Undo a change | "Put back what was on the Contacts page yesterday" |
| Add a temporary notice | "Add a holiday notice to the home page" |
| Add photos | "Add this photo to the top of the About us page" |
| Check a page for Google | "Check the SEO of our Services page" |
| Social media posts | "Make a Facebook and Instagram post from our latest article" |
| Weekly overview | "What happened on the site this week?" |

## Safe by default

- Claude shows every change before saving and waits for your yes.
- New posts are saved as drafts first. Nothing is published without your yes.
- Claude never deletes pages, posts or photos.
- Claude never asks for passwords or keys in the chat.

## Skills in this plugin

| Skill | What it does |
|---|---|
| connect-website | Connects Claude to your website |
| what-can-you-do | Shows what you can ask, with examples |
| edit-page-text | Changes text on pages and posts |
| write-post | Writes posts and saves them as drafts |
| undo-change | Restores an earlier version of a page or post |
| site-notice | Adds or removes temporary notices |
| add-photos | Adds photos and writes their descriptions |
| seo-check | Checks a page for search engines and suggests fixes |
| social-post | Turns website content into social media posts |
| weekly-summary | Gives a short overview of the site |

## For maintainers

- Each skill is a folder at `plugins/isadora-website/skills/<skill-name>/SKILL.md`.
- Raise `version` in `plugins/isadora-website/.claude-plugin/plugin.json` with every change, so users get the update.
- Skills that need the website must start with the **Before you start** guard from `CLAUDE.md`, which sends the user to **connect-website** if the connector isn't available.
- Never put keys or other secrets in this repository.
