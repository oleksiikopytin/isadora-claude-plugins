---
name: visual-reporting
description: Use to show website results visually instead of as plain text - charts of link checks and content health, before/after of a change, before/after screenshots of a page on desktop and mobile, a preview of how a page shows in Google, a timeline of changes. The other website skills hand their results to this skill rather than drawing charts themselves. Also when the user asks e.g. "show it as a chart", "can I see that?", "show me before and after", "take a screenshot of the page", "how does it look on mobile?", "make a visual report I can share".
---

# Show results visually

## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.

Then:

- This skill only shows things. It never changes the site. A change stays with the skill that makes it (**edit-page-text**, **content-health**, **regulation-watch**…), which shows the before and after and waits for the user's yes.
- Check which tools you have:
  - `show_report` draws the report card. Without it, the website plugin is older: show the report in the chat as in `references/markdown-fallback.md`.
  - `site_capture_prepare` prepares screenshots. Without it, there are no screenshots: say a newer website plugin is needed, and show the before and after as text.
  - `site_link_summary` gives link totals for the whole site.

## Style

- Reply in the user's language, warm and in plain words.
- The one-line answer always goes in the chat first, e.g. *"86 links on 10 Insights: 2 don't open, 4 have moved."* The card adds to it. It never replaces it.
- Labels say what things mean to the user: "Doesn't open", "Has moved", "Fix soon". Never HTTP codes, suggestion IDs (L1, F2), field names or tool names.
- Only numbers you got from a tool or from the user. Never round, guess or fill a gap to make a chart look complete. If something wasn't checked, say so in a note block.
- Colours carry meaning, through each row's `tone`: `bad` (red) for what's broken or wrong, `warn` (amber) for what needs a look, `muted` or `light` (grey) for what is fine or neutral, `ok` (green) for what is confirmed and live. Use one meaning per colour in the whole report.

## Where to show it

| The user… | Show it |
|---|---|
| is in Claude on the web or the desktop app | the report card: call `show_report` |
| is in Claude Code or the mobile app, or says they see no card | the same report in markdown: `references/markdown-fallback.md` |
| wants to share it (a manager, a client, an email) | the card first, then offer a page or document they can share (a Claude artifact or doc), or the markdown version as plain text to paste |

The other skills call `show_report` as part of their answer, without waiting for the user to ask for a chart. When the user asked a question ("which links are broken?"), the card comes with the answer.

The `show_report` result says how to answer. Don't repeat the card in the chat: give the one-line answer and the next step.

## Build the report

Read `references/report-spec.md` and use the recipe for the kind of result:

| Result | Kind | Blocks |
|---|---|---|
| Link check (**content-health**) | `link-check` | KPI tiles, a donut by status, links now going to another company, links that don't open, pages ranked by problems, buttons |
| Content that needs attention | `content-overview` | KPI tiles, a bar per kind of content, waiting suggestions by priority |
| Facts, text improvements, payroll figures | `suggestions` | KPI tiles by priority, a before/after card per suggestion with its source, buttons |
| Check a page for Google (**seo-check**) | `seo-scorecard` | a checklist, a Google preview now and suggested |
| One change, proposed or saved | `change` | before/after cards, screenshots when there are any |
| Changes made with Claude (**change-report**) | `change-log` | KPI tiles, a timeline, a table |
| Weekly summary | `weekly` | KPI tiles, bars |

For the whole site's links, call `site_link_summary` first. It adds up every saved check, so you don't need to re-check every page. Say how many pages were checked out of how many there are.

## Buttons

`actions` are buttons under the card. Each sends its `message` to the chat for the user, e.g. *"Fix the 4 moved links"* or *"Check the links on the next 10 Insights"*. Write the message the way the user would say it. A button never saves anything: the owning skill shows the change and waits for the yes, as always.

## Before-and-after screenshots

Read `references/screenshots.md` before taking any. In short:

- They need `site_capture_prepare` and a browser tool that can take a screenshot and upload a file into a page, such as Claude in Chrome. Without one, show the change as text and say screenshots need Claude in Chrome.
- Ask once before opening the browser: *"I can add before-and-after screenshots of the page, desktop and mobile. I'll open it in your browser, it takes about a minute. Want that?"*
- Take the **before** screenshot before the change is saved. It can't be taken afterwards.

## Honest pictures

Every image says what it shows, and you must say the same in the chat:

| Label on the image | Means |
|---|---|
| **Live page** | what visitors see now |
| **Draft preview, not live** | a real draft copy, not published |
| **Simulated** | the proposed text shown in the browser only, nothing saved |

- Never call a simulated or draft image "the live page". Never show a simulated image as the only "after" without saying it's a simulation and what would make it real (saving the change).
- A Google preview is a simulation of how Google may show the page. The card labels it so: say the same.
- A design idea (drawn by you, from Figma, or any picture not taken from the site) is never shown as a screenshot. Call it a design idea, not the real page.

## Never

- Change, save or publish anything in this skill.
- Put numbers in a chart that you didn't get from a tool or from the user.
- Show suggestion IDs, HTTP codes, field names or tool names to the user.
- Show a simulated image or a design idea as the real page.
- Ask for passwords or keys in the chat, or type the user's WordPress password into the browser. If a page asks to log in, the user logs in themselves.

## If something goes wrong

| Problem | What to do |
|---|---|
| No card appears | Show the same report in markdown (`references/markdown-fallback.md`). |
| No `show_report` tool | The website plugin is older. Use markdown, and say a newer plugin adds the visual report. |
| `show_report` leaves a part out (`warnings`) | Fix that part and show the report again, or mention what's missing in one line. |
| No screenshot tools | Say screenshots need Claude in Chrome and a newer website plugin. Show the before and after as text. |
| The capture page isn't ready after 30 seconds, or highlights fewer changes than expected | Take the screenshot anyway. Say which change couldn't be highlighted: it may be inside a picture or a part of the page that loads later. |
| The upload page asks to log in | Ask the user to log in to WordPress in that browser themselves, then open the upload page again. |
| The upload says "Not saved" | Try once more. If it fails again, go on without screenshots and say so. |
| Not allowed (403) | The user's account may not have permission for this page. Ask them to check with the site administrator. |
| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |
