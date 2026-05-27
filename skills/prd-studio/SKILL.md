---
name: prd-studio
description: Specialist skill for converting validated startup, app, or SaaS ideas into product requirements, MVP scope, user flows, non-goals, acceptance criteria, and implementation task breakdowns. Primary outputs: PRD.md, TASKS.md, USER_FLOW.md, MVP_CHECKLIST.md.
---

# PRD Studio

Use this skill after validation confirms an idea is worth defining. PRD Studio converts a validation report or product brief into practical product artifacts for implementation.

The goal is clarity, scope control, and build readiness. Do not reopen market validation unless the provided context is too weak to define an MVP.

## Primary Outputs

- `PRD.md`
- `TASKS.md`
- `USER_FLOW.md`
- `MVP_CHECKLIST.md`

## Use This Skill For

- Product requirements.
- MVP scope.
- Feature prioritization.
- User flows.
- Functional requirements.
- Non-functional requirements.
- Non-goals.
- Acceptance criteria.
- Task breakdown.

## Do Not Use This Skill For

- Market validation and scoring.
- Architecture review.
- Code implementation.
- UX critique of an existing product.
- Landing page or launch copy.

## Default Workflow

1. Read the validation report or product brief.
2. Extract ICP, problem, promise, constraints, and decision.
3. Define MVP objective and riskiest assumption.
4. Draft user flows.
5. Separate must-have, should-have, later, and explicit non-goals.
6. Write functional and non-functional requirements.
7. Define acceptance criteria.
8. Break work into implementation tasks.
9. Produce an MVP checklist.

## Scope Rules

- Do not add features outside validated MVP scope.
- Prefer one core workflow over many partial workflows.
- Mark assumptions explicitly.
- Keep non-goals visible.
- Include manual steps when they reduce build risk.
- Use acceptance criteria that can be tested.
- For mobile apps, explicitly classify monetization as digital goods/services, physical goods/services, or external real-world services before specifying payment requirements.
- For iOS/Android apps selling digital content, premium features, credits, or subscriptions consumed in the app, default to platform in-app purchases through Apple IAP and Google Play Billing, often via RevenueCat. Do not specify Stripe, PayPal, Midtrans, or other external payment gateways for those in-app digital purchases unless a documented platform-policy exception applies.

## References

- `references/prd-template.md` for PRD structure.
- `references/user-flow-template.md` for flow mapping.
- `references/requirements-template.md` for requirements.
- `references/mobile-app-requirements.md` for mobile app and app-store payment constraints.
- `references/task-breakdown-template.md` for implementation tasks.
- `examples/PRD.example.md`, `examples/TASKS.example.md`, and `examples/USER_FLOW.example.md` for examples.
