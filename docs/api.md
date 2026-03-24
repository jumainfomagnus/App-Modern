# API Reference

## Overview

App-Modern exposes a RESTful API for {describe purpose}. All endpoints require authentication unless otherwise noted.

## Base URL

| Environment | URL |
|---|---|
| Production | `https://api.{domain}/v1` |
| Staging | `https://api.staging.{domain}/v1` |
| Local | `http://localhost:3000/v1` |

## Authentication

All requests must include a valid bearer token in the `Authorization` header:

```text
Authorization: Bearer {token}
```

> **Note:** Refer to the identity service documentation for token issuance and refresh procedures.

## Endpoints

| Method | Path | Description | Auth required |
|---|---|---|---|
| `GET` | `/health` | Health check | No |
| `GET` | `/v1/resource` | List resources | Yes |
| `POST` | `/v1/resource` | Create a resource | Yes |
| `GET` | `/v1/resource/:id` | Get resource by ID | Yes |
| `PUT` | `/v1/resource/:id` | Update a resource | Yes |
| `DELETE` | `/v1/resource/:id` | Delete a resource | Yes |

## Error codes

| Status code | Meaning | Example |
|---|---|---|
| `400` | Bad request — invalid input | Missing required field |
| `401` | Unauthorized — invalid or missing token | Expired bearer token |
| `403` | Forbidden — insufficient permissions | Role lacks access |
| `404` | Not found — resource does not exist | Invalid resource ID |
| `429` | Too many requests — rate limit exceeded | Retry after `Retry-After` header value |
| `500` | Internal server error | Unexpected failure |

## Rate limiting

- **Default limit**: 100 requests per minute per API key
- **Burst limit**: 20 requests per second
- Rate limit headers are included in every response: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
