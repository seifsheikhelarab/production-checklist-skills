---
name: backend-checklist
description: Reviews, builds, and hardens backend APIs and services against a production-readiness checklist. Use when creating, auditing, or shipping backend code, including architecture, validation, security, data access, caching, testing, CI/CD, observability, and monitoring.
---

# Backend Production Checklist

## Purpose

Use this skill to review a backend project and close production gaps. The full checklist lives in `references/checklist.md`.

## When to use

- Building a new backend API or service.
- Reviewing an existing backend before release.
- Investigating production readiness, security, or reliability gaps.
- Setting up linting, hooks, CI, documentation, or monitoring.

## Workflow

1. **Map the project.** Identify the stack, entry points, routes, data layer, config, tests, and deployment method.
2. **Check available tooling.** Look for relevant skills and MCP servers for the framework, packages, and services in use (for example Matt Pocock skills, Vercel, Cloudflare, better-auth, Prisma).
3. **Run Ponytail Audit when available.** Use the `ponytail-audit` skill on the repo or target area. Fold its ranked findings for bugs, security, scale, missing tests, slow paths, and code to cut into the review. It reports findings only and does not change code. If it is missing, tell the user to install it with `npx skills add DietrichGebert/ponytail --skill ponytail-audit`.
4. **Read the checklist.** Open [references/checklist.md](references/checklist.md) and load only the sections that apply to the task.
5. **Run the review.** Mark each item as pass, fail, not applicable, or needs verification.
6. **Fix in small batches.** Prefer existing conventions and libraries over new dependencies.
7. **Verify.** Run format check, lint, typecheck, tests, build, and migration checks where available.
8. **Report.** List what changed, what passed, what failed, and what still needs manual verification.

## Checklist sections

The reference covers: code quality and local guardrails; architecture; API design and validation; security; data and persistence; caching and performance; reliability; logging, monitoring, and errors; testing; CI/CD and deployment; tooling, documentation, and skills.

## Verification

- Run the project's format check, lint, typecheck, test, and build commands.
- Start the app and test the health endpoint and one critical API flow when possible.
- Confirm error responses use the expected status code and shape.
- Check that secrets and sensitive values do not appear in logs or responses.
- If a check cannot run, say so and explain what remains unverified.

## Report format

1. **Changed:** files and fixes made.
2. **Passed:** checks that ran and passed.
3. **Failed or blocked:** checks that failed and why.
4. **Not verified:** items that need manual review or an unavailable service.
5. **Follow-ups:** remaining gaps, ordered by risk.

## Pitfalls

- Do not add caching, queues, or design patterns without a concrete need.
- Do not hide lint or type errors with ignores or `any`.
- Do not trust client-side validation; validate every request on the server.
- Do not use wildcard CORS or log secrets in production.
- Do not add broad changes outside the requested scope.
