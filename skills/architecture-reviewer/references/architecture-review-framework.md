# Architecture Review Framework

## Stage Fit

Validation stage:

- Landing page, form, manual workflow, spreadsheet, simple database.

MVP stage:

- Monolith or modular monolith.
- Managed database.
- Managed auth.
- One or two critical integrations.
- Basic observability.

Growth stage:

- Role-based access.
- Background jobs.
- Caching.
- Analytics pipeline.
- More robust compliance.

## Review Questions

- Does the design support the PRD without extra scope?
- What can remain manual?
- Which dependencies are risky?
- If this is a mobile app, does the payment architecture comply with App Store and Google Play rules for in-app digital purchases?
- What data must be protected?
- What breaks at 10, 100, and 1,000 users?
- What is overbuilt for the current stage?

## Output Item Format

```text
Issue:
Risk:
Recommendation:
Priority:
```
