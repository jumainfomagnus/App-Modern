# App-Modern

<!-- Badges -->
![CI Status](https://github.com/{org}/App-Modern/actions/workflows/ci.yml/badge.svg?branch=main)
![License](https://img.shields.io/github/license/{org}/App-Modern)

Application repository template for microservices, APIs, and web applications.

---

## Overview

App-Modern is a containerized application built with Node.js. This repository follows the [application repository template](https://github.com/{org}/github-best-practices-templates/blob/main/templates/application-repository.md) and includes pre-configured CI/CD workflows, security scanning, and operational documentation.

### Key features

- Automated CI pipeline with linting, testing, and container image scanning
- Continuous deployment to staging (on merge to `main`) and production (on release)
- GitHub Advanced Security (GHAS) with CodeQL and dependency review
- Structured operational runbook and architecture decision records

## Prerequisites

- [Node.js](https://nodejs.org/) v20 or later
- [Docker](https://www.docker.com/) v24 or later
- [Docker Compose](https://docs.docker.com/compose/) v2 or later
- [Helm](https://helm.sh/) v3 (for Kubernetes deployments)
- Access to the container registry configured in your environment

## Quick start

1. Clone the repository:

   ```bash
   git clone https://github.com/{org}/App-Modern.git
   cd App-Modern
   ```

2. Install dependencies:

   ```bash
   npm ci
   ```

3. Start the local development environment:

   ```bash
   docker compose up -d
   ```

4. Run the test suite:

   ```bash
   npm test
   ```

5. Access the application at `http://localhost:3000`.

## Architecture

Refer to [docs/architecture.md](docs/architecture.md) for system design, component diagrams, and data flow documentation.

## Environment variables

| Variable | Description | Default | Required |
|---|---|---|---|
| `NODE_ENV` | Runtime environment | `development` | Yes |
| `PORT` | Application listen port | `3000` | No |
| `DATABASE_URL` | PostgreSQL connection string | — | Yes |
| `REDIS_URL` | Redis connection string | — | No |
| `LOG_LEVEL` | Logging verbosity | `info` | No |

> **Note:** Never commit `.env` files to source control. Use repository or environment secrets for CI/CD values.

## Deployment

- **Staging**: Automatic on merge to `main`. See [`.github/workflows/cd-staging.yml`](.github/workflows/cd-staging.yml).
- **Production**: Triggered by a published release matching `v*.*.*`. Requires manual approval. See [`.github/workflows/cd-production.yml`](.github/workflows/cd-production.yml).

Refer to [docs/runbook.md](docs/runbook.md) for operational procedures, health checks, and rollback steps.

## API documentation

See [docs/api.md](docs/api.md) for endpoint reference, authentication, and error codes.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for branch naming conventions, pull request process, and code review expectations.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
