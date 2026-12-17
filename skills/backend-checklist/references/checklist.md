# Backend Production Checklist

## Code quality and local guardrails
- [ ] Use linters and formatters (for example ESLint and Prettier).
- [ ] Fix all typecheck and lint errors. Do not skip, suppress, or ignore them unless the rule is wrong and the reason is documented.
- [ ] Keep strict type checking enabled.
- [ ] Keep dependencies current, remove unused packages, and scan for secrets and known vulnerabilities in CI.
- [ ] Add pre-commit hooks (Husky or similar) to run formatting, lint, typecheck, and tests.
- [ ] Keep hooks fast; run the full suite in CI.

## Architecture
- [ ] Separate concerns: routers/controllers, services/domain logic, data access, schemas/DTOs, config, and tests.
- [ ] Keep HTTP details out of domain logic.
- [ ] Validate at the boundary and pass typed data inward.
- [ ] Use dependency injection where it improves testability.
- [ ] Keep processes stateless; store sessions, uploads, and jobs in shared backing services, not on local disk.
- [ ] Build immutable, versioned artifacts; keep build, release, and runtime config separate.
- [ ] Keep development, staging, and production close in tools and configuration.
- [ ] Use creational, structural, and behavioral design patterns only when they remove real complexity.

## API design and validation
- [ ] Validate every request input: params, query, body, headers, cookies, and files. Use Zod or an equivalent.
- [ ] Reject unknown fields or strip them deliberately.
- [ ] Check `Content-Type` and charset; reject unsupported media types and malformed encoding.
- [ ] Allowlist readable and writable fields per role to prevent mass assignment and excessive data exposure.
- [ ] Add payload size limits and file upload validation (type, size, content).
- [ ] Return consistent structured responses and a stable error format.
- [ ] Use correct HTTP status codes.
- [ ] Paginate list endpoints (cursor or offset) with maximum limits; validate filters and sorting.
- [ ] Require a stable sort order for pagination and set maximum page sizes and request quotas.
- [ ] Version the API and deprecate intentionally.
- [ ] Keep an API inventory and retire undocumented, unused, or deprecated endpoints on a schedule.
- [ ] Keep OpenAPI documentation in sync with the implementation and add contract tests.
- [ ] Document the API with OpenAPI/Swagger and the code with JSDoc/TSDoc.
- [ ] Include authentication, error shapes, pagination, and examples in the API docs.

