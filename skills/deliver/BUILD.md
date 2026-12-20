# Build

The goal is the whole requested spec on one **integration branch**, as in Matt Pocock's `implement-spec`. Its tickets form a task graph. Build the whole **frontier** at once, starting each eligible ticket as soon as its last blocker lands.

Every ticket gets its own worktree and a **builder**: a sub-agent that builds it test-first and commits, in the background where the harness can. You merge its branch into the integration branch and push. With one ticket in the plan, you are the builder, so the user watches the work and can steer it.

## Vocabulary

The words are Matt Pocock's. Sort every issue the source brings in, in this order:

- **Wayfinder issue**: an issue labelled `wayfinder:map` (a map) or `wayfinder:<type>` (a decision ticket). It holds decisions, not build work, even when a map has sub-issues; a cleared map goes to `to-spec`.
- **Spec**: what `to-spec` publishes. An issue with sub-issues, or one whose body has `to-spec`'s `## Problem Statement` and `## User Stories` sections. A spec with no sub-issues is **unticketed**: `to-tickets` has not split it yet, so it has nothing to build.
- **Ticket**: every other issue. A sub-issue of a spec is what `to-tickets` publishes; a standalone one may come from `triage`. Its **blocking edges** name the tickets that gate it.
- **Triage state**: the ticket's triage role, read through the repo's triage-label mapping. A ticket is **buildable** when its state is `ready-for-agent` or it has none; `ready-for-human`, `needs-triage`, `needs-info`, and `wontfix` are not.
- **Visual ticket**: a ticket that changes what a screen looks like: layout, a new component, styling, or on-screen copy.
- **Layer**: with `stack`, one ticket's PR, based on the layer below it. The layers of one integration branch form its **stack**, in merge order.

