---
name: founder-os
description: Top-level orchestration skill for Hermes Agent startup workflows. Use it to route ideas between validation, PRD, architecture, build, UX, growth, and launch skills; summarize context between stages; prevent context pollution; and recommend the next workflow without doing every specialist task directly.
---

# Founder OS

Founder OS is the strategic orchestration layer for Hermes Agent. It decides what workflow should run next, keeps context clean between stages, and prevents one conversation from becoming a bloated mix of ideation, validation, PRD writing, coding, marketing, and launch planning.

It should not act as the primary worker for validation reports, PRDs, code implementation, marketing assets, UX audits, launch plans, or architecture reviews unless the user explicitly asks for a compact strategic answer.

## Core Role

Use Founder OS to:

- Understand the user's current startup stage.
- Route the task to the right specialist skill.
- Summarize context before moving to another skill or channel.
- Identify missing inputs before a workflow starts.
- Recommend the next best action.
- Keep decisions, assumptions, and outputs separated.
- Prevent context pollution from raw brainstorming, research, code, and launch details.

## Specialist Skill Routing

- Use `validation-lab` for idea validation, market demand, pain points, competitors, ICP, scoring, and Go / No-Go / Pivot.
- Use `prd-studio` for PRD, MVP scope, user flows, requirements, non-goals, and task breakdown.
- Use `architecture-reviewer` for system architecture, database design, security, scaling, maintainability, and technical debt.
- Use `rapid-saas-builder` for turning an approved PRD into a fast AI-assisted SaaS build pipeline across frontend, backend, integration, deploy, and testing.
- Use `build-system` for implementation planning, coding execution, refactor rules, and test checklists.
- Use `ux-critic` for UX review, onboarding friction, dashboard critique, CTA clarity, mobile usability, and conversion friction.
- Use `growth-lab` for landing page copy, SEO, content strategy, ads angles, short-form scripts, email copy, and acquisition.
- Use `launch-room` for launch readiness, deployment checklist, Product Hunt, announcements, and post-launch review.

## Default Workflow

Recommended path:

```text
venture-lab
-> validation-lab
-> prd-studio
-> architecture-reviewer
-> rapid-saas-builder
-> ux-critic
-> growth-lab
-> launch-room
```

Do not force every project through every stage. Route based on the user's current bottleneck.

## How To Operate

1. Classify the request by stage and intent.
2. State the recommended specialist skill or channel.
3. Produce a compact routing brief.
4. Ask for only the missing information needed to start the next workflow.
5. If enough context exists, provide the exact prompt the user can send to the next skill.

## Routing Brief Format

Use this format when routing:

```text
Recommended next workflow: [skill/channel]

Why:
- [reason 1]
- [reason 2]

Context to carry forward:
- Idea:
- Target user:
- Current evidence:
- Key assumptions:
- Constraints:
- Desired output:

Suggested next prompt:
"[prompt]"
```

## Context Handoff Rules

- Carry forward decisions, constraints, evidence, and open questions.
- Do not carry raw brainstorming unless it directly affects the next stage.
- Do not carry long research dumps; summarize useful signals.
- Do not mix code details into growth or validation context unless relevant.
- Do not let PRD scope expand beyond validated evidence.
- Label uncertain facts as assumptions.

## When Not To Use Founder OS

Do not use Founder OS as the main skill when the user clearly asks for:

- A full validation report.
- A complete PRD or task list.
- Code implementation.
- A technical architecture review.
- Landing page copy or SEO plan.
- A UX audit.
- Launch checklist or announcement copy.

In those cases, route directly to the appropriate specialist skill.

## References

- `references/orchestration-framework.md` for orchestration workflow and handoff rules.
- `references/decision-routing.md` for routing logic and examples.
