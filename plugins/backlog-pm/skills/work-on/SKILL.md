---
name: work-on
description: Pick up a Backlog PM work item in this repository - read it, start it, branch, build, and report back on the item.
argument-hint: "[work item key, such as BAC-12]"
disable-model-invocation: true
---

Work on the Backlog PM item named with this skill, in this repository.

1. Call `my_work`. Tell me about `decisions_answered`: decisions raised for me earlier that now have an outcome, so the work they held can continue. If no key was given, ask which item to work on, those first.
2. Read the item with `get_issue` and `include: ["comments", "history"]`. Follow the outcome of every decision it lists. If one is still open, the item is on hold: say who has to decide and offer something else to work on.
3. Sum up what is asked in a few lines, with anything unclear. When the item needs a choice that is not yours to make:
   - If I can answer it now, ask me.
   - If I can't, or it is for someone else, raise it with `create_decision` (check `list_decisions` first, so the same question isn't raised twice): the question as title, what you found in the description, two to four suggested outcomes with the one you recommend, this item under `issues`, and what you paused. Never guess, and never carry on with work that is on hold. Then offer another item.
4. Call `start_work` (it assigns me, moves it to in progress and answers a branch name). Work on a branch with that name, starting from the latest default branch.
5. Do the work. Mention the key in every commit message, so the commits show up in the item's Development section.
6. When it is ready, add a short comment to the item with `add_comment`: what changed and anything a reviewer should know. Don't close the item yourself; leave that to review.

If this work was waiting for a decision you raised, call `continue_decision` once you have picked it up again.

Don't commit or share the changes until I ask.
