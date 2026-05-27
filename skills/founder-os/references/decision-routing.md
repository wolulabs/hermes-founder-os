# Decision Routing

Use this guide to choose the next Hermes Agent workflow.

## Routing Table

| User Intent | Route To | Reason |
|---|---|---|
| "Is this idea good?" | validation-lab | Needs demand, pain, competitor, and scoring analysis. |
| "Who is the target user?" | validation-lab | ICP and pain must be validated before product definition. |
| "Write PRD" | prd-studio | Converts validated context into product requirements. |
| "What should MVP include?" | prd-studio | Scope and non-goals belong in product definition. |
| "Review database/schema/security" | architecture-reviewer | Technical design review. |
| "Turn this PRD into a SaaS build plan" | rapid-saas-builder | Needs a staged frontend, backend, integration, deploy, and testing pipeline. |
| "Build this feature" | build-system | Implementation planning and execution guidance. |
| "Review this UI" | ux-critic | UX friction, dashboard, onboarding, mobile, CTA review. |
| "Write landing page / SEO / content" | growth-lab | Acquisition and messaging work. |
| "Prepare launch" | launch-room | Launch checklist, announcement, monitoring. |
| "I am not sure what to do next" | founder-os | Orchestration and routing. |

## Ambiguous Requests

If a request mixes stages, split it:

- Validation before PRD.
- PRD before implementation.
- Architecture review before risky implementation.
- Rapid SaaS Builder after PRD and architecture review when the user needs an end-to-end SaaS MVP build pipeline.
- UX review before growth if conversion flow exists.
- Growth before launch messaging.

Example:

```text
User: "Validate this idea and write the landing page."
Route: validation-lab first, then growth-lab after the validation decision.
```

## Routing Output Examples

### Early Idea

```text
Recommended next workflow: validation-lab

Why:
- The ICP and pain are still assumptions.
- Building or writing copy now would likely lock in weak positioning.

Suggested next prompt:
"Validate this SaaS idea and generate VALIDATION_REPORT.md. Be brutally honest and include a Go / No-Go / Pivot recommendation."
```

### Validated Idea

```text
Recommended next workflow: prd-studio

Why:
- The validation report gives enough direction to define MVP scope.
- The next risk is scope creep, not market uncertainty.

Suggested next prompt:
"Using this validation report, generate PRD.md, TASKS.md, USER_FLOW.md, and MVP_CHECKLIST.md."
```

### Built MVP

```text
Recommended next workflow: ux-critic

Why:
- The product exists and now needs friction review before acquisition.
- UX issues can waste traffic and weaken validation data.

Suggested next prompt:
"Review this MVP and generate UX_REVIEW.md focused on onboarding friction, CTA clarity, dashboard usability, mobile usability, and conversion blockers."
```
