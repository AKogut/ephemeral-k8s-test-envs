# ADR 0013 — Updates merge when the owner says so, not when CI turns green

**Status:** accepted
**Date:** 2026-12-09 · **Amends** [ADR 0012](0012-the-repository-keeps-itself-current.md)

## Context

[ADR 0012](0012-the-repository-keeps-itself-current.md) let the repository merge
its own updates. `dependabot-auto-merge.yml` turned on auto-merge for every
minor, patch and digest update from Dependabot, and Renovate merged its minor
and patch updates the same way, once the 23 required checks passed.

On 2026-12-09 the owner decided that nothing in the portfolio acts on its own:
every merge starts from the owner's word, whether the owner merges it or tells
the portfolio's maintenance agent to. A repository that merges its own pull
requests is exactly what that rules out.

The workflow had also stopped doing its job for a while. From 5 to 8 December
GitHub refused to start every run of it (`startup_failure` on
`pull_request_target`) until #209 moved it to `pull_request`.

## Decision

- `.github/workflows/dependabot-auto-merge.yml` is removed. Dependabot still
  opens its pull requests on the same schedule, grouped as before, and nothing
  turns on auto-merge for them.
- `renovate.json` sets `automerge` to `false`. Renovate still opens its pull
  requests and keeps the Dependency Dashboard issue.
- A major is no longer labelled `major-update`. The PR title and Dependabot's
  own metadata already say it is a major.
- Everything else in ADR 0012 stands: pinned actions, base images by digest,
  the Monday run, the single retry and the `main-red` issue.

## Rationale

The checks still decide whether an update can merge. The owner decides whether
it does. CI cannot see what it does not test, as ADR 0012 itself says, and the
owner would rather look at each update, or have the agent look and report, than
learn from the history that one landed.

## Consequences

**Good**

- Every merge on `main` has the owner's go-ahead behind it.
- A merge made by a person, or by the agent's own token, starts a `push` run on
  `main`. The known limitation of auto-merge with the workflow token goes away.

**Bad**

- Updates wait, a security update included, however green they are. In a
  repository in maintenance mode, nobody else will merge them.
- ADR 0012's point that the policy should live in the repository is weaker. The
  rules for what may merge now live with the owner and the agent, not here.

## Alternatives rejected

**Keep auto-merge for patch and digest updates only.** It is smaller, but it is
still a merge nobody asked for.

**Turn off "allow auto-merge" in the repository settings as well.** With nothing
left to turn it on, the setting does nothing. It stays on, and
[MAINTENANCE.md](../../MAINTENANCE.md) says so.
