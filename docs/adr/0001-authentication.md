# ADR-0001: Authentication for the Widgets API

Status: Accepted
Date: 2026-12-23

## Context

The Widgets API exposes a list endpoint that must only be available to authenticated callers. The API contract needs a consistent way to declare this requirement to clients.

## Decision

Require HTTP bearer authentication for `GET /api/v1/widgets`. The OpenAPI contract declares this requirement using the `bearerAuth` security scheme. The API must reject requests with missing or invalid bearer credentials with `401 Unauthorized`.

## Considered Options

- Require bearer authentication, as specified by the approved API contract.
- Expose the endpoint publicly without authentication.

## Consequences

Clients must send a valid bearer token to list widgets. The service implementation must validate bearer credentials and return errors using the documented problem response. Token issuer, audience, and validation details must be defined in the service's runtime configuration or a follow-up decision.
