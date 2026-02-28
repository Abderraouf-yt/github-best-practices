# Security Practices

Security must be proactive, shifting left into the repository and CI/CD pipelines. Enable GitHub's built-in security features by default.

## Built-in Security Features to Enable

1. **Dependabot**: 
   - Enable **Dependabot Alerts** to get notified of vulnerable dependencies.
   - Enable **Dependabot Security Updates** to automatically open PRs patching vulnerabilities.
2. **Secret Scanning & Push Protection**:
   - Enable Push Protection to block commits containing recognizable secrets (AWS keys, GitHub tokens, etc.).
   - Review the Secret Scanning alerts periodically.
3. **Code Scanning**:
   - Enable CodeQL or third-party Code Scanning via GitHub Actions to detect security flaws natively in the PR workflow.
4. **Private Vulnerability Reporting**:
   - Enable this feature to allow researchers to privately report issues via GitHub, streamlining the interaction inside a dedicated advisory space.

## Organization & Access Controls

- Avoid individually assigning permissions; use **GitHub Teams**.
- Organize nested teams where needed (e.g., `Engineering/Backend`).
- Ensure the organization enforces **Two-Factor Authentication (2FA)** for all members.
- If using GitHub Enterprise, configure **SAML SSO**.
- Maintain **multiple Organization Owners** (at least two) to prevent lock-out.
- Follow the Principle of Least Privilege: default repository access for the org should be `Read` or `None`.

## Secrets Management

- **NEVER** commit secrets into source control.
- Supply secrets to Actions via **GitHub Secrets** (Repository, Environment, or Organization level).
- Do not store structured data (like a large JSON `credentials.json`) as a single Secret if you only need one or two keys.
- **Rotate secrets regularly**.
- **Require reviews** for deployments to environments containing critical secrets.

## Advanced Protection

Use the **OpenSSF Scorecard** action to evaluate your repository against open-source security standards automatically and publish the results to the security dashboard.
