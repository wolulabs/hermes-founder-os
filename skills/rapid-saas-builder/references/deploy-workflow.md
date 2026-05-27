# Deploy Workflow

Use this workflow to prepare and ship the MVP safely.

## Inputs

- Deployment target
- Environment variables
- Database connection
- Build command
- Test command
- Domain requirements

## Checklist

- [ ] Confirm deploy target.
- [ ] Configure environment variables.
- [ ] Configure database and migrations.
- [ ] Configure storage if needed.
- [ ] Configure auth callback URLs if needed.
- [ ] Run build locally.
- [ ] Run tests locally.
- [ ] Deploy.
- [ ] Run smoke test in production.
- [ ] Check logs.
- [ ] Document rollback path.

## Deployment Plan Format

```text
Platform:
Build command:
Test command:
Environment variables:
Database:
Pre-deploy checks:
Post-deploy smoke tests:
Rollback:
```

## Guardrails

- Do not automate complex CI/CD before launch needs it.
- Do not add staging infrastructure unless the risk justifies it.
- Always verify core flow after deploy.
- Keep rollback simple.
