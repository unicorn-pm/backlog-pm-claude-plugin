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

## What the server's tools can do

Besides reading, the server's tools change things in Backlog.pm. Claude can only do what your own role in the workspace allows (many of the actions below need an Admin or the Owner), every change is recorded in the item's history as made through MCP, and every tool is marked read-only or destructive so Claude can ask you before a change. A workspace's Owner can switch MCP off at any time.

- **Send messages.** Replying to a support request emails your answer to the customer, and logging a request for a customer sends them a confirmation email. Sending a wiki page to colleagues, @mentioning someone in a comment and assigning work notify those people in Backlog.pm and by email. Inviting people to the workspace emails them an invitation.
- **Publish.** Publish web pages, wikis, documents and spreadsheets as artifacts, share them with spaces, people or the whole workspace, and turn on an artifact's public link, which anyone who has the link can open.
- **Delete.** Delete work items (with their sub-items), releases, roadmap milestones, sprints and Kanban groups, board columns, wiki sections, artifacts and artifact folders, your own comments, files, labels, roles, portfolios and issue schemes; archive spaces and wiki pages. Deleted work items and artifacts can't be brought back.
- **Change access.** Invite people, change their role or remove them from the workspace; change what each role may do; add, re-role or remove members of team and support spaces; share or unshare artifacts, wikis and folders; give or take away customers' access to a help centre and change its access rules and custom domain.
- **Pay.** Nothing. No tool charges, pays or moves money, and billing can't be reached through MCP.

## Several accounts

Each connection is one account in one workspace. To use another account or workspace as well, install that workspace's own plugin from its Account settings › MCP server page, or in Claude Code run `/backlog-pm:add-account`.

## Signing out

In Backlog.pm, Account settings › MCP server lists every connected client with Revoke. In Claude Code, `/mcp` › the server › Clear authentication.

Documentation: https://docs.backlog.pm/mcp · Privacy: https://backlog.pm/privacy/ · Terms: https://backlog.pm/terms/
