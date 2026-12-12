# Isadora plugins: rules for writing skills

Skills live at `plugins/isadora-website/skills/<skill-name>/SKILL.md`.

Skills for one client only live in that client's own plugin, e.g. `plugins/isadora-aps/skills/<skill-name>/SKILL.md`. A client plugin is installed next to **isadora-website** and uses its connector and skills. Client skills may name the client's own content and sources. **isadora-website** must stay general: don't put one client's names, figures or sources in it.

## Promise only what the tools can do

Before a skill tells Claude to do something on the site, check that a website tool can do it (see the tools in the website plugin's README). If the tools can't, say what the user can do in WordPress instead. For example, the tools never publish, upload photos or restore earlier versions directly.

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
- Add the new skill to the menu in **onboarding** (Step 3 and the follow-up table) and to both tables in `README.md`. A client skill goes in the **Made for your site** group of the menu and in that client's section of `README.md` and its own plugin README.

## Releasing

Raise `version` in the changed plugin's `.claude-plugin/plugin.json` with every change to that plugin.
