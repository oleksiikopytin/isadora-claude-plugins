# Visual onboarding (optional)

Use this only when the user asked for it: the visual or interactive overview, the welcome card, a tour with buttons, "start_web", or **Start Website Assistant** from the **+** menu.

## Show the card

1. Call `start_web`. Pass `has_content_tools: true` only if another connected server also has tools that read or change this website's existing content.
2. It shows an interactive card with three tabs and returns the same site details as `site_overview`:
   - **Getting started**: connection status, what the assistant can do, clickable suggested questions;
   - **Content health**: an overview of the content, buttons to check links, verify facts, find content not updated for a long time, improve the text, and suggestions from earlier checks with **Fix** and **Skip** buttons;
   - **Documentation**: the site's help articles.
3. Don't repeat the card in the chat. Greet the user in one or two sentences, in their language, and say they can click a question, a button or a help article, or just type.

## When no card appears

Some places (for example Claude Code or the mobile app) can't show the card. If the tool result says so, or the user says they see nothing, don't apologise at length: go straight to the **Conversation onboarding** in `SKILL.md`, using the data `start_web` returned.

## Messages that come from the card

Clicking in the card sends a message into the chat for the user. These messages are written for you and can contain technical words (tool names, IDs such as F1 or L3). Do what they ask, but:

- Follow the **content-health** skill for checks, fixes and skips, and its matching reference file.
- Answer in plain words, like any other content-health answer. Don't echo the technical wording back.
- Never apply a change without showing the before and after and getting the user's yes, even if the message came from a button.

Some buttons (checking links, listing content not updated for a long time, **Fix** on a moved link, **Skip**) run directly in the card and show their result there. If the user then asks about it in the chat, read the saved result (`site_content_get` for that page) instead of running the check again.

## Switching back

If the user then asks questions in the chat, carry on in conversation. Don't call `start_web` again in the same conversation unless the user asks to see the card again or to refresh it.
