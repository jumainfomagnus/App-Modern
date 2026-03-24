# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| Latest release | Yes |
| Previous minor | Yes |
| Older versions | No |

> **Important:** Only the two most recent minor versions receive security patches. Upgrade to a supported version before reporting vulnerabilities.

## Reporting a vulnerability

**Do not open a public issue for security vulnerabilities.**

1. Navigate to the repository's **Security** tab on GitHub.
2. Click **Report a vulnerability** to create a private security advisory.
3. Provide:
   - A description of the vulnerability
   - Steps to reproduce the issue
   - Affected versions
   - Potential impact assessment
   - Suggested fix (if available)

Alternatively, email the security team at `security@{org}.com` with the details above.

## Disclosure policy

- The security team acknowledges receipt within **2 business days**.
- An initial assessment is provided within **5 business days**.
- Critical vulnerabilities are patched within **7 calendar days** of confirmation.
- High-severity vulnerabilities are patched within **30 calendar days**.
- A public advisory is published after the fix is released.

## Security measures in this repository

- **Secret scanning** with push protection is enabled.
- **CodeQL analysis** runs on every pull request and weekly on `main`.
- **Dependency review** blocks pull requests introducing high or critical vulnerabilities.
- **Dependabot** monitors dependencies for known vulnerabilities.
- **Branch protection** enforces code review and status checks before merging.
