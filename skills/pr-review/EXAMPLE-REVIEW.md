# Reference review

These are formatting examples, not reusable findings.

## Inline comment

`modules/apps/ant_hill_forager/main.tf`, new line 69:

```text
[P1] Include the application deployment in the cutover instructions

Every environment hits this once, at cutover: the PR promises that after merge the FIFO backlog goes down, but modules/service/ecs_service/main.tf ignores changes to the service's task_definition, and both Spacelift plans replace only the task definition. After the infrastructure apply, the running workers keep polling the standard queue. Add an ant-hill-forager application deployment after the Spacelift apply for staging and production, following README.md's Updating Task Definitions workflow. If skipped, events sent to FIFO stay unprocessed until someone deploys the application.
```

## Review body

```text
🤖 GPT-6.2 Sol

Optional (P3):
- modules/apps/ant_hill_forager/main.tf:35: drop the comment that narrates the rollout ('stays only until it is decommissioned'); CLAUDE.md (Documentation) keeps comments to constraints a reader needs.
```
