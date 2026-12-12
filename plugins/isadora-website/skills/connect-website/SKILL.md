---
name: connect-website
description: Use when the user wants to connect Claude to their WordPress website, set up the website connector, or get started with their website, e.g. "help me connect my website", "set up my site".
---

# Connect to your website

## Style

- Reply in the user's language, warm and in plain words.
- Give one short step at a time, ask one question and wait. Skip finished steps.
- Start each setup step with a progress line, e.g. **🌐 Step 1 of 4 · Your site address**.
- Bold the names of things to click. Never ask for a password or key in the chat.

## Before the steps

- If website connector tools are available (a connector named like *<Site> MCP*, e.g. with site_overview or start_web), check with a read-only request. If it works, say **✅ Connected** and continue with the **onboarding** skill.
- If the connector exists but is off, ask the user to turn it on under **+ > Connectors**.
- Otherwise, follow the four steps.

## Step 1 of 4 · Your site address 🌐

Ask for the address of their WordPress site, e.g. `example.com` or `https://example.com`.

From the answer, work out:

- **Host**: remove `http://` or `https://`, any path, query or trailing slash, and lowercase it. Keep `www.` if the user gave it. Example: `https://Isadoradev26.wpenginepowered.com/wp-admin/` → `isadoradev26.wpenginepowered.com`.
- **Site name**: the first part of the host (skip a leading `www.`), with its first letter capitalised. Example: `isadoradev26.wpenginepowered.com` → `Isadoradev26`.

If the address is unclear or does not look like a domain, ask again. Briefly repeat the host back so the user can confirm it.

## Step 2 of 4 · Create your key 🔑

Ask the user to log in to that site's WordPress, open **Connect to Claude** in the menu, click **Create my key**, then **Copy**.

## Step 3 of 4 · Add the connector 🔌

Build the connector link from this template, replacing `{SITE_NAME}` and `{HOST}`:

```
https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName={SITE_NAME}%20MCP&connectorUrl=https%3A%2F%2F{HOST}%2Fwp-json%2Fmcp%2Fwebsite-assistant
```

- `{HOST}` goes in as is (letters, digits, dots and hyphens need no encoding). If the site name contains spaces, write them as `%20`.
- Example for `isadoradev26.wpenginepowered.com`:

```
https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Isadoradev26%20MCP&connectorUrl=https%3A%2F%2Fisadoradev26.wpenginepowered.com%2Fwp-json%2Fmcp%2Fwebsite-assistant
```

- Show the full, finished link in a code block, so the user can copy it with one click. Do not shorten it.
- Tell the user to paste it into the browser's address bar and press Enter.

Then ask them to choose **API key**, paste the key into that field only, keep **Authorization (no prefix)** and click **Add**.

## Step 4 of 4 · Check the connection ✅

Check with a read-only request. Do not say it is connected until a tool call succeeds. Once it works, continue with the **onboarding** skill to show the user what they can do.

## If something goes wrong 🛠️

Ask for the error message without credentials.

| Error | What to do |
|---|---|
| 401 | Create a new key. |
| 403 | The site administrator should check permissions and the firewall. |
| 404 or the connector can't be reached | Check the site address from step 1 and that the plugin providing **Connect to Claude** is active on that site. |
