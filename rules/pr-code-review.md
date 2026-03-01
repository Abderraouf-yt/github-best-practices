# PR & Code Review Workflows

An efficient PR lifecycle reduces bottlenecks and improves code quality.

## The GitHub Flow

- Start by branching off `main`.
- Name the branch descriptively (e.g., `feat/add-login`, `fix/cache-invalidation`).
- Commit frequently, write descriptive commit messages.
- Open the Pull Request early (use "Draft" status if seeking early feedback).
- Discuss and review code via the PR interface.
- Once CI checks pass and approvals are met, merge and delete the branch.

## Rule Enforcement via Rulesets (2026 Standard)

Do not rely on legacy Branch Protection rules. Enforce requirements using **GitHub Rulesets** on your `main` or production branches:
- **Require a minimum number of reviews**: Typically 1 or 2 approvals required. Assign automatically via `CODEOWNERS`.
- **Require status checks**: Crucial CI workflows (tests, CodeQL scanning, dependabot, etc.) must pass before merge is allowed. Block merges on failed checks.
- **Require conversation resolution**: All review comments must be explicitly resolved.
- **Dismiss stale reviews**: If new commits are pushed after an approval, automatically dismiss the prior approval to ensure the new code is reviewed.
- **Enforce Signed Commits**: Mandate cryptographic signatures for supply chain security.

## High-Velocity Merging (Merge Queues)

For active repositories, do not merge PRs directly if multiple PRs are open.
- **Enable Merge Queues**: In your Ruleset, enable "Require merge queue".
- **Mechanism (FIFO Validation)**: This ensures PRs are tested against the *latest* base branch + preceding queued PRs via a temporary branch before the actual merge.
- **Benefit**: Increases development velocity and prevents semantic merge conflicts and main-branch breakages that occur when outdated PRs are merged sequentially.

## CODEOWNERS Strategy

Leverage the `CODEOWNERS` file to automatically request reviews from subject-matter experts.
- Assign by directory: `/frontend/ @frontend-team`
- Assign by file extension: `*.sql @db-admin-team`
- Assign by critical file: `SECURITY.md @security-lead`

## Code Review Best Practices

- Reviewers should focus on logic, architecture, and correctness, not formatting (which should be handled by automated formatting pipelines like Prettier/Ruff).
- Use **Suggested Changes** in GitHub UI to offer direct, committable fixes.
- If a PR is getting too large (+400 lines), request the author break it down into smaller, logically sound PRs.

## Automation

- Use GitHub Actions (like `actions/stale`) to automatically mark inactive PRs and issues as stale, closing them eventually if there's no activity.
- Automate labeling PRs based on the paths modified (e.g., automatically adding a `database` label if the PR modifies the `migrations/` directory).
