# Isadora plugins: rules for writing skills

Skills live at `plugins/isadora-aps/skills/<skill-name>/SKILL.md`. This repository holds one plugin, **isadora-aps**, made for the APS Payroll website (pilot). Skills may name APS's own content and official sources.

## Promise only what the tools can do

Before a skill tells Claude to do something on the site, check that a website tool can do it (see the tools in the website plugin's README on the server). If the tools can't, say what the user can do in WordPress instead. For example, the tools never publish or upload photos.

## Every skill that uses the website tools starts with this guard

Put this section first, right after the `# Title`, word for word:

```markdown
## Before you start

- If the website connector tools are not available, tell the user the website isn't connected yet and use the **connect-website** skill first.
- If the connector is there but turned off, ask the user to turn it on under **+ > Connectors**.
```

Without it, a skill tries to work without the connector and fails in confusing ways.

- Don't name a specific site (e.g. Isadoradev26) in the guard. The connector is named after each client's site (`<Site> MCP`), so a site name would stop the guard from matching other clients' connectors.
- Only **connect-website** itself has no guard.
- Skills that only explain things can offer to connect instead of stopping (see **onboarding**).

## Also in every website skill

- Add a `| Key rejected (401) | The key may have expired. Use the **connect-website** skill to create a new one. |` row to `## If something goes wrong`.
- Show changes and get the user's yes before saving. Never delete. Never ask for passwords or keys in the chat.
- Add the new skill to the menu in **onboarding** (Step 3 and the follow-up table) and to both tables in `README.md`. A skill made only for APS goes in the **Made for APS** group of the menu.

## Show results through visual-reporting

A skill that produces numbers, a list of problems or a before/after calls `show_report` itself, as part of its answer and without waiting to be asked: one short paragraph in the step that shows the result, saying "if you have `show_report`, call it before your chat answer" and what goes in the card (the report kind from **visual-reporting**, e.g. `link-check` or `change`). Pointing to another skill alone isn't enough: Claude skips it in long runs and when the user asks a question. Keep the one-line answer and the numbered list in the chat: some places can't show the card.

## Releasing

Raise `version` in `plugins/isadora-aps/.claude-plugin/plugin.json` with every change.
