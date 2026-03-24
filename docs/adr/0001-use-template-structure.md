# ADR-0001: Use application repository template structure

## Status

Accepted

## Context

The team needs a consistent repository structure for new application services. Without standardization, each service uses different directory layouts, CI configurations, and documentation patterns, increasing onboarding time and maintenance burden.

## Decision

Adopt the application repository template defined in the organization's best practices repository. All new application repositories are created from this template, which includes:

- Pre-configured CI/CD workflows (lint, test, build, deploy)
- CodeQL and dependency review for security scanning
- Standard directory structure (`src/`, `tests/`, `docs/`)
- Operational documentation stubs (architecture, API, runbook)
- CODEOWNERS with team-based ownership
- Branch protection and environment configuration guidance

## Consequences

### Positive

- New services start with a complete, production-ready foundation.
- Onboarding time for new team members is reduced.
- Security scanning and dependency review are enabled from day one.
- Consistent structure simplifies cross-team code review.

### Negative

- Template updates require manual propagation to existing repositories.
- Teams with unique requirements may need to diverge from the template.
- The template encodes technology opinions (Node.js, Docker, Helm) that may not fit all services.
