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

## What the server's tools can do

Besides reading, the server's tools change things in Backlog.pm. Claude can only do what your own role in the workspace allows (many of the actions below need an Admin or the Owner), every change is recorded in the item's history as made through MCP, and every tool is marked read-only or destructive so Claude can ask you before a change. A workspace's Owner can switch MCP off at any time.

- **Send messages.** Replying to a support request emails your answer to the customer, and logging a request for a customer sends them a confirmation email. Sending a wiki page to colleagues, @mentioning someone in a comment and assigning work notify those people in Backlog.pm and by email. Inviting people to the workspace emails them an invitation.
- **Publish.** Publish web pages, wikis, documents and spreadsheets as artifacts, share them with spaces, people or the whole workspace, and turn on an artifact's public link, which anyone who has the link can open.
- **Delete.** Delete work items (with their sub-items), releases, roadmap milestones, sprints and Kanban groups, board columns, wiki sections, artifacts and artifact folders, your own comments, files, labels, roles, portfolios and issue schemes; archive spaces and wiki pages. Deleted work items and artifacts can't be brought back.
- **Change access.** Invite people, change their role or remove them from the workspace; change what each role may do; add, re-role or remove members of team and support spaces; share or unshare artifacts, wikis and folders; give or take away customers' access to a help centre and change its access rules and custom domain.
- **Pay.** Nothing. No tool charges, pays or moves money, and billing can't be reached through MCP.

## Several accounts

Each connection is one account in one workspace. For another workspace or account, add that workspace's own connection beside the plugin's (in Claude Code, `/backlog-pm:add-account` walks you through it):

- **Claude on the web or the desktop app:** in that workspace, open Account settings › MCP server › Claude plugin, choose "Download for this workspace", then Customize › Plugins › Add › Upload plugin. It installs beside this one, named after the workspace.
- **Claude Code:** run, in a terminal, with your own label and the workspace's subdomain:

  ```
  claude mcp add --transport http --scope user backlog-LABEL https://SUBDOMAIN.backlog.pm/mcp
  ```

  Then run `/mcp` in Claude Code, choose `backlog-LABEL`, choose Authenticate and sign in with that account. To remove it: `claude mcp remove backlog-LABEL --scope user`.

## Publishing large artifacts

A page too big to pass through the connection goes as a zip: Claude asks Backlog.pm for an upload link on `mcp.backlog.pm` and sends the file to it from its code sandbox. In the Claude app that sandbox only reaches allowed domains, so add `mcp.backlog.pm` under Settings › Capabilities (on Team and Enterprise, your Claude admin does this), then start a new chat. One entry covers every workspace.

## Signing out

In Backlog.pm, Account settings › MCP server lists every connected client, each with Revoke. In Claude Code, `/mcp` › the server › Clear authentication.

## Links

[Documentation](https://docs.backlog.pm/mcp) · [Privacy statement](https://backlog.pm/privacy/) · [Terms](https://backlog.pm/terms/) · Support: contact@backlog.pm

This repository is generated from the Backlog.pm application; changes made here are overwritten.
