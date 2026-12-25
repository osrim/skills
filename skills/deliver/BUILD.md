# Build

## Scope

Read the full ticket graph through the configured tracker. Before classifying even a single issue, list all its children, including closed and archived ones. On Linear, page through `list_issues(parentId: <id>, includeArchived: true)`. Relations alone omit children. Stop if discovery fails.

Exclude `wayfinder:*` decisions. Treat other issues with children as specs. Flag childless specs (`Problem Statement` and `User Stories`) for ticketing. A directly requested ticket's parent provides context without bringing siblings into scope. An explicit agent brief overrides the issue body.

Count every open ticket, even under a closed parent. Build tickets with no triage state or just `ready-for-agent`. Exclude work behind unresolved external blockers, including indirect dependents. Show the eligible count and reasons for exclusions before building.

## Build in dependency order

Use one integration branch per requested spec. Group individually requested siblings by parent and standalone tickets by dependency.

For visual work, show the supplied design or have a fresh sub-agent call the Skill tool with `prototype`. Wait for the user's approval on that ticket while other work proceeds.

Start each ticket as soon as its blockers land. Build a single-ticket plan yourself. Otherwise give each builder a fresh context window and its own worktree from the integration tip. Builders move their ticket to In Progress, call the Skill tool with `tdd`, commit and report evidence for each acceptance criterion.

Verify the evidence before integrating, including on resumed runs. Merge completed tickets one at a time, push and open a draft PR after the first merge. With `stack`, publish each ticket as a PR based on the previous layer. Preserve unfinished work when cleaning up temporary worktrees.

## Before marking ready

Recheck the original request against the tracker and the actual diff. Build missed eligible work, including uncovered requirements of a requested whole spec. If a lookup fails, keep affected PRs in draft and report unknown coverage.

Run the full suite locally or in draft CI. Give failures one fix round and report what remains.

Check branch names, PR titles, bodies and tracker links for unintended closures. Allow merging to close only completed tickets. Only the last PR may close a requested spec, and only when every requirement and open ticket is covered. Keep unsafe PRs in draft and mark the rest ready.
