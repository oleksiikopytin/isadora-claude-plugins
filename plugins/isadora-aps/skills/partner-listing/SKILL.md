---
name: partner-listing
description: Use when the user wants to add, update or check a partner or integration on the APS website (the Partners & Integrations directory), e.g. "add an integration with QuickBooks Online", "we now have a 360 integration with Empower", "update the description of United Bank", "change the link to Nivelo's sign-up page", "which partners have no logo or no category?", "move ADP Retirement to the 401(k) category". Saves new listings as drafts and changes existing ones only after a preview. For broken links across many listings, use **content-health**.
---

# Add or update a partner listing

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.

Then call `site_overview` once, if it wasn't called in this conversation. From it, note:

- the **Partners & Integrations** content type (`partner`) and its fields (`fieldsByType["partner"]`);
- its topics in `terms`: **integration-type** (Import, Export, Automated Export, 180 Integration, 360 Integration), **service-type** (the directory's categories, e.g. Financial Services, 401(k) and Retirement Plans, Timekeeping and Attendance, CPA Firms, Point of Sale (POS)) and **industry**;
- whether Partners can be read (`freshness.types` has `partner`). If not, you can still add a new listing, but you can't check for duplicates or change existing ones. Say so in one line, and suggest an administrator ticks **Partners** in **Settings → Website Assistant → Content freshness**.

## Style

- Reply in the user's language, warm and in plain words. Write the listing in US English, in the directory's tone: short, factual, about what the partner does and how it connects to APS.
- Say "partner", "integration", "listing", "logo", "category", "link", "draft". Never say post type, field, taxonomy, term, clone, attachment or tool names.
- Keep messages short. Ask one question at a time, and only for what is missing.

## What a listing has

Every listing on APS follows the same shape. Always check it against two listings of the same kind with `site_content_get`, since the site may change:

| Part | Where it goes |
|---|---|
| Name | the title, e.g. "Colorado SecureSavings (Vestwell)" |
| Logo | the main photo (`featured_image`) |
| Top banner | `hero_` → `hero_text`: `color` (one of the `choices`, usually `blue`), `title` (the name), `description` (one sentence about the partner), `button` (optional) |
| Main text | one short paragraph about the partner, then **How it works** with the integration's standard wording (below) |
| Partner's website | `external_link` (a link: `url`, `title`, `target`) |
| Categories | `service-type`, one or more; `industry` only when the partner serves given industries |
| Kind of integration | `integration-type`; none for a partner that offers a service without a data connection (e.g. payroll funding) |

The **How it works** wording is the same for every listing of one kind, with the partner's name in it. Copy it from a listing of the same kind, word for word, e.g.:

- **360 Integration**: "APS offers a 360 integration with {Name}: Our 360 integration syncs incoming data on election changes into APS and outgoing data into {Name} post payroll."
- **180 Integration**: "APS offers a 180 integration with {Name}: Our 180 integration provides an automatic feed of elections post payroll processing to {Name}."
- **Export**: "Our export option allows users to manually generate a … file and upload it to {Name}." (the kind of file, e.g. positive pay, depends on the partner: ask)
- **Import**: "Our import option allows users to manually generate a … file in {Name} and upload it to APS."
- **Automated Export**: "Our automated export option will automatically pull a file from APS and import it into {Name} each pay period." Often offered together with a 360 integration: then both sentences.

## Step 1 · Understand the request

Work out from the user's message, and ask only for what is missing:

1. **New listing or a change** to an existing one.
2. **The partner**: its exact name, what it does (one or two sentences), and its website.
3. **The kind of integration**: Import, Export, Automated Export, 180 or 360, or none. **Never guess the kind of integration** or what data it syncs: it is a promise to customers. If the user isn't sure, ask them to confirm with the integrations team, and save the draft with a gap `[integration type to confirm]` and a `review_note`.
4. **Categories**: the directory categories it belongs in (pick from the existing `service-type` topics), and industries if it serves only some.
5. **Logo**: its name on the site.

## Step 2 · Check what's already on the site

1. **Duplicates**: if Partners can be read, run `site_content_inventory` with `post_type: "partner"` and `search` for the partner's name, its parent company and a short form of it (e.g. "Valic" and "AIG Retirement"). If one exists, show it and ask: update that one (Step 6), or add a new one?
2. **A model listing**: find a published listing of the same kind of integration and a similar category, and read it with `site_content_get`. Follow its text length, its top banner and its **How it works** wording.
3. **Logo**: `site_find_media` with the partner's name. If there is none, ask the user to upload it in WordPress (**Media → Add New**) and tell you its name, or save without a logo and say the listing shouldn't be published without one.
4. **Partner's website**: use the address the user gave, or the partner's official site. Never invent an address. If you open the site to check the description, use only what it says, and never copy its marketing text word for word.

## Step 3 · Write the listing in the chat

Show it as it will be saved:

> **Name:** Empower
> **Kind:** 360 Integration · **Categories:** Financial Services, 401(k) and Retirement Plans
> **Top banner:** Empower — "Empower provides retirement plans and financial tools for employers and their employees."
> **Text:** Empower helps … *(one short paragraph)*
> **How it works:** APS offers a 360 integration with Empower: Our 360 integration syncs incoming data on election changes into APS and outgoing data into Empower post payroll.
> **Website:** empower.com · **Logo:** empower-logo.png
>
> Shall I save this as a draft on the site?

## Step 4 · Save as a draft

- Save with `site_create_draft`, never published. Build the listing from its parts rather than copying another partner, so no other partner's logo, link or categories are carried over:
  - `post_type: "partner"`, `title`, `content`: the paragraph and the **How it works** part, as HTML like the model listing (`<strong>How it works</strong>` and a list);
  - `featured_image`: the logo's number from `site_find_media`;
  - `terms`: `service-type`, `integration-type` (when there is one) and `industry` (when given), existing topics only;
  - `fields`: `hero_` as `{"hero_text": {"color": "blue", "title": "…", "description": "…"}}` (the shape `fieldsByType["partner"]` shows), and `external_link` as `{"url": "…", "title": "…", "target": "_blank"}`;
  - `status: "pending"` and a `review_note` when the integration details still need confirming, or someone approves listings.
- Read every warning the tool returns and fix what it names.
- If Partners can be read, read the draft back with `site_content_get` and check the name, the **How it works** wording and the link.

Reply with the **Preview** and **Edit** links, and say it isn't visible in the directory yet. List what's left: the logo if missing, gaps such as `[integration type to confirm]`, and publishing (open the edit link, check, click **Publish**).

## Step 5 · Check the directory (on request)

For "which partners have no logo, no category or no website?" and similar questions:

1. Go through the listings with `site_content_inventory` (`post_type: "partner"`, `limit` up to 100, `page` by page) and read the ones you need with `site_content_get`.
2. Report a short numbered list per problem: no logo (`featuredImage` empty), no category, no kind of integration where the text says there is one, a **How it works** text that names another partner (a copy left unchanged), no website link.

Without waiting to be asked, if you have `show_report`, call it before your chat answer: KPI tiles with the count per problem and a table of the listings (**visual-reporting**, kind `content-overview`). For broken or moved partner links, use **content-health**.

## Step 6 · Update an existing listing

For a new description, kind of integration, category, website link or name:

1. Read it with `site_content_get`.
2. Prepare the change:
   - text in the main text or the top banner: `replacements` (exact text from `content` or `sectionTexts`, `field: "any"` for the banner);
   - website link: `changes.fields` → `external_link`, the complete new link;
   - categories and kind of integration: `changes.terms`, the complete new list for each. When the kind of integration changes, change the **How it works** wording to match in the same change;
   - a new name: the title, the banner's title and every mention in the text, together.
3. Show the change before and after, and ask for a yes. The listing is live: say the change shows right away.
4. Save with `site_update_post`: the first call is a preview; save with the token and `expected_modified` after the yes. Then read it again to check.

The tools can't change the logo of an existing listing. Give the new logo's name and say where to set it in WordPress (**Featured image** in the listing's editor).

Without waiting to be asked, if you have `show_report`, call it before your chat answer to show the change as a `change` report (state "proposed" before the yes, "applied" after), one `before-after` per change (**visual-reporting** has the details).

## Never

- Guess or overstate an integration: its kind, what data it syncs, or that it exists at all.
- Invent a partner's description, figures, prices or website address.
- Publish, or remove a listing from the directory. If a partnership ended, give the edit link and say: open it and switch it to **Draft**, or ask the site administrator.
- Delete listings, logos or other files.
- Ask for passwords or keys in the chat.

## If something goes wrong

| Problem | What to do |
|---|---|
| Partner already listed | Show the listing and offer to update it instead (Step 6). |
| Logo not on the site | Ask the user to upload it in WordPress (**Media → Add New**) and tell you its name, or save without it and say it shouldn't be published without one. |
| Category doesn't exist | Use the closest existing one and tell the user. A new category is created only if they ask for it. |
| Top banner or website link not saved ("Unknown field" or a field warning) | Save the rest, and tell the user which part to fill in WordPress, with the text to paste. |
| Partners can't be read | You can add new listings, but not check for duplicates or change existing ones. Suggest an administrator ticks **Partners** under Content freshness. |
| Not allowed (403) | The user's account may not have permission. Ask them to check with the site administrator. The listing is still in the chat to copy. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
| Saving fails | Say the listing wasn't saved, nothing changed on the site, and offer to try again. |
