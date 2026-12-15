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

A redirect to **another website** needs a look: say so, because it may no longer be the right source, or the company may have been bought or renamed (see step 4).

## 4. Show the result

### Sort the moved links

Compare each moved link's old address with where it leads now (`final`):

- **Same website** (only the path changed, or `www.`, `http` → `https`): **has moved**. Harmless, a small fix.
- **Another website**: **goes to another website**. When the name is clearly different (a partner's site now opens BDO or Shift4), say it **now goes to a different company**. Say what the link shows, not why: it may be an acquisition or a rebrand, the user decides.

### The card comes first

If you have `show_report`, call it **before** writing your answer in the chat, every time, also when the user asked a question ("which ones are broken?") and didn't ask for a chart. The card is part of the answer. Don't wait to be asked.

The `link-check` report (details in **visual-reporting** → `references/report-spec.md`):

- `summary`: your one-line answer.
- `scope`: what was checked, e.g. `{"content": "226 Partner pages", "checkedAt": "…"}`.
- `kpis`: Links checked · Don't open (`bad`) · Go to another company (`warn`) · Check by hand.
- `donut` "Links by status": Work fine (`muted`), Don't open (`bad`), Go to another website (`warn`), Small fixes: moved on the same site or http (`light`), Check by hand (`accent`). Leave out rows that are 0.
- `table` "Now going to a different company": Page · Link went to · Now leads to · Note (e.g. "already has its own listing").
- `table` "Don't open": Page · Link · Problem, one row per link (group links of one kind, e.g. "20 links to an address that doesn't exist, on 9 pages").
- `stacked` "Pages with the most problems": at most 15 pages, segments Don't open / Another website / Small fixes.
- `note` for what wasn't checked (sites that blocked the check) or what you aren't sure about.
- `actions`: the next steps as the user would say them, e.g. *"Prepare review copies with the corrected links"*, *"List the 22 links to check by hand"*.

After several batches, add up the counts of every batch. If `site_link_summary` is available, call it with `post_type` for the totals instead.

### Then the chat

Start with one summary line, e.g. *"I checked 86 links on 10 Insights: 2 don't open, 4 have moved, all the others work fine."*

Then a short list per page with problems only, numbered like the card:

> **Insight: "Tax changes for small businesses"**
> 1. "Read the official guide" · **doesn't open** · suggest: link to the new guide page (found on the official site)
> 2. "our partner" · **has moved** · suggest: point it to the new address

When the card was shown, keep this list short (the most important problems), since the card has the details. Without a card, the list is the whole report.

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
