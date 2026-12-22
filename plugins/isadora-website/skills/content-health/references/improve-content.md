# ✍️ Improve the text

Practical suggestions to make an existing page clearer, more complete and easier to find in Google, following the site's own writing rules.

## 1. Choose the pages

- A page the user named: that one.
- "Help me improve our content" with no page: ask one question: which kind of content matters most to them (e.g. blog posts or service pages), or suggest starting with the oldest or most important pages. Take up to 5, one at a time.
- If the user has a goal ("more enquiries", "easier to read", "better in Google"), put suggestions for that goal first.

## 2. Review one page

1. Read it with `site_content_get` and `purpose: "review"`. Follow `check.instructions`: they carry the site's writing rules, which come before general advice.
2. Look at:
   - **What's missing**: questions a reader would have that the page doesn't answer;
   - **Structure**: headings in order, short paragraphs, lists where they help, a clear next step at the end;
   - **Clarity and tone**: hard sentences, jargon, wording that sounds dated ("in recent years", "new");
   - **Google**: the title (up to about 60 characters, with the main topic), the short text under the title in Google (about 140–160 characters), link texts that say where they go, links to related pages on the same site (find them with `site_content_inventory`);
   - **Facts** only when they look visibly dated. The full check is **Check the facts**: offer it.
3. At most 10 suggestions, most valuable first. Each one needs the exact current text copied from the page and the new text, ready to use, in the same language and style.
4. Save with `site_content_save_report`, `kind: "review"`. Fix any suggestion it warns about, or drop it.

## 3. Show the result

Start with one line, e.g. *"This post reads well. 4 changes would make it clearer and easier to find in Google."*

Then a numbered list, each with **what**, **why** in a few words, and **Now / New**:

> **1. A clearer title** · When you can
> Shorter, and says the main topic first, so it shows fully in Google.
> **Now:** "Some thoughts on how offices can think about saving energy in 2024"
> **New:** "Energy-saving tips for small offices: what to do now"

Long new text (a new paragraph or section): show it in full so the user can read it before deciding.

Mention one or two things that are already good, so the user knows what to keep.

Without waiting to be asked, if you have `show_report`, call it before your chat answer to show the suggestions as a `suggestions` report (**visual-reporting** has the details), numbered as in the chat.

Then follow **Let the user decide** in `SKILL.md`. For bigger rewrites, recommend a draft copy first.

## Rules

- Never invent facts, numbers, client names, quotes, reviews or results. Where the text needs one, write a clear gap such as `[number from you]` and ask the user for it.
- Keep the site's voice and language. Don't rewrite things that already work.
- For a single page checked only for Google, the **seo-check** skill goes deeper.
