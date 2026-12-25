---
name: deliver
description: Trigger this when the user asks to implement or ship a spec, a ticket, a milestone, or a project, or to run the delivery workflow on open PRs.
argument-hint: "<source> [base branch] [stack] [reviewer=<provider>/<model>[:<effort>][,<next>...]]"
---

# Deliver

Ship the requested work as reviewable PRs. You may update tickets to In Progress, create branches and worktrees, push, open PRs and publish reviews and replies. The user merges.

Run independent work in parallel. Start every sub-agent with a fresh context window and give it the relevant worktree and source material. Keep shared notes outside the repo. Record decisions. When schema, auth or public API choices need user input, pause only the affected work and its dependents.

Before each commit, call the Skill tool with `commit-message`. For PR bodies, call the Skill tool with `pr-description`, passing the base, evidence and issues safe to close.

## Build

Check GitHub and tracker access. Confirm a reviewer from a different model family than the builder is available through the harness's cross-provider delegation. Try `reviewer=` in order or use the user's configured reviewers. Ask if none qualify.

Follow [BUILD.md](BUILD.md) from the requested base or the repo's default branch. For existing PRs, skip the build and use each PR's own worktree. Only ready PRs enter review.

## Review

Run up to **three published reviews per PR**. Confirm each review on GitHub and keep its link and head SHA. If publication fails, try the next reviewer. Flag any fallback to your own model.

1. Have the selected reviewer call the Skill tool with `pr-review`. Supply the PR, available spec and tickets, and any earlier reviews and replies. On the top layer, also consider the whole stack.
2. Stop after the third review. Stop earlier if there's no feedback from reviewers, people or bots and no bot still reviewing.
3. Have a separate agent on your model call the Skill tool with `address-review`. After fixes or declines, repeat from step 1 even if the head hasn't changed. Otherwise finish.

## Finish

Merge the base into conflicting PRs. Propagate stack fixes bottom-up. Resolve conflicts against the spec and accepted feedback, stopping where intent is unclear.

Leave the app running for the user. Run browser checks at the PR or stack tip and give failures one fix round. Include matching before and after screenshots with test data on each visual PR. New screens need only an after image. Without access, give the user a manual checklist.

Lead each handoff with completed tickets out of all requested tickets, gaps and what merging will close. Link PRs in merge order and report open findings, checks, app URLs, decisions and questions.

Report before waiting for CI. Watch required checks if supported, otherwise read them once. Give failures one fix round, propagate stack fixes and report remaining failures or pending checks.
