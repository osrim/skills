# skills

Agent skills that I use every day.

## PR workflow

| Skill | What it does |
| --- | --- |
| [`deliver`](skills/deliver/SKILL.md) | Reads the full ticket graph for a spec, ticket, milestone or project. Builds eligible tickets in parallel as their blockers land, opens one PR per spec or a stack, gets a cross-family review, addresses comments, verifies fixes, checks the app, adds before and after screenshots of visual changes to the PR, watches CI, and reports what remains. |
| [`pr-review`](skills/pr-review/SKILL.md) | Reviews a GitHub PR against its spec, the repo's standards, and the repo's usage model, ranks each finding by who pays for leaving it, then publishes inline comments, with minor ones listed as optional. Based on Matt Pocock's [`code-review`](https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md). |
| [`address-review`](skills/address-review/SKILL.md) | Works through a PR's open review comments from models, bots, and people: weighs each by risk, fixes what is worth its cost, declines or defers the rest with evidence, and replies to each thread, signed with the model. |

### How they fit

`deliver` follows Matt Pocock's [`implement-spec`](https://github.com/mattpocock/skills/tree/main/skills/engineering/implement-spec)
for each spec and adds cross-family PR review, comment handling and CI.
It reads the whole ticket graph before building and checks it against the
tracker again before marking PRs ready. Tickets that need triage stay in
the count. A partial delivery leaves the spec open and reports what remains,
even when CI passes. With `stack`, each ticket gets its own PR on top of
the one below it, so you review and merge a spec layer by layer.

```text
grill-with-docs → to-spec → to-tickets → deliver
```

```text
deliver
├─ prototype         a mockup of each visual ticket, shown before its build
├─ tdd               per ticket, in parallel along the blocking edges
├─ pr-review         public review by a model from another family, against
│                    the spec and its tickets, then a check of the fixes
└─ address-review    triages pr-review, review bots, and people, and fixes
                     what is worth it
```

Every commit goes through `commit-message`, and every PR body through
`pr-description`. [The `deliver` README](skills/deliver/README.md) diagrams
the whole loop.

Each skill also runs on its own. Name your cross-family reviewer and its
fallbacks in your `AGENTS.md` or `CLAUDE.md`, or pass `reviewer=` to `deliver`.
Describe your users, clients, trust boundaries, and scale under
`## Usage model` in `AGENTS.md`: reviews and fixes judge risk against it.

## Writing

| Skill | What it does |
| --- | --- |
| [`commit-message`](skills/commit-message/SKILL.md) | Writes a commit message for the staged changes. |
| [`pr-description`](skills/pr-description/SKILL.md) | Writes a PR description for the current branch: why the change exists, the evidence that it works, and its merge danger. Lists the whole stack on a stacked PR. |

## Install

Install with [niksi](https://github.com/osrim/niksi):

```sh
npx niksi add osrim/skills
```

To pin a release, add a tag: `npx niksi add osrim/skills@v0.2.0`. If you
installed niksi with Homebrew or `npm install -g`, use `nik` in place of
`npx niksi`.

Or install with `npx skills`:

```sh
npx skills add osrim/skills
```

## Dependencies

Some skills here run skills from other sources. Install each dependency
alongside the skills that use it:

| Dependency | Used by | Required |
| --- | --- | --- |
| [`setup-matt-pocock-skills`](https://github.com/mattpocock/skills/tree/main/skills/engineering/setup-matt-pocock-skills) | `pr-review` and `deliver`, which read and update issues with the tracker workflow it configures. | Yes |
| [`tdd`](https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd) | `deliver`, which builds each ticket with it. | Yes |
| [`prototype`](https://github.com/mattpocock/skills/tree/main/skills/engineering/prototype) | `deliver`, which mocks up a visual ticket that carries no mockup. | For visual tickets |

## Release

Push `main`, then create a GitHub release. The command tags `main` on GitHub
and writes release notes from the commits since the last tag:

```sh
gh release create vX.Y.Z --target main --generate-notes
```

## License

[MIT](LICENSE)
