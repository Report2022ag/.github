# Security Policy

## Supported Versions

We support the `main` (or `master`) branch and the most recently tagged release.
Security patches are back-ported only to the current production release.

## Reporting a Vulnerability

**Do NOT open a public GitHub issue for security vulnerabilities.**

Please email **security@agentire.com** with:
- A description of the vulnerability
- Steps to reproduce (proof of concept if possible)
- The commit SHA or release tag affected
- Your disclosure timeline expectations

We will acknowledge receipt within 24 hours and provide a status update within
72 hours. Critical vulnerabilities will receive a patch within 7 days.

## Scope

In scope:
- All code in this repository
- Deployed production instances
- Any service that processes PII, PCI, or financial transaction data

Out of scope:
- Denial-of-service attacks against non-production environments
- Social engineering of Agentire staff
- Physical attacks
- Vulnerabilities in third-party dependencies that are already publicly disclosed
  (please file a PR bumping the dependency instead)

## Hall of Fame

We recognize responsible disclosures in our `SECURITY-ACKNOWLEDGEMENTS.md`
(with your permission).

## Compliance

This codebase is part of an ecosystem targeting SOC 2 Type II and PCI-DSS
Level 1 certification. Security-relevant changes must pass:

- Static analysis (CodeQL, Bandit/ESLint security rules)
- Dependency audit (Dependabot + `npm audit`/`pip-audit`)
- Secret scanning (GitHub push protection + TruffleHog in CI)
- Code review by a CODEOWNER
