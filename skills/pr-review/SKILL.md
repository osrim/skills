---
name: pr-review
description: Trigger this when the user asks to review a GitHub PR, or for an inline review of a PR.
argument-hint: "[pr-url|number] [draft] [verify=<sha>] [spec=<path|url|issue>...]"
metadata:
  credits:
    skill: code-review
    author: Matt Pocock
    url: "https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md"
---

# PR review

Arguments: `$ARGUMENTS`

- PR URL or number. Empty: the PR for the current branch (`gh pr view`).
- `draft`: return the comments and publish nothing.
- `verify=<sha>`: verify the fixes pushed since your review of that head, as "Verify fixes" describes, in place of steps 2 to 5.
- `spec=<path|url|issue>`: a spec source; repeat it for several. It replaces spec discovery.

For several PRs, start one sub-agent per PR, with a fresh context window, that runs this whole skill on its PR, publishing included. Then give each PR's report.

Without `draft`, the user's request authorizes publishing. Publish after verification, with no further confirmation.

## Judgement

- **Better, not perfect.** A change that clearly improves the code is ready. (Google, "The Standard of Code Review")
- **Risk is likelihood times impact,** judged against the usage model from step 2. (OWASP risk rating)
- **Every line has a cost of carry.** Ask for a fix only when the complexity it leaves behind costs less than the problem it removes. (Fowler, "Yagni")
- **Flag what the author would fix if they knew.** A reproducible bug alone is not enough: someone has to hit it. Prefer no findings over weak ones. (Codex review rubric)
- **Leave the mechanical to tools.** Skip what a linter or formatter could check. Ask for a split only when a function mixes jobs, never for its length.

Priority follows exposure, and for a spec or design finding, the cost of leaving it:

- **P0:** normal use breaks the build or the release, loses data, or lets a realistic attacker in.
- **P1:** a normal user path or a realistic attacker hits it, with a serious result.
- **P2:** a real case with less reach or a milder result: an uncommon user path, risky new logic with no test, a spec requirement missed or exceeded, a broken repo design rule, or a smell that makes a named later change harder.
- **P3:** optional: a contrived race, an input only first-party code sends, a rare edge, a naming or comment convention.

## 1. Pin the review

Pin the base and head SHAs and review that exact head (`git diff <base>...<head>`). Use an isolated checkout when the working tree has uncommitted changes.

## 2. Gather sources

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

