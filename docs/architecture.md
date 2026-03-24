# Architecture

## System overview

<!-- Provide a high-level description of the system, its purpose, and how it fits into the broader platform. -->

App-Modern is a {describe service purpose}. It exposes a REST API consumed by {consumers} and integrates with {external systems}.

## Components

<!-- List the major components of the system and their responsibilities. -->

| Component | Responsibility | Technology |
|---|---|---|
| API server | Handles HTTP requests and business logic | Node.js, Express |
| Database | Persistent data storage | PostgreSQL |
| Cache | Session and query caching | Redis |
| Message queue | Async event processing | — |

## Data flow

<!-- Describe or diagram how data flows through the system. -->

```text
Client → API Gateway → App-Modern API → PostgreSQL
                                      → Redis (cache)
                                      → Event Bus (async)
```

## External dependencies

<!-- List all external services, APIs, and infrastructure this service depends on. -->

| Dependency | Purpose | SLA | Owner |
|---|---|---|---|
| PostgreSQL | Primary data store | 99.95% | Platform team |
| Redis | Caching layer | 99.9% | Platform team |
| {External API} | {Purpose} | {SLA} | {Owner} |

## Infrastructure

<!-- Describe the deployment infrastructure: container orchestration, cloud provider, regions, etc. -->

- **Container runtime**: Kubernetes (EKS)
- **Cloud provider**: AWS
- **Regions**: us-east-1 (primary), us-west-2 (DR)
- **Image registry**: Amazon ECR

## ADR references

Architecture decisions are recorded in the `adr/` directory:

- [ADR-0001: Use template structure](adr/0001-use-template-structure.md)
