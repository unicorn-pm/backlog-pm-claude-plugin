# Backlog.pm for Claude

The official [Backlog.pm](https://backlog.pm) plugin for Claude. It connects Claude to your Backlog.pm workspace through the Backlog.pm MCP server, so Claude can read and update your work items, sprints, boards, releases, roadmap, wikis, documents and support requests, always with exactly your own rights. It also adds skills for everyday work: catching up, preparing a stand-up, filing a bug and picking up a work item in a repository.

## Install

In Claude Code:

```
/plugin marketplace add unicorn-pm/backlog-pm-claude-plugin
/plugin install backlog-pm@backlog-pm
```

In Claude on the web or the desktop app: Customize › Plugins › Add › Add marketplace › Add from a repository, enter `unicorn-pm/backlog-pm-claude-plugin`, then install Backlog.pm. You can also download the plugin from Account settings › MCP server in Backlog.pm and upload it.

The first time Claude uses Backlog.pm, your browser opens to sign in and approve the connection. There is no token to copy.

## What it does and what it sends

- Connects to one remote server, https://mcp.backlog.pm/mcp, run by Backlog.pm. Everything Claude reads or changes goes through it, as you, with your role's permissions, and every change is recorded in the work item's history.
- Ships Markdown skills only. It runs no scripts or programs on your computer and sends nothing anywhere else.

## Several accounts

Each connection is one account in one workspace. For another workspace or account, install that workspace's own connection from its Account settings › MCP server page, or in Claude Code run `/backlog-pm:add-account`.

## Links

[Documentation](https://docs.backlog.pm/mcp) · [Privacy statement](https://backlog.pm/privacy/) · [Terms](https://backlog.pm/terms/) · Support: contact@backlog.pm

This repository is generated from the Backlog.pm application; changes made here are overwritten.
