# Operational Runbook

## Service overview

| Property | Value |
|---|---|
| Service name | App-Modern |
| Owner team | {team} |
| On-call rotation | {link to PagerDuty/Opsgenie schedule} |
| Deployment frequency | Continuous to staging; release-gated to production |
| SLA | 99.9% uptime |

## Health checks

| Endpoint | Expected status | Frequency |
|---|---|---|
| `/health` | `200 OK` | Every 30 seconds |
| `/health/ready` | `200 OK` | Every 30 seconds |
| `/health/live` | `200 OK` | Every 10 seconds |

```bash
curl -f https://api.{domain}/health
```

## Common issues and fixes

### High latency on API responses

1. Check Redis connectivity — cache misses cause database round-trips.
2. Review recent deployments for regression.
3. Check database connection pool utilization.
4. Scale horizontally if CPU/memory thresholds are exceeded.

### Database connection pool exhausted

1. Check current connections: query `pg_stat_activity`.
2. Restart pods to release stale connections.
3. Increase `DB_POOL_SIZE` environment variable if sustained load.

### Out of memory (OOM) kills

1. Check container memory limits in Helm values.
2. Profile the application for memory leaks.
3. Increase memory limits temporarily while investigating.

## Scaling procedures

### Horizontal scaling

```bash
kubectl scale deployment app-modern --replicas=5 -n production
```

### Vertical scaling

Update resource limits in `chart/values.yaml` and deploy:

```yaml
resources:
  requests:
    cpu: 500m
    memory: 512Mi
  limits:
    cpu: 1000m
    memory: 1Gi
```

## Incident response

1. Acknowledge the alert in the on-call tool.
2. Check service health endpoints.
3. Review recent deployments and commits.
4. If a recent deployment caused the issue, initiate rollback.
5. Communicate status in the incident channel.
6. Write a post-incident review within 48 hours.

## Rollback procedure

### Automated rollback (CI/CD)

Production deployment failures trigger automatic rollback via the `cd-production.yml` workflow.

### Manual rollback

```bash
helm rollback app-modern 0 --namespace production --wait
```

> **Warning:** Manual rollbacks bypass the approval gate. Notify the release manager and document the reason in the incident channel.