## Security
- [ ] Implement authentication and authorization, including object-level access checks.
- [ ] Validate tokens fully: signature, algorithm, issuer, audience, expiry, and scopes or roles; support revocation and key rotation.
- [ ] Enforce function-level and object-property-level authorization with deny-by-default checks, including admin and service-to-service routes.
- [ ] Hash passwords with a strong algorithm (bcrypt or argon2) and handle sessions/tokens securely.
- [ ] Store secrets in environment variables or a secret manager; never commit them.
- [ ] Validate required environment variables at startup.
- [ ] Configure CORS with an explicit allowlist, not wildcard origins in production.
- [ ] Add rate limiting and return rate-limit headers; return 429 with `Retry-After` and apply limits per user, IP, and API key.
- [ ] Add abuse and bot protection for sensitive flows such as signup, login, checkout, password reset, and comments.
- [ ] Add security headers, HTTPS, and secure cookie flags, including HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy`, and `Permissions-Policy`.
- [ ] Protect against common OWASP risks: injection, XSS, CSRF where relevant, SSRF, insecure deserialization, and IDOR.
- [ ] Protect against the OWASP API Security Top 10: broken object-level authorization, broken authentication, object property authorization, unrestricted resource consumption, broken function-level authorization, sensitive business flows, SSRF, misconfiguration, improper inventory management, and unsafe third-party API use.
- [ ] Encrypt sensitive data at rest; classify data and define retention and deletion rules.
- [ ] Validate responses from third-party APIs and limit outbound network destinations.
- [ ] Verify webhook signatures and use constant-time comparison where needed.
- [ ] Scan dependencies and container images; pin versions, use lockfiles, and keep patches current.
- [ ] Rotate secrets and signing keys; document emergency rotation.
- [ ] Never log secrets, tokens, passwords, or personal data, and keep them out of client bundles, URLs, and error messages.

## Data and persistence
- [ ] Use migrations; never change the production schema by hand.
- [ ] Make migrations reversible and safe for rolling deploys; back up before destructive changes.
- [ ] Use transactions for multi-step writes.
- [ ] Add indexes for real query patterns and avoid N+1 queries.
- [ ] Configure connection pooling and query timeouts.
- [ ] Define backup and restore procedures, set recovery targets (RPO/RTO), and test restores regularly.
- [ ] Handle concurrency and unique constraints; use optimistic locking or idempotency keys where needed.
- [ ] Store timestamps in UTC and return ISO 8601 values.
- [ ] Delete or anonymize data according to a retention policy.
- [ ] Scope every query by tenant or owner where the data model requires it.

## Caching and performance
- [ ] Add in-memory or Redis caching only when a measured need exists.
- [ ] Define TTLs, invalidation rules, and key names.
- [ ] Protect against cache stampede and stale data.
- [ ] Set cache headers and compression where appropriate.
- [ ] Use HTTP cache headers (`Cache-Control`, `ETag`/`If-None-Match`) and a CDN for static assets where useful.
- [ ] Check slow queries and response payload sizes.
- [ ] Monitor cache hit rate and error rate; add backpressure and concurrency limits for expensive work.

## Reliability
- [ ] Separate liveness and readiness checks; return 503 when not ready and never expose secrets in health output.
- [ ] On shutdown, fail readiness first, drain requests, and close connections cleanly.
- [ ] Set timeouts, bounded retries with backoff, and circuit breakers for external calls.
- [ ] Use idempotency keys for retryable writes.
- [ ] Make background jobs idempotent; monitor queue depth, retries, and dead letters.
- [ ] Set proxy and app limits for headers, body size, and request timeouts.
- [ ] Document a degraded mode that disables non-critical features under load or dependency failure.
- [ ] Return clear error messages without leaking internals.

## Logging, monitoring, and errors
- [ ] Use structured logs with levels.
- [ ] Write audit logs for sensitive actions (login, role changes, payments, deletions) with actor, action, time, and outcome.
- [ ] Add request IDs or correlation IDs.
- [ ] Centralize error handling with clear messages and correct status codes.
- [ ] Use error monitoring (for example Sentry) with release and environment context.
- [ ] Define SLIs and SLOs for availability, latency, and error rate; set an error budget policy.
- [ ] Add metrics and tracing, alert on user-facing symptoms, and link alerts to runbooks.
- [ ] Include release/version and trace context in logs and errors.
- [ ] Avoid noisy logs and personal data; set log retention and access controls.

## Testing
- [ ] Add unit tests for domain logic.
- [ ] Add integration tests for API and database behavior.
- [ ] Add end-to-end tests for critical user flows.
- [ ] Add security tests for authentication and validation.
- [ ] Add load tests for critical endpoints when scale matters.
- [ ] Isolate test data and make tests deterministic.
- [ ] Cover error paths, not only happy paths.
- [ ] Test 401/403 responses, tenant boundaries, mass assignment, rate limits, and token expiry.
- [ ] Add contract tests for the API and signature/replay tests for webhooks.
- [ ] Run end-to-end tests against a deployed preview or staging environment; test migrations and rollback.
- [ ] Test dependency failures, timeouts, and retries.
- [ ] Run a vulnerability scan or DAST against a test environment.

## CI/CD and deployment
- [ ] CI runs install, format check, lint, typecheck, tests, build, migration checks, secret scanning, and dependency auditing; add SAST/DAST where available.
- [ ] Deploy through CI or another documented method; add preview/staging environments when useful.
- [ ] Protect production with least-privilege deploy credentials and required reviews.
- [ ] Use zero-downtime or rolling deploys with health checks.
- [ ] Run migrations safely during deploy.
- [ ] Add a rollback plan and a post-deploy smoke check.
- [ ] Keep the lockfile committed, pin versions, and use reproducible builds.
- [ ] Keep infrastructure and environment configuration in version control.
- [ ] Ensure preview environments do not use production secrets or data.

## Tooling, documentation, and skills
- [ ] Run Ponytail Audit (`ponytail-audit`) on the repo or target area and use its ranked findings for bugs, security risks, scale issues, missing tests, slow paths, and code to simplify; verify each finding before changing code.
- [ ] If Ponytail Audit is missing, tell the user to install it with `npx skills add DietrichGebert/ponytail --skill ponytail-audit`.
- [ ] Set up relevant Matt Pocock skills and tell the user which ones to use.
- [ ] Check for needed MCP servers and skills for used services and packages (for example Vercel, Cloudflare, better-auth, or Prisma).
- [ ] Use framework/package docs and skills that match the installed versions.
- [ ] Document local setup, environment variables, and common commands; include an `.env.example` with no secret values.
- [ ] Document service ownership, architecture, trust boundaries, and external dependencies.
- [ ] Document incident response, rollback, and secret rotation steps.

## Standards and references

- OWASP API Security Top 10 2023: https://owasp.org/API-Security/editions/2023/en/0x11-t10
- OWASP ASVS 5.0: https://owasp.org/www-project-application-security-verification-standard/
- The Twelve-Factor App: https://12factor.net/
- Agent Skills specification: https://agentskills.io/specification
