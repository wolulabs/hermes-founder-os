# AI SaaS Pipeline

This pipeline turns an approved PRD into a fast MVP build plan using AI-assisted development.

## Pipeline Overview

```text
Planning / PRD
-> Frontend Development
-> Backend Development
-> Integration
-> Deploy
-> Testing
```

## 1. Planning / PRD

Checklist:

- [ ] Read `PRD.md`.
- [ ] Read `TASKS.md` if available.
- [ ] Read `USER_FLOW.md` if available.
- [ ] Confirm MVP scope.
- [ ] Identify non-goals.
- [ ] Identify data model needs.
- [ ] Identify auth, billing, email, file upload, AI, or external integrations.
- [ ] For mobile apps, classify billing as in-app digital purchase, physical goods, real-world service, or web-only SaaS access.
- [ ] For mobile in-app digital purchases, plan Apple IAP / Google Play Billing and consider RevenueCat for entitlement management.
- [ ] Convert requirements into build stages.

Output:

- Build Summary.
- Stage checklist.
- MVP guardrails.
- Unknowns and assumptions.

## 2. Frontend Development

Checklist:

- [ ] Build layout shell.
- [ ] Build core screens.
- [ ] Build forms and validation states.
- [ ] Build loading, empty, error, and success states.
- [ ] Use mock data before backend is ready.
- [ ] Keep UI aligned with MVP user flow.

## 3. Backend Development

Checklist:

- [ ] Define data model.
- [ ] Implement core API routes or server actions.
- [ ] Add validation.
- [ ] Add auth/authorization if required.
- [ ] Implement business logic.
- [ ] Add basic logging for important failures.

## 4. Integration

Checklist:

- [ ] Connect frontend to backend.
- [ ] Replace mock data.
- [ ] Connect required third-party services.
- [ ] Add failure handling.
- [ ] Test full happy path.

## 5. Deploy

Checklist:

- [ ] Configure environment variables.
- [ ] Configure database.
- [ ] Run build.
- [ ] Deploy to target platform.
- [ ] Run smoke test.
- [ ] Confirm logs and monitoring.

## 6. Testing

Checklist:

- [ ] Test core happy path.
- [ ] Test main error states.
- [ ] Test auth and permissions.
- [ ] Test database writes.
- [ ] Test integrations.
- [ ] Test mobile/responsive UI.
- [ ] Document known limitations.

## AI-Assisted Development Rules

- Give AI one scoped task at a time.
- Include relevant PRD section and acceptance criteria.
- Ask AI to preserve existing code patterns.
- Ask AI to produce tests or verification steps.
- Review AI-generated code before merging.
- Do not let AI add extra product scope.
- Do not let AI implement a prohibited mobile external checkout flow for in-app digital purchases.
