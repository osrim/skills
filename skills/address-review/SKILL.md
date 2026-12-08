---
name: address-review
description: Trigger this when the user asks to check a PR's review comments, or to fix and answer them.
argument-hint: "[pr-url|number] [draft]"
---

# Address PR review comments

Arguments: `$ARGUMENTS`

- PR URL or number. Empty: the PR for the current branch (`gh pr view`).
- `draft`: make the fixes locally and return the replies. Commit, push, and post nothing.

Without `draft`, the user's request authorizes committing and pushing fixes to the PR branch and posting replies, with no further confirmation.

## Signature

The signature opens every reply this skill posts and every `pr-review` review body:

```text
🤖 <your model display name>

<reply>
```

Step 1 reads a thread whose latest comment is signed as already answered, so a reply without the signature gets answered again on the next run.

## 1. Collect the work list

Check out the PR's head branch, level with its remote. Use an isolated checkout when the working tree has uncommitted changes. Fetch, reading every page:

- **Threads:** unresolved review threads from GraphQL `pullRequest.reviewThreads` (`isResolved`, `isOutdated`, `path`, `line`, and each comment's `databaseId`, author, and body).
- **Review bodies:** reviews whose body carries requested changes or findings with no line anchor: the unanchored findings in a `pr-review` body, and findings folded into `<details>` blocks, such as CodeRabbit's outside-diff comments.

A review bot is still reviewing when it has a pending check or an in-progress comment on the head SHA. Wait until each one has posted or its check has completed, up to 15 minutes, using the harness's PR watch when it has one, otherwise checking every minute, and record each bot that timed out. Then collect.

Skip a thread whose latest comment opens with the signature (an earlier answer), and a review body that a later signed PR comment already answers. Set apart for the owner the **optional** findings that no signed PR comment lists yet: a `pr-review` body's optional P3s, and comments marked as nits or non-blocking (`Nit:`, `non-blocking`, CodeRabbit's nitpicks). Everything else is the work list. With no work list and no optional findings, report that and stop.

## 2. Decide each comment

Read the commented code at the PR head and the code it connects to, and check each claim yourself: the reviewer's priority and confidence are not evidence. Triage before you fix. Risk is likelihood times impact, judged against the `## Usage model` section of the repo's `AGENTS.md`, and every line has a cost of carry: a fix must cost less than the risk it removes, so Decline and Defer are normal outcomes.

Give every comment on the work list one outcome, with its evidence: code path, rule, spec line, or check output. Comments that raise the same issue share one fix, and each gets its own reply.

- **Fix:** the comment holds up and its fix is worth its cost. An outdated thread that a later commit already fixed is a Fix with that commit.
- **Decline:** the comment is wrong, out of scope, conflicts with the spec or a repo rule, or guards a case the usage model rules out, such as an internal type or a first-party caller.
- **Defer:** the comment holds, but the fix costs more than the risk it removes. Name both.
- **Answer:** the comment asks a question.
- **Ask:** the right fix needs a decision that belongs to the user (behavior change, public API, schema, security), or a P2 or P3 fix needs a new module, dependency, or shared component. Record the question and the option you recommend, leave the thread unreplied so the next run collects it again, and go on with the rest.

Make each Fix the smallest change that resolves the comment, in the repo's standards, and prefer one that deletes code. Validate at the edge and trust internal types and first-party callers: prefer a design that makes the bad case impossible, otherwise leave a `shortcut:` comment that names the limit. Write one good test per behavior fix, not one per comment. When a fix spawns its third follow-up comment, step back to a simpler design.

The step is done when every comment on the work list has one outcome.

## 3. Verify and push

Run the narrowest checks that cover the fixes, plus the checks the repo documents for this kind of change. Fix failures your changes cause; report the rest.

With `draft`, leave the fixes uncommitted and go to step 4.

Commit the fixes, calling the Skill tool with `commit-message` before each commit, and record which commit fixes which comment. Push to the PR branch with a plain `git push`. If the commit fails on signing, keep the fixes staged, report the exact error once, and stop before replying. If the push is rejected, stop and report: the remote moved, and integrating it is the user's call. The step is done when every Fix maps to a pushed commit.

## 4. Reply

Every reply opens with the signature.

- **Fix:** `Fixed in <short sha>: <what changed>.`
- **Decline:** why, citing the evidence.
- **Defer:** `Deferred: <cost>, against <risk>.`
- **Answer:** the answer, citing the evidence.
- **Ask:** no reply.

With `draft`, return each reply with its thread link and stop here.

1. Reply to each thread on its first comment: `gh api repos/<owner>/<repo>/pulls/<number>/comments/<first comment databaseId>/replies --method POST -f body=<body>`.
2. Answer review-body findings in one PR comment (`gh pr comment`), quoting each finding above its reply. End it with the optional findings, each with its link, under `Optional, left for the owner:`. With only optional findings, the comment holds that list alone.
3. Leave threads unresolved; the reviewer resolves them.
4. Fetch each thread and check that its reply landed once, with the right body. After a timeout, list the thread's comments before a retry, so a retry never duplicates.

On failure, report what was posted and what remains, and keep the prepared replies.

## 5. Report

Give the count per outcome and the optional count, then each comment's link, outcome, and a one-line summary. List each Ask with its thread link, its question, and your recommendation. Add the checks you ran and their results, the pushed commits, and anything unposted.
