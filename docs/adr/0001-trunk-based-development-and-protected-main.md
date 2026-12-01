# 1. Trunk-based development and protected main

## Status
Accepted (2026-12-01)

## Context
This is a solo portfolio project, but it should be developed the way a modern team works. We need a branching strategy that keeps `main` always releasable, keeps reviews small and makes CI easy to run on every change.

## Decision
- Use trunk-based development with `main` as the only long-lived branch.
- Work in short-lived feature branches (hours, at most a day or two), named by type: `feat/`, `fix/`, `docs/`, `chore/`.
- Protect `main` with a GitHub ruleset (`protect-main`): no direct pushes, no force pushes, no deletion, pull request required.
- Merge with squash only, using Conventional Commits for the PR title.

## Consequences
- `main` has a clean, linear history where every commit maps to one PR.
- Small PRs mean fewer merge conflicts and faster reviews.
- Even small fixes need a branch and a PR, which adds some overhead.
- Required CI checks will be added to the ruleset once the pipeline exists.