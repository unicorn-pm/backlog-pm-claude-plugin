# Backlog.pm

Work with Backlog.pm from Claude: your work items, sprints, boards, releases, roadmap, wikis, documents and support requests, with exactly your own rights. Sign in once in the browser; there is no token to copy.

## Install

In Claude Code:

```
/plugin marketplace add unicorn-pm/backlog-pm-claude-plugin
/plugin install backlog-pm@backlog-pm
```

In Claude on the web or the desktop app: Customize › Plugins › Add › Add marketplace › Add from a repository, enter `unicorn-pm/backlog-pm-claude-plugin`, then install Backlog.pm. Or upload the plugin from Account settings › MCP server in Backlog.pm (there, too, a workspace's own connection for a second account).

## What it adds

- **The Backlog.pm MCP server** at https://mcp.backlog.pm/mcp. The first time Claude uses it, your browser opens to sign in to Backlog.pm and approve the connection. Claude then acts as you, with exactly your role's rights, in the spaces you can see.
- **Skills** (in the main plugin): `catch-up`, `standup`, `file-bug`, `work-on` (pick up a work item in a repository) and `add-account`, plus `backlog-pm`, which Claude reads by itself when you mention Backlog.pm.

## Several accounts

Each connection is one account in one workspace. To use another account or workspace as well, install that workspace's own plugin from its Account settings › MCP server page, or in Claude Code run `/backlog-pm:add-account`.

## Signing out

In Backlog.pm, Account settings › MCP server lists every connected client with Revoke. In Claude Code, `/mcp` › the server › Clear authentication.

Documentation: https://docs.backlog.pm/mcp · Privacy: https://backlog.pm/privacy/ · Terms: https://backlog.pm/terms/
