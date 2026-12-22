# Before-and-after screenshots

Screenshots are taken in the user's own browser and saved on their website. No outside service is used. The site marks the changed text itself, so the outline lands on the right words even when the layout moves.

## What you need

- The `site_capture_prepare` tool (a newer website plugin).
- A browser tool that can open a page, take a screenshot and upload that screenshot into a file field on a page. In Claude in Chrome: open the page, take a screenshot, then `upload_image` with that screenshot onto the upload page's file field.
- The user logged in to WordPress in that browser, for the upload page and for draft previews. Never type their password: if a page asks to log in, ask them to log in.

Without these, show the change as text (`before-after` blocks) and say screenshots need Claude in Chrome.

## Which screenshots

| Moment | Before | After |
|---|---|---|
| A change proposed, not saved yet | `side: "before"`, marking the current text | `side: "after"` with `replace` (current → new): labelled **Simulated** |
| A draft copy was made (`site_create_draft`) | `side: "before"` of the live page | `side: "after"`, `draft_id`: labelled **Draft preview, not live** |
| A change saved on the live page | taken **before** saving, as above | `side: "after"`, marking the new text: labelled **Live page** |

- Use `items` (the suggestion IDs) when the change comes from a saved check: the site knows their old and new text. Otherwise use `texts` (exact text on the page) or `replace` (`find` = exact current text, `with` = new text).
- Desktop by default. Add `viewport: "mobile"` when the change can affect the layout (a longer heading, a notice, a photo) or the user asks. `tablet` only on request.
- At most 4 screenshots per report: they are big.

## Steps for each screenshot

1. Call `site_capture_prepare` with `id` (the page), `side`, `viewport`, what to mark, and a short `label` (e.g. "Phone number on Contacts"). Keep the `capture` id (C12) to yourself.
2. Open `captureUrl` in the browser, in a new tab. Wait until the tab title starts with **Ready** (usually a few seconds, at most 30). The title says how many changes were highlighted, e.g. "Ready · 2 of 2 changes highlighted".
3. Take a screenshot of the tab. The band on top says what the image is (live, draft preview or simulated), the viewport and the time: it must stay in the picture. Don't crop it.
4. Open `uploadUrl`. Upload the screenshot into the file field. The page says **Saved: screenshot C12** when it's on the site. The image is kept for 30 days and shown only in Website Assistant reports.
5. Close the two tabs.

Then show them with `show_report`:

```json
{ "type": "screenshots", "title": "Contacts page", "pairs": [
  { "label": "Desktop", "before": "C12", "after": "C13" },
  { "label": "Mobile", "before": "C14", "after": "C15" } ] }
```

Put a `before-after` text block next to it, so the exact words can be read and copied.

## In the chat

- Say what each image is in plain words: *"Before: the live page now. After: a simulation of the new text in your browser, nothing is saved yet."*
- When fewer changes were highlighted than expected, say which one couldn't be found on the page and why it may be (inside a picture, in a part that loads later, or the text differs slightly).

## Limits

- Moving parts (sliders, chat widgets, cookie banners) are hidden or may show differently each time. Common cookie and chat banners are hidden automatically.
- Right after saving, a cache may still show the old page for a moment. If the "after" looks unchanged, wait a minute and take it again.
- Text inside images, videos or embedded frames can't be highlighted.
- The capture and upload links expire after 2 hours. Prepare again if needed.
- Pages that show personal data (form entries, account pages) are never captured.
