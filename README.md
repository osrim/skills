# skills

Agent skills that I use every day.

## PR workflow

| Skill | What it does |
| --- | --- |
| [`deliver`](skills/deliver/SKILL.md) | Reads the full ticket graph for a spec, ticket, milestone or project. Builds eligible tickets in parallel as their blockers land, opens one PR per spec or a stack, runs up to three cross-family reviews per PR with a separate agent addressing feedback between reviews, checks the app, adds before and after screenshots of visual changes to the PR, watches CI, and reports what remains. |
| [`pr-review`](skills/pr-review/SKILL.md) | Checks a GitHub PR against the spec when available, reviews code quality, looks for simpler solutions, and publishes comments on the PR. Based on Matt Pocock's [`code-review`](https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md). |
| [`address-review`](skills/address-review/SKILL.md) | Checks feedback from reviewers, bots, and people. Fixes or declines each finding and explains the decision on the PR. |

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
├─ pr-review         a reviewer from another model family publishes feedback
└─ address-review    a separate agent fixes or declines each finding

pr-review → address-review → pr-review → address-review → pr-review
```

Every commit goes through `commit-message`, and every PR body through
`pr-description`. [The `deliver` README](skills/deliver/README.md) diagrams
the whole loop.

The loop stops early when there's nothing left to address or verify.
After the third review, `deliver` reports any open findings for you.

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
| [`setup-matt-pocock-skills`](https://github.com/mattpocock/skills/tree/main/skills/engineering/setup-matt-pocock-skills) | `deliver`, which reads and updates issues with the tracker workflow it configures. | Yes |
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
