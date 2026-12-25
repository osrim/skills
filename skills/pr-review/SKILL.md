---
name: pr-review
description: Trigger this when the user asks to review a GitHub PR, to leave inline feedback on a PR, or to re-review fixes or replies.
argument-hint: "[pr-url|number] [draft] [verify=<sha>] [spec=<path|url|issue>...]"
metadata:
  credits:
    skill: code-review
    author: Matt Pocock
    url: "https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md"
---

# PR review

Review the given PR or the current branch's PR. For several PRs, start one sub-agent per PR with a fresh context window. With `draft`, return proposed comments and resolutions without changing GitHub.

Read the diff and discussion without editing the code.

- **Spec.** When a spec is supplied (`spec=`) or linked, does the diff meet the requirements in scope?
- **Quality.** Does it work for real callers, handle failures and fit the repo? Do the tests cover what could break?
- **Simplicity.** What could you remove or reuse while preserving the required behavior? Show how that makes the code easier to maintain.

On re-review, check fixes and declines against earlier findings, even on an unchanged head. `verify=<sha>` identifies the previous head. In the threads you're reviewing, resolve settled concerns and explain any that remain.

Publish one GitHub review (`COMMENT`) on the reviewed head, signed `🤖 <your model display name>`. Put verified findings inline where possible. Explain the impact and suggest a fix. If nothing needs changing, say so. Return the review link, SHA and any open issues or limits.
