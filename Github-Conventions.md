# GitHub Conventions

This document defines the GitHub workflow conventions our team will follow during development.  
It standardizes commit messages, branch naming, and pull request policies to keep the repository organized and maintainable.

---

# 1. Commit Conventions

All commits must follow a consistent prefix-based format.

## Commit Format

`type: short-description`

Examples:

- `feat: add user authentication`
- `fix: resolve API timeout issue`
- `docs: update README`
- `refactor: simplify request validation logic`

## Commit Types

| Type | Description |
|-----|-------------|
| feat | A new feature |
| fix | A bug fix |
| docs | Documentation changes |
| refactor | Code restructuring without changing functionality |

## Guidelines

- Use clear and concise descriptions.
- Write commit messages in present tense (e.g., "add feature", not "added feature").
- Each commit should represent a single logical change.

---

# 2. Branching Strategy

We follow a Feature Branching Strategy to keep the `main` branch stable.

## Rules

- Do not push directly to `main`.
- All development should happen in separate branches.
- Changes are merged into `main` through Pull Requests.

## Main Branch

- `main` is the stable branch.
- Everything in `main` should build and run successfully.

## Feature Branches

Create a new branch for every task or feature.

### Branch Naming Format

`type/short-description`

### Examples

- `feat/user-auth`
- `fix/api-timeout`
- `docs/readme-update`

### Branch Lifecycle

1. Create a branch from `main`.
2. Implement the feature or fix.
3. Open a Pull Request.
4. After the PR is merged, delete the branch.

---

# 3. Pull Request and Merge Policy

Pull Requests act as the quality gate before changes reach the `main` branch.

## Testing Before Push

Code must be tested locally before pushing to the repository.  
Do not push changes that have not been tested.

## One-Peer Rule

A PR cannot be merged without at least **one approval from another team member**.

## PR Ownership Rule

The person who opens a Pull Request **cannot approve or merge their own PR**.  
Another team member must review and complete the merge.

## Atomic Pull Requests

PRs should be **small and focused**.
Prefer small changes instead of very large PRs.

## Merge Method

Use **Squash and Merge** when merging PRs.

This combines multiple commits into a single clean commit on the `main` branch and keeps the commit history organized.

## Branch Cleanup

After a PR is successfully merged, the **feature branch should be deleted** to keep the repository clean.