# deliver

The whole loop `deliver` runs. [SKILL.md](SKILL.md) and [BUILD.md](BUILD.md) are the source of truth; update this diagram when they change.

```mermaid
flowchart TD
  source([Spec, ticket, milestone, project, or PR list]) --> preflight

  subgraph S1["Step 1: Preflight"]
    preflight{"All child lists read, exclusions reported,<br/>GitHub, reviewer, PR watch and app access checked?"}
  end
  preflight -- a check fails --> halt([Stop with the failing check])
  preflight -- no eligible tickets --> empty([Report what remains and why])
  preflight -- eligible work --> plan
  preflight -- PR list --> review

  subgraph S2["Step 2: Build, BUILD.md"]
    plan["Plan: tickets, integration branches, run notes"] --> looks["Show each visual ticket's looks"]
    plan --> frontier{"Frontier empty and<br/>no builder running?"}
    looks -. user approves or picks .-> frontier
    frontier -- no --> builders["Start a builder per frontier ticket<br/>BUILD-BRIEF.md, own worktree, tdd"]
    builders --> record["Check evidence per criterion,<br/>record decisions and unfinished work"]
    record -- completed --> merge["Merge each finished ticket, push,<br/>open the draft PR"]
    record -- parked or failed --> frontier
    merge --> frontier
    frontier -- yes --> check{"Does the tracker match the plan and evidence?"}
    check -- missed tickets or uncovered requirements --> plan
    check -- lookup failed --> held["Keep affected PRs in draft and report why"]
    check -- verified --> tests["Full suite green, in CI or locally"] --> finish{"Do PRs close only completed work?"}
    finish -- no --> held
  end

  held --> report
  finish -- mark safe PRs ready --> review

  subgraph S3["Steps 3 to 5: Review"]
    review["Step 3: pr-review by another model family<br/>REVIEW-BRIEF.md"] --> address["Step 4: address-review triages every comment<br/>ADDRESS-BRIEF.md"]
    address --> replied{"Head moved, or reviewer<br/>threads got a reply?"}
    replied -- yes --> verify["Step 5: pr-review verifies the fixes"]
    verify --> open{"New findings or<br/>threads still open?"}
    open -- yes --> again["Step 4 once more: address-review"]
  end

  replied -- no --> level
  open -- no --> level
  again -- later review is the user's --> level

  subgraph S6["Step 6: Level with the base"]
    level["Merge the base into each PR, bottom-up with stack<br/>A sub-agent resolves what the decisions settle,<br/>the rest is aborted and recorded"]
  end

  level --> server

  subgraph S7["Step 7: Running app"]
    server["Start the dev server per PR"] --> owner{"App checks yours?"}
    owner -- yes --> suite["Browser suite and UI check,<br/>a sub-agent fixes the failures,<br/>with stack, step 6 again"]
    suite --> shots["Screenshots of each changed screen in the PR body,<br/>before and after, or after alone for a new screen"]
    owner -- no --> checklist["Write the manual checklist"]
  end

  shots --> report
  checklist --> report

  report["Step 8: Lead with coverage and gaps,<br/>then PR status and decisions.md"] -- ready PRs --> watch

  subgraph S9["Step 9: Watch the checks"]
    watch{"Required checks pass?"}
    watch -- no --> fixround["One fix round per failing PR,<br/>with stack, step 6 again"]
  end

  fixround --> result
  watch -- no watch, read once --> result
  watch -- yes --> result([Repeat coverage and gaps, then PR checks and decisions.md])
```
