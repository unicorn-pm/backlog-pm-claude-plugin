---
name: backlog-pm
description: How to work in Backlog.pm through its MCP tools (work items, sprints, boards, releases, roadmap, wikis, documents, spreadsheets and support requests). Use whenever the person mentions Backlog.pm, a work item key such as UPM-142, their backlog, sprint, board, release, wiki or support tickets.
---

# Working in Backlog.pm

The Backlog.pm tools act as the person who connected, with exactly their role's rights, in every space they can see. Nothing here bypasses those rights: a refusal means they can't do it in the app either.

## Which connection

Each Backlog.pm connection belongs to one account in one workspace. The server's instructions name it ("This connection acts as … in the workspace …"), and `describe_workspace` answers the workspace (`workspace.subdomain`) and marks the person (`people[].you`).

- With one connection, use it.
- With several (other workspaces, or another email in the same one), pick the one the person means: by the workspace they name, a key's prefix (keys belong to one workspace), or the space. When it isn't clear, ask before you read or change anything; never copy data from one workspace into another unasked.
- To connect another account, see the `add-account` skill.

## Before anything else

1. Call `describe_workspace` once per conversation: spaces with their issue types or statuses, labels, priorities, link kinds and people. Use those exact names in later calls.
2. For "what's going on" questions start with `whats_new` (what changed since this person last asked) or `my_work` (their open work, flagged overdue, blocked or due soon).

## Reading

- One item: `get_issue` with `include: ["comments", "history"]` gives the whole picture in one call.
- Lists are paged (`limit`, `offset`; `next_offset` is null on the last page). Narrow with filters (`status`, `assignee`, `label`, `team`, `updated_since`) instead of reading everything.
- `search` covers spaces, work items, wiki pages and support requests.

## Changing things

- Say what you are about to change and get a yes before the first change in a conversation, and for anything destructive (deleting, closing, moving many items).
- Pass an `idempotency_key` (any unique string) with every change, so a retry never does it twice.
- Before creating a work item, call `find_similar` with its title and show likely duplicates.
- `update_issue` changes only the fields you pass. `update_issues` takes `dry_run` to check a batch first.
- Made a mistake? `revert_changes` puts a work item's fields back as they were before a time.
- Statuses: work items are todo, progress, done or closed; progress is one of the team's working statuses (their names come from `describe_workspace` or `list_board_columns`).

## Code

- Picking up a work item: `start_work` assigns the person, puts it in progress and returns a branch name. Branches, commits and pull requests that mention the key (for example `BAC-43`) show up in the item's Development section, so put the key in commit messages and pull request titles.
- Write a short comment on the item (`add_comment`) when the work is ready for review, saying what changed.

## Writing

Write titles and descriptions the way the team does: short, plain, specific. Descriptions take `**bold**`, `*italic*`, `` `code` ``, `### ` headings and `- ` lists, never HTML.
