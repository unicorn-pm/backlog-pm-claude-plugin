---
name: add-account
description: Connect another Backlog.pm account or workspace beside the one this plugin connects, for people with more than one login (another email, another organisation). Use when someone asks to connect, add or switch a Backlog.pm account or workspace.
argument-hint: "[workspace subdomain, e.g. acme]"
---

# Connecting another Backlog.pm account

Every Backlog.pm connection is one person in one workspace. This plugin's own connection signs in at https://mcp.backlog.pm/mcp and asks which workspace to use. To use more than one account or workspace at the same time, add a connection for each extra one. They sit side by side; each one's tools answer for its own account.

Ask for what is missing: the workspace's subdomain (the `acme` in `acme.backlog.pm`) and, if it isn't obvious, a short label for the connection (for example `work` or the subdomain). Then give the steps for the Claude the person is using.

## Claude Code

Run in a terminal (not inside this session):

```
claude mcp add --transport http --scope user backlog-LABEL https://SUBDOMAIN.backlog.pm/mcp
```

Replace `LABEL` with the label and `SUBDOMAIN` with the workspace's subdomain. Then, in Claude Code, run `/mcp`, choose `backlog-LABEL`, choose Authenticate and sign in in the browser with that account. A workspace's own address signs straight into that workspace.

Another email in the same workspace: use the same command. On the consent screen, choose "Use another account" if the browser is still signed in as someone else.

To sign a connection out: `/mcp`, choose it, then Clear authentication. To remove it: `claude mcp remove backlog-LABEL --scope user`.

## Claude on the web or the desktop app

Each workspace has its own plugin with just the connection. In that workspace, open Account settings › MCP server › Claude plugin and choose "Download for this workspace". Then go to Customize › Plugins › Add › Upload plugin, pick the file, and sign in when Claude asks. It installs beside this one, named after the workspace.

## Afterwards

Call `describe_workspace` on each connection to see which workspace and person it is, and from then on use the one the person means. When it isn't clear which account a request is for, ask.
