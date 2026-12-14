---
name: connect-mailopoly
description: Sign in to Mailopoly so its email tools work. Use when the user asks to connect, sign in to, log in to or set up Mailopoly, or asks about their email, inbox, tasks, bills or messages and no Mailopoly tools are available yet.
---

# Connect Mailopoly

The Mailopoly tools only appear after the user signs in to their Mailopoly
account once. If you have no Mailopoly tools, such as get_feed or
search_emails, the sign-in has not happened yet. You cannot do it for the
user: it is a browser sign-in. Give them the steps for the app they are using,
then wait.

## Claude chat and Cowork

Tell the user to open the Mailopoly plugin's Connectors tab and select
Connect, then sign in to Mailopoly in the browser and choose what the
assistant may do (reading, making changes, sending). The Mailopoly tools are
available from their next message.

## Claude Code

Tell the user to choose the Mailopoly server from the MCP server list and sign
in to Mailopoly in the browser.

## After sign-in

Call identify_agent once with your assistant name and platform, then offer one
concrete next step, such as catching the user up on their inbox.

If the user has no Mailopoly account yet, they can sign up on the Mailopoly
website (free trial, no card needed), connect a mailbox, then follow the steps
above.
