# Deckbell for Cursor

[Deckbell](https://deckbell.com) is an issue tracker with documents and team chat. This plugin connects Cursor to Deckbell's hosted MCP server, so the agent can work with your workspace while you code.

## What the agent can do

- Find issues, read them with their comments and pull requests, and list the ones assigned to you.
- Create and update issues: status, assignee, labels, priority, sub-tasks and comments.
- Read, create and edit documents.
- Read chat channels and post a message when you ask it to.

The agent acts as you. It sees and changes only what your Deckbell account can, and only what you allow when you sign in.

## Setup

1. Install the plugin in Cursor.
2. Cursor opens Deckbell's sign-in page in your browser. Sign in, pick the workspace and what the connection may do, and allow access.

There is nothing else to configure and no key to paste. The plugin only holds the server address:

```
https://api.deckbell.com/mcp
```

You need a Deckbell account in a workspace on the Business or Enterprise plan; AI tools are part of those plans. Create an account at [app.deckbell.com](https://app.deckbell.com).

## Examples

- "List my open issues in Deckbell and start on the most urgent one."
- "Create a Deckbell issue for this bug, with the stack trace, and assign it to me."
- "Move WEB-42 to In Review and add a comment with the pull request link."

## More

- Documentation: [deckbell.com/docs/mcp](https://deckbell.com/docs/mcp)
- See or remove the connection: Deckbell → Settings → API & AI tools → API tokens → Authorized apps
- Support: support@deckbell.com
