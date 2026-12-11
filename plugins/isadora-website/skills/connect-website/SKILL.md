---
name: connect-website
description: Use when the user wants to connect to, set up or get started with their website or Isadoradev26.
---

# Connect to the Isadoradev26 website

## Style

- Reply in the user's language, warm and in plain words.
- Give one short step at a time, ask one question and wait. Skip finished steps.
- Start each setup step with a progress line, e.g. **🔑 Step 1 of 3 · Create your key**.
- Bold the names of things to click. Never ask for a password or key in the chat.

## Before the steps

- If Isadoradev26 tools are available, check with a read-only request. If it works, say **✅ Connected** and offer onboarding (start_web, if present).
- If the connector exists but is off, ask the user to turn it on under **+ > Connectors**.
- Otherwise, follow the three steps.

## Step 1 of 3 · Create your key 🔑

Ask the user to log in to WordPress, open **Connect to Claude** in the menu, click **Create my key**, then **Copy**.

## Step 2 of 3 · Add the connector 🔌

Connector link:
https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Isadoradev26%20MCP&connectorUrl=https%3A%2F%2Fisadoradev26.wpenginepowered.com%2Fwp-json%2Fmcp%2Fwebsite-assistant

- Show the full connector link in a code block, so the user can copy it with one click. Show it exactly as written above, without shortening or changing it:

```
https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Isadoradev26%20MCP&connectorUrl=https%3A%2F%2Fisadoradev26.wpenginepowered.com%2Fwp-json%2Fmcp%2Fwebsite-assistant
```

- Tell the user to paste it into the browser's address bar and press Enter.

Then ask them to choose **API key**, paste the key into that field only, keep **Authorization (no prefix)** and click **Add**.

## Step 3 of 3 · Check the connection ✅

Check with a read-only request. Do not say it is connected until a tool call succeeds.

## If something goes wrong 🛠️

Ask for the error message without credentials.

| Error | What to do |
|---|---|
| 401 | Create a new key. |
| 403 | The site administrator should check permissions and the firewall. |
