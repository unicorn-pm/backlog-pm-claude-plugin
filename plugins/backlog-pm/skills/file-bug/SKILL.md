---
name: file-bug
description: File a bug in Backlog PM from a description, after checking it isn't already known.
argument-hint: "[what went wrong]"
---

File the problem described with this skill as a bug in Backlog PM.

1. If the description is missing or too thin to act on, ask what happened, what was expected and where.
2. Call `find_similar` with a short title. If a match looks like the same problem, show it and ask whether to add to it instead of filing a new one.
3. Call `describe_workspace` for the products and their issue types. Pick the product the bug is in (ask when it isn't clear) and its bug type.
4. Draft a title, a description (what happened, steps to reproduce, what was expected) and a priority, and show the draft.
5. After my yes, create it with `create_issue` and an `idempotency_key`, and answer its key.
