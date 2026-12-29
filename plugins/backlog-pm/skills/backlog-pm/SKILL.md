---
name: backlog-pm
description: How to work in Backlog PM through its MCP tools (work items, sprints, boards, releases, roadmap, decisions, wikis, documents, spreadsheets and support requests). Use whenever the person mentions Backlog PM, a work item key such as UPM-142, their backlog, sprint, board, release, wiki or support tickets.
---

# Working in Backlog PM

The Backlog PM tools act as the person who connected, with exactly their role's rights, in every space they can see. These tools never go beyond those rights: a refusal means they can't do it in the app either.

## Which connection

Each Backlog PM connection belongs to one account in one workspace. The server's instructions name it ("This connection acts as … in the workspace …"), and `describe_workspace` names the workspace and marks the person as `you`.

- With one connection, use it.
- With several (other workspaces, or another email in the same one), pick the one the person means: by the workspace they name, a key's prefix (keys belong to one workspace), or the space. When it isn't clear, ask before you read or change anything; never copy data from one workspace into another unasked.
- To connect another account, see the `add-account` skill.

## Before anything else

1. Call `describe_workspace` once per conversation: spaces with their issue types or statuses, labels, priorities, relation kinds and people. Use those exact names in later calls.
2. For "what's going on" questions start with `whats_new` (what changed since this person last asked) or `my_work` (their open work, flagged overdue, blocked or due soon).

## Reading

- One item: `get_issue` with `include: ["comments", "history"]` gives the whole picture in one call.
- Lists are paged (`limit`, `offset`; `next_offset` is null on the last page). Narrow with filters (`status`, `assignee`, `label`, `team`, `updated_since`) instead of reading everything.
- `search` covers spaces, work items, decisions, wiki pages and support requests.

## Changing things

- Say what you are about to change and get a yes before the first change in a conversation, and for anything destructive (deleting, closing, moving many items).
- Pass an `idempotency_key` (any unique string) with every change, so a retry never does it twice.
- Before creating a work item, call `find_similar` with its title and show likely duplicates.
- `update_issue` changes only the fields you pass. `update_issues` takes `dry_run` to check a batch first.
- Made a mistake? `revert_changes` puts a work item's fields back as they were before a time.
- Statuses: work items are todo, progress, done or closed; progress is one of the team's working statuses (their names come from `describe_workspace` or `list_board_columns`).

## Decisions

- A decision (`DEC-8`) is a question a person has to answer. Work linked to one that is open or in discussion is on hold and can't move forward.
- Blocked on a choice that isn't yours? Raise it with `create_decision`, with suggested outcomes and the items that wait for it, then work on something else.
- You can't answer, reopen or withdraw a decision: a person does that in the app.
- `my_work` lists `decisions_to_make` (waiting for this person) and `decisions_answered` (raised for them and settled). Read the outcome with `get_decision`, pick the work up with `start_work`, then call `continue_decision`.

## Code

- Picking up a work item: `start_work` assigns the person, puts it in progress and returns a branch name. Branches, commits and pull requests that mention the key (for example `BAC-43`) show up in the item's Development section, so put the key in commit messages and pull request titles.
- Write a short comment on the item (`add_comment`) when the work is ready for review, saying what changed.

## Writing

Write titles and descriptions the way the team does: short, plain, specific. Descriptions take `**bold**`, `*italic*`, `` `code` ``, `### ` headings and `- ` lists, never HTML.
