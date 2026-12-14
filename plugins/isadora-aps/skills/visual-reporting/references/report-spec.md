# The report for `show_report`

A report is data only. The card picks colours, sizes and layout. Send:

```json
{
  "kind": "link-check",
  "title": "Links on 10 Insights",
  "summary": "86 links checked: 2 don't open, 4 have moved, the rest work fine.",
  "scope": { "content": "10 Insights, oldest first", "checkedAt": "2026-12-14T10:20:00Z", "source": "Website link check" },
  "blocks": [ … ],
  "actions": [ { "label": "Fix the 4 moved links", "message": "Fix the 4 moved links" } ]
}
```

- `title`: what the report is about, in a few words.
- `summary`: the one-line answer, the same one you write in the chat.
- `scope`: what was looked at, when, and where the numbers come from. Readers check a chart against it.
- Up to 20 blocks, each with an optional `title`. Up to 6 buttons.
- Plain text only. Any HTML is removed. A link change reads best as words: `"the official guide → irs.gov/pub15"`.

## Blocks

| Block | Fields | Use for |
|---|---|---|
| `kpis` | `items: [{label, value, tone?, note?}]` | 2–4 headline numbers |
| `donut` | `rows: [{label, value, tone?}]`, `unit?` | parts of one whole, at most 5 rows |
| `bars` | `rows: [{label, value, tone?, note?}]`, `unit?` | one number across items, sorted biggest first |
| `stacked` | `segments: [{key, label, tone?}]`, `rows: [{label, url?, values: {key: number}}]` | items ranked by several kinds of problem |
| `table` | `columns: [..]`, `rows: [[..], ..]` | details to look up |
| `before-after` | `page?`, `where?`, `url?`, `before`, `after`, `state`, `source?`, `note?` | one change; `state`: `proposed`, `applied`, `draft` or `simulated` |
| `screenshots` | `pairs: [{label?, before?: "C1", after?: "C2"}]` | screenshots from `site_capture_prepare` (`references/screenshots.md`) |
| `checklist` | `rows: [{label, status, note?}]` | pass/fail checks; `status`: `pass`, `fail`, `warn` or `na` |
| `search-preview` | `url`, `now: {title, description}`, `suggested?: {title, description}` | how a page may show in Google; the card counts characters against 60 and 155 |
| `timeline` | `rows: [{date, label, detail?, tone?, url?}]` | dated events, newest first |
| `note` | `text`, `tone?` | what wasn't checked, or a caveat |

Tones: `bad` red, `warn` amber, `ok` green, `muted` grey, `light` light grey, `accent` the brand colour.

## Recipes

### `link-check`, from `site_check_links`

Add up `counts` over all `posts` of the result. `ok`, `redirect`, `insecure`, `broken`, `unverified`: leave out `skipped`, and any status that is 0.

| Status | Label | Tone |
|---|---|---|
| `ok` | Work fine | `muted` |
| `redirect` | Have moved | `warn` |
| `insecure` | Old address (http) | `warn` |
| `broken` | Don't open | `bad` |
| `unverified` | Check by hand | `light` |

```json
{
  "kind": "link-check",
  "title": "Links on 10 Insights",
  "summary": "86 links checked: 2 don't open, 4 have moved, the rest work fine.",
  "scope": { "content": "10 Insights, oldest first", "checkedAt": "2026-12-14T10:20:00Z" },
  "blocks": [
    { "type": "kpis", "items": [
      { "label": "Links checked", "value": 86 },
      { "label": "Need a fix", "value": 6, "tone": "bad" },
      { "label": "Check by hand", "value": 2, "tone": "warn" } ] },
    { "type": "donut", "title": "Links by status", "unit": "links", "rows": [
      { "label": "Work fine", "value": 78, "tone": "muted" },
      { "label": "Have moved", "value": 4, "tone": "warn" },
      { "label": "Don't open", "value": 2, "tone": "bad" },
      { "label": "Check by hand", "value": 2, "tone": "light" } ] },
    { "type": "stacked", "title": "Pages with problems",
      "segments": [ { "key": "broken", "label": "Don't open", "tone": "bad" }, { "key": "redirect", "label": "Have moved", "tone": "warn" }, { "key": "insecure", "label": "Old address", "tone": "light" } ],
      "rows": [ { "label": "Tax changes for small businesses", "url": "https://…", "values": { "broken": 1, "redirect": 2 } } ] },
    { "type": "table", "title": "What to fix",
      "columns": [ "#", "Page", "Link", "Problem", "Suggestion" ],
      "rows": [
        [ 1, "Tax changes for small businesses", "Read the official guide", "Doesn't open", "Link to the new guide page" ],
        [ 2, "Tax changes for small businesses", "our partner", "Has moved", "Point it to the new address" ] ] }
  ],
  "actions": [
    { "label": "Fix the 4 moved links", "message": "Fix the 4 moved links" },
    { "label": "Find new addresses for the 2 that don't open", "message": "Find new addresses for the links that don't open" }
  ]
}
```

"Need a fix" counts broken, moved and http links. Rank the pages by broken links first, then moved. Only pages with problems go in `stacked`.

**The whole site** (`site_link_summary`): KPI tiles from `total`, the donut from `total.counts`, `bars` from `byType` (pages checked of published, as `note`), `stacked` from `topPages`. If there are 3 or more `runs`, add `bars` titled "Links needing a fix, by check" with one row per run (date as label). If `total.partialPages` is above 0, add a note: *"N pages were checked before totals were kept: their working links aren't counted."*

### `content-overview`, from `site_overview` → `freshness`

- `kpis`: published, not updated for `staleMonths`+ months, suggestions waiting.
- `stacked`, one row per kind of content: segments `fresh` (Up to date, `muted`), `stale` (Not updated for N+ months, `warn`), `excluded` (Left out, `light`). Fresh = published − stale − excluded.
- `bars` titled "Waiting suggestions": one row per priority, Fix soon (`bad`), When you can (`warn`), Nice to have (`muted`).
- A note: *"Being old doesn't mean being wrong. These are the best places to look first."*

### `suggestions` (facts, text improvements, payroll figures)

- `kpis`: suggestions by priority (Fix soon, When you can, Nice to have).
- One `before-after` per suggestion, numbered in its title like the chat ("1. Small business tax limit"), `state: "proposed"`, `source` set for facts and figures, `where` set for text inside a page section ("Hero › Description").
- Buttons for the choices of the owning skill, e.g. *"Fix 1 and 2 on the live pages"*, *"Send all for review"*.

### `seo-scorecard`, from **seo-check**

- `checklist`: the eight checks of **seo-check**, `pass`, `fail` or `warn`, with a short note for each that isn't a pass.
- `search-preview`: `now` from `seo.shownTitle` and `seo.shownDescription`, `suggested` from your suggestion. `url`: the page address, shortened like Google ("apspayroll.com › payroll").

### `change`, one change proposed or saved

- One `before-after` per place changed, with `state` (`proposed` before the yes, `applied` after saving, `draft` for a draft copy).
- A `screenshots` block when you took them, before/after pairs, desktop first.

### `change-log`, from `site_change_log`

- `kpis`: changes, live, waiting for review, undone.
- `timeline`: one row per change, newest first: `label` "Page: what changed", `detail` "Confirmed by …, source …", `tone` `ok` for live, `warn` for waiting for review, `muted` for undone, `url` to the page.
- `table`: Date, Page, Before → after, Source, Status, Confirmed by, as in **change-report**.

### `weekly`, from **weekly-summary**

- `kpis`: published, changed, drafts waiting, notices ending soon.
- `bars` only when it helps, e.g. changes per kind of content.
