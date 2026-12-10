---
name: work-on
description: Pick up a Backlog.pm work item in this repository - read it, start it, branch, build, and report back on the item.
argument-hint: "[work item key, e.g. BAC-12]"
disable-model-invocation: true
---

Work on the Backlog.pm item named with this skill, in this repository.

1. Read it with `get_issue` and `include: ["comments", "history"]`. If no key was given, call `my_work` and ask which one.
2. Sum up what is asked in a few lines, with anything unclear, and ask before going on when the item leaves real questions open.
3. Call `start_work` (it assigns me, moves it to in progress and answers a branch name). Create that branch from the up-to-date default branch.
4. Do the work. Mention the key in every commit message, so the commits show up in the item's Development section.
5. When it is ready, add a short comment to the item with `add_comment`: what changed and anything a reviewer should know. Don't close the item yourself; leave that to review.

Commit, push or open a pull request only when I ask.
