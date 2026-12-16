# Repository Structure & Governance

A well-structured repository sets clear expectations, streamlines collaboration, and prevents the accidental commit of sensitive or unnecessary files. 

## Essential Repository Files

Every repository, particularly public or team-shared ones, should contain:

- **`README.md`**: Placed in the root directory. Explain the project's purpose, installation steps, and basic usage.
- **`LICENSE`**: Explicitly state the open-source license or proprietary nature of the code.
- **`SECURITY.md`**: Provide instructions for responsible disclosure of vulnerabilities.
- **`CONTRIBUTING.md`**: Outline guidelines for contributing, including coding standards and the environment setup.
- **`CODE_OF_CONDUCT.md`**: Set community standards for behavior.
- **`CODEOWNERS`**: Automatically request reviews from specific teams or individuals based on path changes.

## Issue and Pull Request Templates

Use `.github/ISSUE_TEMPLATE` and `.github/PULL_REQUEST_TEMPLATE.md` to standardize input:
- Create separate templates for Bug Reports and Feature Requests.
- Use GitHub Forms (YAML-based) for issue templates to enforce required fields and structured data.

## .gitignore Strategies

Keep the repository limited to build-essential files only.
- Exclude sensitive files (`.env`, `*.pem`, `credentials.json`).
- Exclude large binaries and build artifacts (`node_modules/`, `__pycache__/`, `target/`).
- Exclude local IDE configurations (`.vscode/`, `.idea/`) unless the team explicitly agrees to share them.
- Ensure the `.gitignore` covers all technologies present in the repository (e.g., Python + Node.js if using both).

## Git LFS (Large File Storage)

- Use Git LFS to track large binary assets (e.g., ML models, media, raw datasets).
- This keeps the core Git history lightweight and operations fast.

## Branching Strategy & Rulesets

- **GitHub Flow**: Prefer lightweight, branch-based workflows. Create a descriptive branch from `main`, push changes, open a PR, and merge back.
- Use **Repository Rulesets** (the modern alternative to Branch Protection Rules) to enforce policies universally across branches and tags.
  - Require linear history (block merge commits).
  - Require signed commits.
  - Require status checks to pass before merging.

## Custom Roles (Organization)

- Instead of granting blunt "Admin" vs "Write" permissions, utilize **Custom Organization Roles**.
- Create granular roles (e.g., "Release Manager," "Security Auditor") to strictly adhere to the Principle of Least Privilege.

## GitHub Projects & Issue Management

- Ditch external trackers if possible. Use **GitHub Projects** (the modern V2 boards) to track issues, PRs, and custom ideas via Kanban boards, tables, and roadmaps.
- Utilize issue sub-tasks and tasklists to break down massive epics directly in the UI.

## GitHub Pages & Deployments

When deploying static sites (React, Vue, Docusaurus, Next.js exports):
- **Do not use the legacy `gh-pages` branch deployment**. 
- ALWAYS use **GitHub Actions** for deployment. This allows your CI pipeline to build the static SSG assets natively and push them securely via GitHub's internal API.
- Enforce HTTPS and configure Custom Domains through the repository settings.
