# deliver

[Delivery workflow](SKILL.md) and [build guide](BUILD.md)

```mermaid
flowchart TD
  source[Check access and reviewer availability] --> scope{Existing PRs?}
  scope -->|Yes| review
  scope -->|No| plan[Read the ticket graph and report exclusions]
  plan --> build[Build unblocked tickets in parallel with tdd<br/>Get approval for visual changes first]
  build --> check[Recheck scope, tests and issue closures]
  check -->|Missed work| build
  check -->|Unsafe to publish| draft[Keep in draft and report why]
  check -->|Ready| review[Publish a cross-family PR review]
  review --> limit{Third review?}
  limit -->|Yes| finish
  limit -->|No| feedback{Feedback to address?}
  feedback -->|Yes| address[Separate agent fixes or declines findings]
  address -->|Fixes or declines| review
  address -->|Nothing to verify| finish
  feedback -->|No| finish[Update bases, check the app and add screenshots]
  finish --> report[Report coverage, decisions and open findings]
  draft --> report
  report -->|Ready PRs| ci[Check CI, try one fix round and report]
```
