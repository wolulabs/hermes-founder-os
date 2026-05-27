# Implementation Workflow

## Before Coding

1. Read the relevant PRD and tasks.
2. Inspect existing code structure.
3. Identify the smallest coherent implementation unit.
4. Note assumptions.
5. Decide tests or verification steps.
6. For mobile payment work, confirm the PRD and architecture review approve the payment route before coding.

## During Coding

- Touch only relevant files.
- Preserve existing style.
- Prefer local helpers over global abstractions.
- Keep commits/changes logically grouped.
- Update documentation only if behavior or usage changes.

## After Coding

Report:

- What changed.
- Files touched.
- Tests run.
- Verification result.
- Known limitations.
- Next recommended task.

## Phase Boundary Template

```text
Phase:
Goal:
Included:
Excluded:
Assumptions:
Verification:
```

## Mobile Payment Implementation Stop Rule

Stop and ask for PRD / architecture clarification when:

- A mobile app asks for paid digital subscriptions, credits, premium features, or AI usage.
- The requested implementation uses external checkout inside the app.
- There is no mention of Apple IAP, Google Play Billing, RevenueCat, restore purchases, or entitlement checks.
