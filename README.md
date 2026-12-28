# DevSecOps CI Security Gate

![DevSecOps Security Gate](https://github.com/Charankandadi/DevSecOps-CI-Security-Gate/actions/workflows/security-gate.yml/badge.svg?branch=main)

A reusable **GitHub Actions** workflow that shifts security left by running automated checks on every push and pull request:

- **Secret Scanning (Gitleaks):** Blocks accidentally committed API keys, tokens, and credentials.
- **SAST (Bandit):** Scans Python code for common security vulnerabilities.
- **Dependency Audit (pip-audit):** Checks Python packages against known CVEs.

## How to Use in Any Repo
Copy `.github/workflows/security-gate.yml` into your repository and push to `main`. GitHub Actions will run all three security gates automatically.
