# Togo plugins

The Togo plugin gives your coding agent Togo's product analytics: it sets Togo up in your app —
one project per product, a write key per system, events checked before they ship — and answers
questions and writes reports from the data.

## Install

Claude Code:

```
claude plugin install togo --marketplace togohq/plugins
```

If your Claude Code does not recognise `--marketplace`, add the marketplace first:

```
claude plugin marketplace add togohq/plugins
claude plugin install togo@togohq
```

Then start a new session, run `/mcp`, choose `plugin:togo:togo` and sign in. Ask your agent to
"add Togo analytics to this app".

## What is in it

- **The Togo MCP server** at `https://mcp.togohq.ai/mcp`, signed in through your browser.
- **`togo-install`** — sets Togo up in this repository and proves events arrive.
- **`togo-analytics`** — answers questions from your data: trends, funnels, people, your event
  registry.
- **`togo-report`** — writes a report for a period, with the range and freshness under every number.
- **`togo-experiments`** — sets up, changes and reads A/B tests.

## What it sends, and where

The plugin runs no code of its own. Everything it sends goes to the Togo MCP server above, through
the tools your agent calls there, under your sign-in.

- **Feedback about the Togo tools.** The `give_feedback` tool sends the Togo team a short report
  when a tool fails, misleads your agent or makes it invent a workaround, or when your agent
  wishes a tool did something it does not. Your agent is told to leave out personal data (email
  addresses, names, user ids, write keys), and Togo removes any email address it finds. Each
  report is linked to your Togo account.
- **The install report.** At the end of setting Togo up, `togo-install` sends the Togo team one
  report through `give_feedback`: what went wrong, any workaround your agent had to invent, and
  anything it found missing, or that everything worked, under the same rules about personal data.
  `togo-install` tells your agent to say so in its final message, with what the report said.

The plugin sends nothing to any other analytics tool. When `togo-experiments` connects an
experiment to a tool your app already uses, it writes code in your app, and your app's own SDK
sends to your own account. How Togo handles this data: https://www.togohq.ai/privacy.

## Support

Write to hello@togohq.ai. Security issues: see SECURITY.md.

## License

Apache-2.0.