## 1. Plan

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`. Use its workflow for every issue read and write below.

**Discovery (during preflight).** Read every page of the source. For each issue, before classifying it:

1. List its direct children, including closed ones, through the configured tracker. On Linear, page through `list_issues(parentId: <issue ID>, includeArchived: true)` until `hasNextPage` is false. `get_issue(includeRelations: true)` gives blocking edges but omits children. Only a successful empty listing proves there are none. If a page is unavailable, report the issue and failed lookup and stop preflight.
2. Record the child IDs, even an empty list. Repeat for each child, keeping each ID once. Read the parent of a directly requested ticket for context without adding its siblings to the request.
3. Use the vocabulary above. Keep closed and archived issues as context. For open issues read the full body, comments (including any agent brief), labels and blockers. Use native blocking edges or the tracker's `Blocked by` text. A spec contributes its tickets; the final check builds any requirement they leave out.

Keep all open tickets in the count, even under a closed parent. Flag that mismatch. Leave out wayfinder work (clear the map, then run `/to-spec`), unticketed specs (run `/to-tickets`) and tickets with conflicting or unbuildable triage states. Report what needs triage without changing labels.

A blocker outside the plan is cleared when its PR is merged into the base branch, or, when it has no PR (a decision or a prototype), when the tracker shows it closed as done. Leave out each ticket behind an uncleared external blocker and every ticket that depends on it. Report exclusions even when nothing can build, then stop if the plan is empty.

**After preflight**, split the planned tickets into integration branches:

- All tickets under one requested spec share one integration branch, including those under nested specs. Group individually requested siblings by parent.
- Tickets with no parent spec share an integration branch only when blocking edges join them. Every other one gets its own.

Follow the repo's branch convention, falling back to `feat/<spec or ticket id in lowercase>` and `<integration branch>-<ticket id in lowercase>`. Where a branch key closes an issue, use a descriptive slug without the spec key for the integration branch and only the ticket's key for a single ticket or layer. Ticket branches stay local until pushed as layers.

Write the run notes, which every later brief points to in place of restating them:

- `plan.md` holds the graph from preflight, including each child list, blockers and exclusions with reasons. Track each ticket's outcome here as builders finish.
- `tickets/<ticket id>.md` and `specs/<spec id>.md` hold each issue's title, link, full body and decisions from comments. An agent brief goes first, word for word, marked as the contract that outranks the body. Share these paths with builders and reviewers.
- `checks.md`, unless the notes already hold one: the repo's exact commands for the typecheck, the lint, one test file, the full suite, the browser suite, and the dev server, taken from its docs and scripts, and whether CI runs the full suite on a draft PR.
- `decisions.md`: empty.

For each visual ticket, get its **look** before any build: the mockup or screenshot the ticket carries, or else one sub-agent per ticket, started with a fresh context window, that calls the Skill tool with `prototype` in its own worktree on a `prototype/<ticket id>` branch, commits there, and saves screenshots under `looks/` in the notes. UI with a precedent in the project gets one look that follows it; UI with none gets one per variant. Show every look to the user in one message, each under its ticket ID. A visual ticket joins the frontier when the user approves, picks, or mixes its looks; save the choice, its screenshots' paths, and the prototype branch to `looks/<ticket id>.md`.

Post the notes directory, each branch and base, and each ticket's parent, branch, blockers and pending look. Check that every open issue appears once in the plan as a spec, a planned ticket or an exclusion with its reason. Start the frontier while looks await approval.

## 2. Build the frontier

Fetch `origin`. Reuse existing integration branches, worktrees and PRs. With `stack`, restart from the top layer. Check each ticket's acceptance criteria against the changes and evidence on its branch or layer before counting it as built. Point builders to unfinished commits. For new branches use the repo's worktree tool or `git worktree add -b <branch> <path> origin/<base>`.

A ticket is on the frontier when it is not built, not parked, not waiting on a look, and every blocker it has in the plan is merged into its integration branch. Repeat until the frontier is empty and no builder is running:

1. **Start** every ticket on the frontier. Create its worktree on its ticket branch from the integration tip and dispatch a builder with a fresh context window and [BUILD-BRIEF.md](BUILD-BRIEF.md). For a single ticket on a branch, the builder works directly in the integration worktree. Its verified commit takes the place of the merge below. Keep that worktree and branch.
2. **Wait** by ending the turn.
3. **Check** each acceptance criterion against the builder's evidence and save it to `evidence/<ticket id>.md`. Record decisions. Return gaps to the builder. If a question parks the ticket or the builder cannot finish, record why and set aside the ticket and its dependents, even if the builder committed. For a signing failure, tell the user once to unlock the signer, then commit the staged changes yourself.
4. **Merge** completed tickets one at a time in the integration worktree with `git merge --no-ff <ticket branch> -m "Merge <ticket id>: <ticket title>"`. On a conflict, dispatch a merger sub-agent with a fresh context window, pointed at the two tickets' notes, to resolve it in favour of what the tickets and the spec settled, run the covering checks for the conflicted files, and commit. Then push with a plain `git push`: the integration branch, or with `stack`, the merge commit as the ticket's layer (`git push origin HEAD:<ticket branch>`). Remove the ticket's worktree and its local branch.
5. **Open the PR** with `gh pr create --draft` after you call the Skill tool with `pr-description`. Allow closing references only for completed tickets in the diff. Reserve spec closure for the final check below.
   - One PR per integration branch, after its first merge, with `--base <base>`.
   - With `stack`, one PR per layer, after its merge, with `--head <ticket branch> --base <layer below>`, or `--base <base>` for the first layer. Its diff is exactly its ticket.

Merge order is stack order, and it respects the blocking edges, since a ticket only starts after its blockers merge.

When the frontier stalls, name the blocker of each remaining ticket, including any cycle. Finish the build as follows:

1. **Check the whole request against the tracker.** Repeat discovery from the original source, including apparent standalone tickets. Compare the graph with `plan.md` and the evidence on the integration branches or stacks. If you missed eligible work, update the plan and return to the frontier. When the user asked for the whole spec and no ticket covers one of its requirements, add that requirement to the plan as a ticket, with a slug for its ID and the spec for its link, record it as a decision, and return to the frontier. Record any requirement still unmet and every outstanding ticket. If a lookup fails, coverage is unknown. Keep affected PRs in draft, report the failure and skip their remaining steps.
2. **Get the full suite green.** When CI runs it on a draft PR, wait for those checks with the harness's PR watch, or without one, `gh pr checks <pr> --watch` in the background. Otherwise run it once in the integration worktree, one integration branch at a time. Dispatch one fresh builder to fix what fails. With `stack`, the builder fixes each failure on the lowest layer that causes it and merges the fix up through the layers above. The step is done when the suite passes, or each failure left after that fix round is recorded with its cause.
3. Call the Skill tool with `pr-description` to update each PR. Record decisions and, with `stack`, the whole stack. Only the last PR may close a requested spec, and only when completed work covers every requirement and all its open tickets. For partial delivery, name the gaps and close only the completed tickets in each PR.
   Check the actual branch, title, body and tracker links for unintended closures, including on reused PRs. Correct them before running `gh pr ready <pr>`. If you cannot, keep the PR in draft and flag it. Post each PR link with step 8's coverage.
4. With `stack`, give each layer a worktree on its branch for the later steps (`git worktree add -B <ticket branch> <path> origin/<ticket branch>`).

Finish when every ticket has an outcome in `plan.md` and every PR is ready or has a recorded reason for staying in draft. Remove the prototype worktrees, keeping their branches, and the ticket worktrees and ticket branches this run created that hold no commits. If no PR is ready, go straight to the report.
