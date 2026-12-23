---
name: deliver
description: Trigger this when the user asks to implement or ship a spec, a ticket, a milestone, or a project.
argument-hint: "<spec, ticket, milestone, project, ticket list, or PR list> [base branch] [stack] [reviewer=<provider>/<model>[:<effort>][,<next>...]]"
---

# Deliver

Arguments: `$ARGUMENTS`

- The source: a spec, a milestone, a project, a list of tickets (URLs or IDs), or a list of open PRs. A PR list skips step 2: write the run notes yourself (`checks.md`, and each PR's tickets and spec) and give each PR branch a worktree.
- The base branch every integration branch starts from. Empty: the repo's default branch.
- `stack`: one PR per ticket, each based on the one below it, so the user can review and merge a spec layer by layer. Without it, each spec gets one PR.
- `reviewer=`: the cross-family reviewers, in the order to try them. Empty: the reviewer and the fallbacks the user's instructions name (`AGENTS.md`, `CLAUDE.md`).

You are the **orchestrator**. Each spec's tickets build in parallel and land on one **integration branch**, with one PR, or with `stack`, one PR per ticket. Every PR then gets a public `pr-review` by a model from a **different family** than the one that built it (Claude, GPT, Gemini: the provider that serves the model does not count). `address-review` triages every open comment, and the reviewer verifies the fixes.

The user's request authorizes creating branches and worktrees, pushing, opening PRs, moving tickets to In Progress, and everything `pr-review` and `address-review` authorize. Merging stays with the user.

Start every sub-agent with a fresh context window, in its PR's worktree, with the brief the step names. Before every commit, call the Skill tool with `commit-message`. Before creating or updating a PR body, call the Skill tool with `pr-description`, passing the PR's base, its tickets' evidence files and the issues it may close.

Count tickets after discovery. With one ticket in the plan, follow the builder's brief yourself so the user can steer the work and answer questions as they come up.

## Run rules

- **Wait by ending the turn.** After you start background work or a PR watch, end the turn; its completion brings you back. Every turn you take starts work, acts on a result, or reports one. When the harness cannot run a sub-agent in the background, run it in the foreground.
- **Decide and record.** In a multi-ticket run the user is away after step 1. When a choice comes up that the tickets and specs leave open, take the option that best serves the spec's intent and the end user, and append it to `<notes>/decisions.md` as the PR or ticket, the question, the option taken, and what the alternative changes. You alone write that file, from the sub-agents' reports. A review comment is not such a choice: `address-review` triages it.
- **Park on schema, auth, or public API.** A choice in one of those areas that the tickets and specs leave open goes under `## Needs your answer` in `decisions.md` with a recommendation. Its ticket and every ticket it blocks leave the frontier, or its comment stays unreplied, and the rest of the run goes on.
- **Covering checks.** Builders and fix rounds run only the typecheck, the lint, and the tests that exercise the changed files. [BUILD.md](BUILD.md) gets the full suite green before review, and step 9 fixes what CI finds later.
- **Fall back.** When a provider reports a usage limit, start the remaining sub-agents on the model fallback the user's instructions name, and check that the reviewer is still a different family from the builder. When a reviewer fails, retry it once, then move to the next reviewer on the list.

## 1. Preflight

Run each check while the user is still here, and stop with the failing check when one fails:

- **Tracker:** for issue sources, run [discovery](BUILD.md#1-plan) now. List each issue's children before deciding it is a ticket, even for a single ID. On Linear, use `list_issues(parentId: …)`. Show how many tickets you can build out of all open tickets and name each exclusion with its reason while the user is here. For a PR list, check access to the linked issues instead.
- **GitHub:** `gh auth status` passes.
- **Reviewer:** resolve the reviewer list. Drop each entry of your own model family, then start a child on the first entry with the harness's cross-provider delegation, briefed to reply with its model name. Take the first entry that answers. With no entry left, ask the user for a reviewer. This also proves that sub-agents start.
- **PR watch:** record whether the harness has one.
- **App access:** the checks that need a running app are yours when you can open the dev server's pages signed in, with a browser tool and a session or a documented test login. Otherwise their owner is `manual, user`.

Create the run notes directory outside the repo, in the harness's scratch directory when it has one, and write `preflight.md` with the reviewer, the PR watch, and the owner of the app checks. The step is done when every check has passed.

## 2. Build

Continue [BUILD.md](BUILD.md) from the graph you read in preflight. Before marking a PR ready, recheck the requested scope against the tracker and verify which issues merging will close. Only ready PRs enter steps 3 to 7 and 9. Include every draft in step 8.

## 3. Review on another family

For each ready PR, start a reviewer with [REVIEW-BRIEF.md](REVIEW-BRIEF.md). With `stack`, a layer's spec sources are its own ticket and its spec, and the top layer's reviewer also reads the whole stack's diff. Run the reviewers in parallel. The step is done when every PR has a review signed `🤖` by the reviewer (check with `gh api repos/<owner>/<repo>/pulls/<number>/reviews`), or every reviewer on the list has failed for it. A PR with no cross-family review gets one sub-agent on your own model with the same brief, and step 8 flags it.

## 4. Address the review

For each PR, once its review is in, dispatch a sub-agent with [ADDRESS-BRIEF.md](ADDRESS-BRIEF.md), in parallel. Record the decisions and questions it reports as the run rules say. The step is done when every comment on every work list has a posted reply or sits under `## Needs your answer`.

## 5. Verify the fixes

For each PR whose head moved since the reviewer's review, or whose reviewer threads got a reply, start the reviewer with [REVIEW-BRIEF.md](REVIEW-BRIEF.md) and its verify line. When it publishes new findings or leaves threads open, run step 4 once more for that PR. Leave any later review to the user. The step is done when the reviewer has verified each such PR, or its error is recorded.

## 6. Level with the base

Bring each PR level with its base, in its worktree, with a merge and a plain `git push`:

- Without `stack`, level each PR that `gh pr view <pr> --json mergeable` reports as `CONFLICTING`, by merging `origin/<base>`.
- With `stack`, go bottom-up through each stack and level every layer whose base moved since its last merge, by merging the branch below it (`origin/<base>` for the first layer), so the fixes on lower layers reach the layers above.

Dispatch one sub-agent per conflict to resolve it in favour of what the tickets, specs, and reviews settled, and run the covering checks for the conflicted files. A conflict those decisions do not settle is aborted with `git merge --abort` and recorded with its files; with `stack`, the layers above it wait. The step is done when every PR is level, or each conflict is recorded.

## 7. Check the running app

For each PR, at its final head, in its worktree, one PR at a time (with `stack`, only the top layer, which holds every ticket):

1. Start the dev server from `checks.md` on a port of its own, in the background, and leave it running for the user.
2. When the app checks are yours, run the browser suite once and the repo's UI check on the screens the PR's tickets change, and record each failure with its ticket. Dispatch one sub-agent to fix the failures on the PR (with `stack`, on the lowest layer that causes each one), run the covering checks, and push. With `stack`, run step 6 again.
3. When the app checks are yours and the PR changes what a screen looks like (layout, a component, styling, or on-screen copy), take **screenshots** after the last fix is pushed, and save them under `<notes>/screenshots/<pr>/`:
   - **After:** each changed screen or state, at the PR's head.
   - **Before:** the same screen or state, viewport, and data, from a dev server you run in a temporary worktree at the PR's merge base. Stop that server and remove the worktree afterwards. A screen the PR adds has an after alone.
   - With `stack`, do this for every layer that changes a screen, from the layer's own worktree, with the layer below as its before.

   Show only test data. Open each image to check that it shows the change, then put them all in the PR body: call the Skill tool with `pr-description`, passing the image paths, and update the PR.
4. When their owner is `manual, user`, write the checklist: each screen the tickets change, what to confirm on it, and the screenshots to add to the PR.

The step is done when every PR has a dev server URL, or the exact command when the server would not start, and either a result for the app checks or a checklist, and every PR that changes a screen shows its screenshots in its body or has a recorded reason.

## 8. Report

**Lead every handoff, including the final CI result, with coverage of the user's request.** For each spec in scope, count tickets implemented on the branch or stack out of all open tickets discovered, including exclusions. Name any remaining requirements and say whether merging will close the spec. For example, **Partial delivery. 1 of 8 tickets implemented. 7 need triage. The spec stays open.** Report unknown coverage when discovery failed. For a ticket or PR list, report only the requested items.

Report without waiting for CI. For each integration branch, give its PRs (with `stack`, in merge order), their worktrees, the dev server URL, and a table of ticket, parent spec, state (merged, parked, failed, or waiting on a look), and merge commit. For each PR, give the reviewer and its findings per priority, the `address-review` outcomes (fix, decline, defer, answer) and the optional findings left for the user, the verification result, its screenshots (shown inline where the harness can), and the checks (passed, pending, or failed, from `gh pr checks <pr>`). Then list what waits on the user:

- The manual checklist from step 7.
- Requested human reviewers who have not reviewed, bots that timed out, failed checks, and recorded conflicts.
- PRs with no cross-family review.
- PRs that change a screen and show no screenshots, with the reason and the path of any image that failed to upload.
- The tickets still waiting on a look, each failed ticket with its reason and the tickets it blocks, the issues left out with their reasons, and the specs no planned ticket has as its parent.

End with `decisions.md` in full, `## Needs your answer` first. Running `deliver` again on the same source builds the tickets the user has since answered or approved.

## 9. Watch the checks

Watch the required checks on every PR's head with the harness's PR watch. Without one, read `gh pr checks <pr>` once. For each watched PR with a failed check, dispatch one sub-agent in its worktree to read the failing log, fix the cause, run the check locally, and push with a plain `git push`. With `stack`, run step 6 after the fixes. Stop the watch when every required check passes or each failing PR has had one fix round.

In either case, repeat step 8's coverage and gaps first, then give one line per PR naming any pending or failed checks, followed by `decisions.md` in full. A partial delivery stays partial even when CI passes.
