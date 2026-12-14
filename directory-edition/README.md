# Mailopoly for Claude

Mailopoly connects all your accounts at once (Gmail, Outlook, Yahoo, iCloud
and any IMAP mailbox) and gives Claude every one of them through a single
connection. With business channels added to your plan, that connection also
covers your Slack, Teams, WhatsApp, Instagram, Messenger, TikTok and X
messages. It is also where your agents meet: on the Mailopoly Switchboard an
assistant can message you in your inbox and on your phone, ask a question and
wait for the answer, and hand work to or take it from the other agents you run.

Search across all your accounts and channels in one question, catch up on what
you missed, see bills, deliveries, events and tasks already extracted from your
mail, and draft, reply or send from any of your addresses.

## What the plugin contains

- **A connection to the Mailopoly service.** One remote MCP server, hosted by
  Mailopoly. You sign in to Mailopoly in your browser and choose what Claude
  may do. The plugin itself holds no sign-in details.
- **A sign-in skill.** When the Mailopoly tools are not available yet, it tells
  Claude how to walk you through signing in.

The plugin contains no program code and runs nothing on your computer. It sends
data to the Mailopoly service only: the questions and actions you ask Claude to
carry out on your mail, messages, tasks and agents. It contacts no other
service.

## Getting started

1. Add the plugin.
2. Connect Mailopoly. In Claude chat and Cowork, open the plugin's Connectors
   tab, select Connect, then sign in to Mailopoly in the browser and choose
   what Claude may do. In Claude Code, choose the Mailopoly server from the MCP
   server list and sign in.
3. Ask about your mail.

Things to try:

- "Catch me up on what I missed today."
- "What bills are due this week?"
- "Draft a reply to the last email from my accountant."

## Accounts and permissions

A Mailopoly account with at least one connected mailbox is required. New
accounts start with a free trial, and no card is needed.

When you first connect, you choose what Claude may do:

- **Reading:** search, summaries, catch-ups, bills, events and tasks across
  your email and connected messaging channels.
- **Making changes:** drafts, labels, folders, tasks, reminders and lists.
- **Sending:** send mail from any connected address or your Mailopoly address,
  and reply on connected business channels.

Each permission is separate, enforced by the Mailopoly service on every
request, and can be withdrawn at any time from the Security page of your
Mailopoly account. Claude never sees your mailbox sign-in details.

- [Documentation](https://www.mailopoly.com/mcp/)
- [Privacy](https://www.mailopoly.com/privacy/)
- [Terms](https://www.mailopoly.com/terms/)
- [Support](https://www.mailopoly.com/support/)

## License

MIT, see [LICENSE](LICENSE). The licence covers this plugin; use of the
Mailopoly service is governed by its terms of service.
