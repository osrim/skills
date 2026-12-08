# deliver

The whole loop `deliver` runs. [SKILL.md](SKILL.md) and [BUILD.md](BUILD.md) are the source of truth; update this diagram when they change.

```mermaid
flowchart TD
  source([Spec, ticket, milestone, project, or PR list]) --> preflight

  subgraph S1["Step 1: Preflight"]
    preflight{"Tracker, GitHub, cross-family reviewer,<br/>PR watch, and app access checked?"}
  end
  preflight -- a check fails --> halt([Stop with the failing check])
  preflight -- yes --> plan

  subgraph S2["Step 2: Build, BUILD.md"]
    plan["Plan: tickets, integration branches, run notes"] --> looks["Show each visual ticket's look"]
    plan --> frontier{"Frontier empty and<br/>no builder running?"}
    looks -. user approves .-> frontier
    frontier -- no --> builders["Start a builder per frontier ticket<br/>BUILD-BRIEF.md, own worktree, tdd"]
    builders --> merge["Merge each finished ticket, push,<br/>open the draft PR"]
    merge --> record["Record decisions, park questions,<br/>fail tickets with no commit"]
    record --> frontier
    frontier -- yes --> finish["Full suite when CI lacks it,<br/>PR bodies, mark PRs ready"]
  end

  finish --> review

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
    owner -- no --> checklist["Write the manual checklist"]
  end

  suite --> report
  checklist --> report

  report["Step 8: Report, then decisions.md in full"] --> watch

  subgraph S9["Step 9: Watch the checks"]
    watch{"Required checks pass?<br/>No PR watch: read once and stop"}
    watch -- no --> fixround["One fix round per failing PR,<br/>with stack, step 6 again"]
  end

  fixround --> result
  watch -- yes --> result([One-line result per PR, then decisions.md])
```