- **Spec:** the `spec=` sources; else issues referenced in the PR description and commits (fetched with the tracker's workflow), linked PRs, and matching files under `docs/`, `specs/` or `.scratch/`. Record each source and, for an issue, its parent. With no spec, say so in the review body and the report.
- **Standards:** every file that documents how code should be written, including `AGENTS.md`, `CLAUDE.md`, `CODING_STANDARDS.md`, and `CONTRIBUTING.md` when they exist, and the docs they reference. Keep the rules that apply to the changed files.
- **Usage model:** the `## Usage model` section of the repo's `AGENTS.md`: users, clients, trust boundaries, scale. Without one, infer it from the README and deploy config, and name the load you assume in the review body.

## 3. Review

You are the one reviewer. Read the diff, then the code it connects to: callers, callees, tests, and the config and deployment that decide whether the change works. Weigh every angle in one pass:

- **Spec:** missing or partial requirements, unrequested scope, behavior the spec contradicts. When one source is the parent of another, such as a spec and its sub-issue, the sub-issue sets the PR's scope: grade against the requirements of the sub-issues among the sources and the decisions the spec records, and treat spec requirements that other sub-issues cover as out of scope.
- **Correctness:** a wrong result or crash on a path users take, a caller the change breaks, a fix applied in one caller while the shared function stays broken.
- **Left out:** a place that needs the same change and that the diff does not touch. Check each counterpart the repo's standards name, then search for others by the changed symbol, string, or pattern. A place that another sub-issue covers is out of scope.
- **Risk:** untrusted input that crosses a trust boundary unchecked, leaked secrets, swallowed errors, data loss, third-party code shipped without the notice its license requires, a Merge danger in the PR description that calls a one-way change two-way.
- **Load:** work that grows faster than its input, at the scale the usage model names, or on hostile input where the code reads untrusted data.
- **Tests:** risky new logic (a parser, a security check, a bug fix) with no test that fails when it breaks.
- **Standards:** a documented repo rule the diff breaks.
- **Design:** a Fowler smell the diff introduces (Mysterious Name, Duplicated Code, Feature Envy, Data Clumps, Primitive Obsession, Repeated Switches, Shotgun Surgery, Divergent Change, Speculative Generality, Message Chains, Middle Man, Refused Bequest). A repo rule overrides a smell.

Every finding names who pays for it and what happens if it is skipped: the user or attacker who hits it and how often, the requirement it misses or exceeds, or the later change it makes harder. A finding nobody pays for is P3 or no finding. The step is done when you have read every changed file and each finding has those answers.

## 4. Verify

For each finding, confirm the code path, the case, the consequence, and any cited rule or spec line, using the narrowest check or existing CI evidence. Reproduce a case with a test or a one-off script when that is cheap. Deployment findings need evidence from the service lifecycle, pipeline, or plan; a rollout prerequisite the PR already states is not an omission. Drop what the check does not confirm, then set each finding's priority. The step is done when every finding is confirmed with a priority, or dropped.

## 5. Write comments

Match [the reference review](EXAMPLE-REVIEW.md). An inline comment, for P0 to P2:

```text
[P1] Imperative title naming the fix

<Who pays and what goes wrong, with the evidence: the code path, the spec line, the rule, or the smell.> <The fix that removes the cause.> <What happens if it is skipped.>
```

The first line is plain text. Each comment is one paragraph, stands alone on its hunk, and names repository paths and symbols. Write each P3 as one line for the review body: `path:line`, the fix, and why it may be worth it.

## 6. Publish

With `draft`, return the comments with their anchors and the optional list, and stop here.

1. Drop findings that existing inline comments already cover (read every page). Re-read the head SHA; if it moved, review the new diff and revalidate the anchors.
2. Anchor each P0 to P2 finding to the smallest changed range: head line numbers with `side: RIGHT` for added lines, `side: LEFT` for removed lines. Anchor a left-out place on the change it should match, and name its path in the comment. A finding with no valid anchor goes in the review body, marked as unanchored.
3. Submit one review: `event: COMMENT`, the pinned `commit_id`, and one `comments` item per anchored finding (`path`, `line`, `side`, `body`, plus `start_line` and `start_side` for a range). Use a GitHub API tool, or write the payload to a JSON file and run `gh api repos/<owner>/<repo>/pulls/<number>/reviews --method POST --input <file>`. Review body: the signature `address-review` defines (`🤖 <your model display name>`), then the unanchored findings, the P3s under `Optional (P3):`, a missing spec, and the load you assumed when the repo has no usage model.
4. Fetch the review's comments and check each body, path, anchor, and URL. Older API responses give `position` and `diff_hunk` in place of `line`. After a timeout, list existing reviews before a retry, so a retry never duplicates.

With no P0 to P2 findings, submit the review with no `comments` and this body, followed by the optional list when there is one, unless an earlier review on the same head SHA already reports no findings:

```text
🤖 <your model display name>

No findings on <short head sha>.
```

Write `No new findings` when existing comments already cover every finding.

On failure, report what was published and what remains, and keep the prepared comments.

## Verify fixes

With `verify=<sha>`, pin the **fix diff**, `git diff <sha>..<head>`, beside the reviewed diff, `git diff <base>...<sha>`.

1. For each thread your review of `<sha>` opened, read the replies and the fix diff. Resolve the thread (GraphQL `resolveReviewThread`) when the fix removes the case you named, or when the evidence of a decline or a deferral holds. Otherwise reply on the thread: the signature, then `Still open: <the case that still fails>`.
2. When a finding of your review of `<sha>` was P0 or P1, or the fix diff changes a non-test file the reviewed diff does not, review the whole new head, steps 2 to 5. Otherwise check what the fix broke: behavior that worked at `<sha>` and fails now, or a P0 or P1 the fix adds. Verify each as in step 4. New P2 and P3 edges inside the fix code are not findings.
3. Publish as in step 6: one review on the new head, with the new findings and the count of threads still open, or `Fixes verified on <short head sha>.` when every thread is resolved and nothing is new.

With `draft`, return the thread outcomes and the new findings, and publish nothing. Report the threads resolved, the threads still open, and the new findings.

## 7. Report

Give the finding count per priority, then each finding with its link and a one-line summary, P0 first, then the optional list. Say when there was no spec, and the load you assumed. Add the checks you ran and their limits.
