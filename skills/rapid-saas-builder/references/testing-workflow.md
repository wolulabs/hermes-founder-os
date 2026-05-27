# Testing Workflow

Use this workflow to verify the MVP before user traffic.

## Test Types

- Unit tests for logic.
- Integration tests for API/database behavior.
- UI tests for critical flows.
- Manual QA for UX states.
- Smoke tests after deploy.

## MVP Testing Checklist

- [ ] Core happy path works.
- [ ] Main form validation works.
- [ ] Empty states are useful.
- [ ] Loading states are visible.
- [ ] Error states are recoverable.
- [ ] Auth and permissions work.
- [ ] Database writes persist.
- [ ] Required integrations work.
- [ ] Mobile layout is usable.
- [ ] Production smoke test passes.

## Test Plan Format

```text
Feature:
Risk:
Test type:
Steps:
Expected result:
Status:
```

## Done Criteria

An MVP build stage is done when:

- The PRD acceptance criteria for that stage are met.
- The core path is verified.
- Known limitations are documented.
- No hidden scope was added.
- The next stage has clear inputs.
