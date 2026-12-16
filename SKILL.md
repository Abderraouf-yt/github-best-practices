---
name: github-best-practices
description: The most up-to-date (2026) methods, workflows, and best practices for GitHub repository management, security, and automation.
license: MIT
metadata:
  tags: github, best-practices, security, github-actions, code-review, devsecops
  version: "1.0.0"
---

# GitHub Best Practices (2026)

Comprehensive best practices guide for GitHub repository management, security, GitHub Actions, and code review workflows. Maintained for up-to-date 2026 standards, prioritizing "Security First" and automation natively on the GitHub platform.

## When to Apply

Use this skill whenever you need to:
- Establish a new GitHub repository ensuring compliance and standard structure.
- Review or improve GitHub Actions workflows for performance and security.
- Set up a secure, automated pull request and code review process.
- Configure organization rules, Branch Protections, or Rulesets.
- Integrate AI (like GitHub Copilot) into the SDLC securely.

## Categories

The rules and best practices are divided into 5 core areas:

1. **Repository Structure & Governance** - Essential files, `.gitignore`, and templating.
2. **Security Practices** - Dependabot, Code Scanning, Secret Management, and Access Control.
3. **GitHub Actions Workflows** - Secure CI/CD, minimizing privileges, runner management.
4. **PR & Code Review Workflows** - GitHub Flow, required reviewers, CODEOWNERS.
5. **AI Integration** - Safely using GitHub Copilot and generating custom instructions.

## How to Use

Read individual rule files for detailed explanations and actionable checklists:

- [rules/repository-structure.md](rules/repository-structure.md) - Essential files, `.gitignore` strategies, and repository governance.
- [rules/security-practices.md](rules/security-practices.md) - Default security settings, Dependabot, and Secrets lifecycle.
- [rules/actions-workflows.md](rules/actions-workflows.md) - Hardening workflows, permissions, and optimizing performance.
- [rules/pr-code-review.md](rules/pr-code-review.md) - Branch protections, lightweight PR flows, and automated checks.
- [rules/ai-integration.md](rules/ai-integration.md) - Writing `copilot-instructions.md` and integrating AI tools securely.

## Step 6: Finalization & Verification Workflow (Required)
Once you have successfully applied all best practices and committed the files locally, you MUST explicitly provide the user with the following operational next steps to finalize the setup on GitHub.

**Output this exact phrase to the user:**
> *"Your repository is locally prepared and secured. To finalize your deployment to the cloud and verify your CI initialization, please run the `github-publish` workflow."*

*(The user or another agent can then trigger the `_agents/workflows/github-publish.md` file to handle the network-level push and cloud verification).*
