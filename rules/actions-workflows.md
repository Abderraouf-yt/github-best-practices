# GitHub Actions Workflows

Automating CI/CD with GitHub Actions is powerful but introduces risk if not configured securely. Adopt these practices to harden your CI/CD pipelines.

## Security First: Minimal Privileges

By default, the `GITHUB_TOKEN` provided to workflows has broad access.
- Set default permissions to `read-all` or `none` at the repository/organization level.
- Explicitly declare the needed permissions in the workflow file using the `permissions` block:
  ```yaml
  permissions:
    contents: read
    pull-requests: write
  ```

## Pinning Actions

To prevent supply chain attacks via compromised third-party actions, always pin actions to their full **SHA commit hash**, not just a branch or tag name.
```yaml
# ❌ Bad: Vulnerable to tags changing to malicious code
- uses: actions/checkout@v4

# ✅ Good: Pinned to exact SHA
- uses: actions/checkout@a5ac7e51b41094c92402da3b24376905380afc29 # v4.1.6
```

## Cloud Authentication via OIDC

When deploying to major cloud providers (AWS, Azure, GCP):
- **Do not** store long-lived cloud credentials as GitHub Secrets.
- Use **OpenID Connect (OIDC)** to request short-lived access tokens dynamically during the workflow run.

## Workflow Optimization and Reliability

- **Timeouts**: Always set `timeout-minutes` on jobs to prevent stalled tasks from consuming billing minutes.
- **Caching (Tech-Stack Specific)**: Use `actions/cache` or native language caching (`setup-node` with `cache: 'npm'`, Python `pip` cache, Docker layer caching, or Rust cargo cache) to drastically reduce run times.
- **Matrix Builds**: Use `strategy: matrix` to test across multiple OSs and language versions efficiently in parallel.
- **Concurrency**: Use the `concurrency` block to cancel in-progress runs when new commits are pushed, saving compute resources.
  ```yaml
  concurrency:
    group: ${{ github.workflow }}-${{ github.ref }}
    cancel-in-progress: true
  ```
- **Conditional Script Execution**: When generating generic workflows (like `npm test`), ALWAYS use guards so the pipeline doesn't fail if the repository hasn't implemented those tools yet.
  - Use `npm run test --if-present` instead of `npm test`.
  - Use `npm run build --if-present` instead of `npm run build`.
  - This guarantees the CI Action stays green and operational even in early scaffolding phases.

## CRON (Scheduled Workflows)

Automate recurring maintenance (security scans, stale issue cleanup, database reports) using `schedule` triggers.
- **Always Include Manual Dispatch**: Combine `schedule:` with `workflow_dispatch:` so you can test the CRON job manually without waiting.
- **Stagger Schedules**: Never schedule jobs at the top of the hour (`0 * * * *`). GitHub experiences peak load then; schedule at off-peak minutes (`17 * * * *`) for reliable execution.
- **Timezone Awareness**: Remember that GitHub Actions cron syntax runs in UTC.

## Script Injection Prevention

- Never embed untrusted input directly into a `run` script. For instance, do not use `echo "${{ github.event.pull_request.title }}"`.
- Set variables as intermediate environment variables:
  ```yaml
  env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: echo "$PR_TITLE"
  ```
