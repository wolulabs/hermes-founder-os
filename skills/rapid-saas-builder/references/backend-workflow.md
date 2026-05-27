# Backend Workflow

Use this workflow to create the minimum backend needed for the PRD.

## Inputs

- `PRD.md`
- `TASKS.md`
- `ARCHITECTURE_REVIEW.md`
- Database choice
- Auth requirements
- Integration requirements

## Checklist

- [ ] Identify core entities.
- [ ] Define database schema.
- [ ] Add migrations or schema files.
- [ ] Implement core create/read/update/delete paths required by MVP.
- [ ] Add server-side validation.
- [ ] Add authentication if required.
- [ ] Add authorization checks for user-owned data.
- [ ] Add error handling.
- [ ] Add basic logs for failed critical actions.
- [ ] Add tests for business logic or API behavior.

## API Plan Format

```text
Endpoint / Action:
Purpose:
Input:
Output:
Auth:
Validation:
Failure cases:
Acceptance:
```

## Backend Guardrails

- Do not create microservices for an MVP.
- Do not build admin panels unless required.
- Do not build complex RBAC unless required.
- Do not optimize for large scale before usage exists.
- Prefer managed services where they reduce maintenance.
