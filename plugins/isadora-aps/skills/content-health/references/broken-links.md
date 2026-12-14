# 🔗 Broken links

Finds links on the site that don't open, have moved, or use an old insecure address. The website checks the links itself, so this is quick and reliable.

## 1. Choose the pages

- A page the user named: find it with `site_content_inventory` (`search`) and use its `id`.
- Otherwise: `site_check_links` with `post_type` and `limit` (up to 10) checks the pages that haven't been updated for the longest time. Or list pages with `site_content_inventory` first and pass up to 10 `ids`.
- Before a run, say: *"Checking the links on 10 Insights, this can take up to a minute."*

## 2. Run the check

Call `site_check_links`. It saves what it finds for each page, with an ID per problem (L1, L2…) and, where it can, the new address. If time runs out, it says so: show what was done and offer to continue.

## 3. Plain words for each problem

| Status | Say | Usual fix |
|---|---|---|
| `broken` | **Doesn't open**: the page it points to is gone or the site is down | Find the new address, or remove the link and keep the words |
| `redirect` | **Has moved**: it still works but goes through a different address | Point it straight to the new address (suggested) |
| `insecure` | **Old, less secure address** (starts with http) | Use the secure address (https) |
| `unverified` | **Couldn't check automatically**: the other site blocks checks | Ask the user to open it and tell you if it works |

A redirect to **another website** needs a look: say so, because it may no longer be the right source.

## 4. Show the result

Start with one summary line, e.g. *"I checked 86 links on 10 Insights: 2 don't open, 4 have moved, all the others work fine."*

Then a short list per page with problems only:

> **Insight: "Tax changes for small businesses"**
> 1. "Read the official guide" · **doesn't open** · suggest: link to the new guide page (found on the official site)
> 2. "our partner" · **has moved** · suggest: point it to the new address

Then show it as a `link-check` report with **visual-reporting**: the totals, a chart of links by status, the pages with problems and the numbered list of what to fix, with buttons for the next steps. Without a card, the list above is the report.

For the whole site ("how are our links overall?"), use `site_link_summary`, which adds up every saved check, instead of checking every page again. Say how many pages were checked out of how many there are, and offer to check the rest 10 at a time.

If everything works, say so in one cheerful line and suggest another check.

## 5. Fix broken links

Before applying any link fix, read the page with `site_content_get`. Applying a change needs the page's current `version` (passed as `expected_modified`), and the link check alone doesn't give it.

A broken link has no automatic new address. For each one:

1. Search the web for where the same content lives now (same site first). Only suggest an address you actually found.
2. If you can't find it, offer to remove the link and keep the words, or to link to a related page on the user's own site.
3. Show the exact change (link text and new address) and wait for a yes. Apply it with `site_update_post` using `changes`, since it has no ready suggestion.

Moved and http links already have a suggestion: apply them by their IDs, as in **Let the user decide** in `SKILL.md`.

## 6. Going further (optional)

Offer once: *"Some links still work but may point to old information, like a report from 2021. Want me to look at those too?"* If yes, read the page with `site_content_get` (`purpose: "links"`) and follow its instructions: judge working links whose address or title shows an old year, an old law or report, or an archived page. Save what you find as a facts check, with the source you found.
