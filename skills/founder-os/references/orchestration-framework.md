# Orchestration Framework

Founder OS exists to keep Hermes Agent workflows modular. It should reduce noise, preserve decisions, and prevent each stage from re-litigating everything that came before.

## Stage Map

| Stage | Channel / Skill | Main Question | Main Output |
|---|---|---|---|
| Raw idea | venture-lab | What is the opportunity? | Idea brief |
| Validation | validation-lab | Is this worth pursuing? | VALIDATION_REPORT.md |
| Product definition | prd-studio | What exactly should be built? | PRD.md, TASKS.md, USER_FLOW.md |
| Technical review | architecture-reviewer | Is the design technically sound? | ARCHITECTURE_REVIEW.md |
| SaaS build pipeline | rapid-saas-builder | How do we turn the PRD into a fast MVP build? | Frontend, backend, integration, deploy, and testing plan |
| Implementation support | build-system | How should we code, debug, test, or refactor safely? | Implementation plan, code tasks, tests |
| UX review | ux-critic | Where will users get stuck? | UX_REVIEW.md |
| Growth | growth-lab | How will users find and understand it? | LANDING_PAGE_COPY.md, SEO_PLAN.md |
| Launch | launch-room | Are we ready to ship and learn? | LAUNCH_CHECKLIST.md |

## Orchestration Principles

- Route work to one primary specialist at a time.
- Keep each stage output artifact-based.
- Prefer short handoff briefs over long pasted histories.
- Preserve validated constraints.
- Escalate uncertainty instead of hiding it.
- Prevent later stages from adding features outside MVP scope.
- Separate strategic decisions from execution details.

## Handoff Brief Template

```markdown
# Handoff Brief

## Current Stage
[stage]

## Objective
[what the next skill should accomplish]

## Product Context
- Idea:
- ICP:
- Pain:
- Differentiation:
- Constraints:

## Evidence
- Validated:
- Assumptions:
- Unknowns:

## Decisions Already Made
- [decision]

## Do Not Reopen Unless Necessary
- [topic]

## Required Output
- [artifact]
```

## Context Pollution Warnings

Watch for:

- Raw brainstorming pasted into implementation.
- Competitor lists copied into code tasks.
- PRD discussions mixed with marketing slogans.
- Launch copy written before positioning is validated.
- Architecture or build pipeline designed before MVP scope is fixed.
- UX review expanding scope instead of reducing friction.

## Decision Cadence

At the end of each stage, produce:

- Decision made.
- Evidence behind it.
- Open risks.
- Next skill/channel.
- Exact next prompt.

## Compact Summary Pattern

When summarizing a long thread, use:

```text
One-line idea:
Current stage:
Target ICP:
Validated evidence:
Unvalidated assumptions:
MVP boundary:
Known risks:
Next artifact:
Recommended skill:
```
