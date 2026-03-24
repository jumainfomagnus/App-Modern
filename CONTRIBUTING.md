# Contributing to App-Modern

Thank you for contributing. Follow the guidelines below to maintain code quality and consistency across the project.

---

## Branch naming conventions

Use the following prefixes for all branches:

| Prefix | Purpose | Example |
|---|---|---|
| `feature/` | New features or enhancements | `feature/add-user-auth` |
| `fix/` | Bug fixes | `fix/null-pointer-on-login` |
| `chore/` | Maintenance, refactoring, dependencies | `chore/update-node-20` |
| `release/` | Release preparation | `release/v1.2.0` |
| `hotfix/` | Critical production fixes | `hotfix/payment-timeout` |

> **Important:** All branches must target `main` via pull request. Direct pushes to `main` are blocked.

## Pull request process

1. Create a branch from `main` using the naming conventions above.
2. Make changes and commit with descriptive messages.
3. Push the branch and open a pull request against `main`.
4. Fill out the pull request template completely.
5. Ensure all CI status checks pass (lint, test, build, dependency review).
6. Request review from the appropriate code owners.
7. Address all review comments and resolve conversations.
8. Squash-merge after receiving the required approvals.

## Commit message format

Use clear, imperative-mood commit messages:

```text
feat: add JWT authentication middleware
fix: resolve null pointer in user profile handler
chore: update eslint to v9
docs: add API rate limiting section to api.md
```

## Code review expectations

- Respond to review feedback within **2 business days**.
- All conversations must be resolved before merging.
- At least **2 approving reviews** are required (1 must be from a code owner).
- Stale approvals are dismissed when new commits are pushed.

## Coding standards

- Follow the project's ESLint and Prettier configurations.
- Maintain ≥80% line coverage for unit tests.
- Do not introduce new lint warnings or errors.
- Keep functions focused and under 50 lines where practical.

## Local development

1. Install dependencies:

   ```bash
   npm ci
   ```

2. Start dependencies (database, cache):

   ```bash
   docker compose up -d
   ```

3. Run linting:

   ```bash
   npm run lint
   ```

4. Run tests:

   ```bash
   npm test
   ```

## Reporting issues

- Use the **Bug report** issue template for defects.
- Use the **Feature request** issue template for enhancements.
- Check existing issues before creating duplicates.
