---
name: address-review
description: Trigger this when the user asks to check a PR's review comments, or to fix and answer them.
argument-hint: "[pr-url|number] [draft]"
---

# Address PR review comments

Use the given PR or the current branch's PR. With `draft`, leave fixes uncommitted and return proposed replies without pushing or posting.

Give active review bots up to 15 minutes to finish. Read unanswered feedback in threads and review bodies, including objections to earlier replies.

Check each finding against the latest code, requirements and actual usage. Choose the simplest fix that addresses the cause. Decline with evidence when a finding is incorrect or out of scope, or when added complexity outweighs the benefit.

Reproduce bugs with a failing test first. Verify your changes. Unless in `draft`, call the Skill tool with `commit-message` before each commit and push to the PR branch.

Reply where each finding was raised, signed `🤖 <your model display name>`. Link the pushed fix or explain the decline. Answer questions directly. Leave thread resolution to the reviewer.

Report fixes, declines, checks and anything still open, including decisions that need the user.
