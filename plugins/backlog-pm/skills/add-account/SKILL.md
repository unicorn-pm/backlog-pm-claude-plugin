---
name: add-account
description: Connect another Backlog PM account or workspace beside the one this plugin connects, for people with more than one login (another email, another organisation). Use when someone asks to connect, add or switch a Backlog PM account or workspace.
argument-hint: "[workspace name]"
---

# Connecting another Backlog PM account

Every Backlog PM connection is one person in one workspace. This plugin's own connection asks which workspace to use when the person signs in. To use more than one account or workspace at the same time, add a connection for each extra one. They sit side by side, and each one's tools answer for its own account.

Ask which workspace the person wants to add, and which Claude app they use (Claude Code, the desktop app or Claude on the web), if that isn't clear yet. Then walk them through it:

1. Sign in to that workspace in Backlog PM in the browser, with the account they want to connect.
2. Open Account settings › MCP server. That page shows how to connect each Claude app to that workspace; they follow the part for the app they use. The new connection appears beside this one, named after the workspace.
3. Claude asks them to sign in the first time the new connection is used. If the browser is still signed in as someone else, they choose "Use another account" on the consent screen.

To sign a connection out, they revoke it on the same Account settings › MCP server page.

## Afterwards

Call `describe_workspace` on each connection to see which workspace and person it is, and from then on use the one the person means. When it isn't clear which account a request is for, ask.
