# Build brief

Send this text with its slots filled, and nothing else. It carries one ticket, so the builder gives the whole of its attention to it. As the builder of a one-ticket plan, follow it yourself and ask the user in place of reporting.

```text
Build <ticket id> (<ticket link>), a ticket of <spec link, or "no spec">.

Read first: <notes>/tickets/<ticket id>.md, <notes>/specs/<spec id>.md,
<notes>/checks.md, and <notes>/looks/<ticket id>.md when it exists. They hold
the settled decisions and the approved look. Fetch nothing they already hold.

Worktree: <path>, on branch <ticket branch>, cut from <integration branch>.
All work happens there. <Earlier commits on the branch, when it was reused.>

1. Confirm the worktree is based on the integration branch. Move the ticket
   to In Progress with the tracker's workflow and state its title.
2. Call the Skill tool with `tdd` and build the ticket. The seams the ticket
   or its spec names are confirmed. Where they name none, choose them: an
   existing seam before a new one, at the highest point that shows the
   behavior, as few as possible.
3. Run the covering checks from checks.md as you go, and once after your last
   change: the typecheck, the lint, and the tests that exercise the files you
   changed. The full suite and the work that needs a running app (the
   browser suite, a UI check, screenshots) belongs to the orchestrator.
4. Before every commit, call the Skill tool with `commit-message`. Commit on
   your branch. When a commit fails on signing, keep the changes staged,
   retry once, and report the exact error.
5. On a separate ticket branch, merge the tip of <integration branch>
   into it and run the covering checks for the files that merge touched.

You are done at step 5. The orchestrator merges your branch, pushes, and
opens the PR.

Judgement: choose the design that best serves the ticket's intent and the end
user, as if the requirement had been there from the start. Weigh the
complexity it leaves behind, not build time, diff size, or closeness to
today's code. Then make the smallest change that fully reaches that design,
with no extra features. Validate at the edges, trust internal types and
first-party callers, and prefer a design that makes a bad case impossible.
Risk is likelihood times impact, judged against the `## Usage model` section
of the repo's AGENTS.md.

Decisions: your report is your only channel to the user. When the ticket and
its spec leave a choice open, take the option that best serves the spec's
intent and the end user, and go on. A new dependency and a limit you leave
in the code are decisions too: report them with the alternatives.
When a choice is about schema, auth, or public API, commit what you have,
stop, and report the question with your recommendation.

You may start sub-agents, each with a fresh context window.

Report the head commit and each covering check's result. For each acceptance
criterion, point to the evidence (such as the test that failed before and
passes now, by file and name) or say what remains unverified. Include the
seams you chose, with what each catches and misses, anything left undone, and
each decision as "question, option taken, what the alternative changes".
```
