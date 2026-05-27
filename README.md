# Founder OS for Hermes Agent

A modular Hermes Agent skill pack for turning raw startup ideas into validated, build-ready, launch-ready SaaS workflows.

Founder OS helps founders and AI-assisted builders move from messy ideas to validation, PRD, architecture review, implementation planning, UX review, growth, and launch without cramming every decision into one overloaded conversation.

## Why This Exists

AI agents are powerful, but startup work gets messy fast when ideation, market research, product planning, coding, UX critique, and launch prep all happen in the same chat.

Founder OS solves that by splitting the founder journey into focused skills and clean handoffs:

- `founder-os` routes the work and keeps strategy clear.
- Specialist skills handle one stage at a time.
- Channels or sessions keep context clean.
- Output artifacts move between stages instead of entire chat histories.

The result is a lightweight operating system for building with Hermes Agent.

## Who It Is For

Founder OS is designed for:

- Indie hackers validating and shipping SaaS ideas.
- Non-technical founders working with AI coding agents.
- Solo builders who want more structure around product decisions.
- Small teams that need repeatable validation, PRD, build, growth, and launch workflows.
- Anyone who wants cleaner context boundaries inside Hermes Agent.

## What You Get

```text
skills/
  founder-os/
  validation-lab/
  prd-studio/
  architecture-reviewer/
  rapid-saas-builder/
  build-system/
  ux-critic/
  growth-lab/
  launch-room/
```

Each folder is one Hermes skill. Each skill folder contains its own `SKILL.md`.

## Quick Start

1. Download or clone this repository.
2. Copy all folders inside `skills/` into your Hermes Agent skills directory.
3. Restart or reload Hermes Agent.
4. Ask Hermes:

```text
What skills are available?
```

You should see:

```text
founder-os
validation-lab
prd-studio
architecture-reviewer
rapid-saas-builder
build-system
ux-critic
growth-lab
launch-room
```

Then create a Hermes channel or session called `venture-lab`, use the `founder-os` skill, and start with your raw idea.

## Recommended Workflow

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

You can skip steps, but avoid jumping from raw idea directly to building unless you intentionally accept the risk.

## The Core Idea

Use one channel for one stage:

```text
One channel = one stage = one main skill = one main output
```

This keeps Hermes focused. A validation channel should not contain code debugging. A build channel should not contain raw brainstorming. A launch channel should not contain every early market research note.

Move artifacts between channels, not full chat histories.

## Skills

| Skill | Purpose | Primary Output |
|---|---|---|
| `founder-os` | Route ideas, clarify stage, create handoff briefs, prevent context pollution. | Idea brief or routing brief |
| `validation-lab` | Validate ICP, pain, demand, competitors, willingness to pay, distribution, and risks. | `VALIDATION_REPORT.md` |
| `prd-studio` | Convert validated ideas into build-ready product requirements and MVP scope. | `PRD.md`, `TASKS.md`, `USER_FLOW.md`, `MVP_CHECKLIST.md` |
| `architecture-reviewer` | Review database, security, privacy, scaling, maintainability, and technical debt risks. | `ARCHITECTURE_REVIEW.md` |
| `rapid-saas-builder` | Turn approved PRDs into a staged AI-assisted SaaS MVP build pipeline. | Frontend, backend, integration, deploy, and testing plan |
| `build-system` | Plan and guide scoped implementation, debugging, tests, and refactors. | Implementation plan, code tasks, test checklist |
| `ux-critic` | Review onboarding, CTA clarity, dashboard usability, mobile usability, and conversion friction. | `UX_REVIEW.md` |
| `growth-lab` | Create landing copy, SEO plans, content strategy, ads angles, and acquisition experiments. | `LANDING_PAGE_COPY.md`, `SEO_PLAN.md`, `CONTENT_PLAN.md` |
| `launch-room` | Prepare beta, public launch, Product Hunt launch, monitoring, and post-launch learning. | `LAUNCH_CHECKLIST.md`, `ANNOUNCEMENT_COPY.md`, `POST_LAUNCH_REVIEW.md` |

## Recommended Channel Setup

Create these channels or sessions in Hermes. Use the listed skill as the main skill for each channel.

| Channel / Session | Main Skill To Use | What To Paste Into This Channel | Main Output |
|---|---|---|---|
| `venture-lab` | `founder-os` | Raw idea, messy notes, founder goals | Idea brief or routing brief |
| `validation-lab` | `validation-lab` | Idea brief from `venture-lab` | `VALIDATION_REPORT.md` |
| `prd-studio` | `prd-studio` | `VALIDATION_REPORT.md` | `PRD.md`, `TASKS.md`, `USER_FLOW.md`, `MVP_CHECKLIST.md` |
| `architecture-reviewer` | `architecture-reviewer` | `PRD.md`, `USER_FLOW.md`, technical assumptions | `ARCHITECTURE_REVIEW.md` |
| `rapid-saas-builder` | `rapid-saas-builder` | `PRD.md`, `TASKS.md`, `ARCHITECTURE_REVIEW.md` | Frontend, backend, integration, deploy, and testing plan |
| `build-system` | `build-system` | Specific implementation task, bug, or refactor request | Implementation plan, code tasks, tests |
| `ux-critic` | `ux-critic` | Product URL, screenshots, prototype, `PRD.md` | `UX_REVIEW.md` |
| `growth-lab` | `growth-lab` | `VALIDATION_REPORT.md`, `PRD.md`, positioning notes | `LANDING_PAGE_COPY.md`, `SEO_PLAN.md`, `CONTENT_PLAN.md` |
| `launch-room` | `launch-room` | Build status, growth copy, UX notes | `LAUNCH_CHECKLIST.md`, `ANNOUNCEMENT_COPY.md`, `POST_LAUNCH_REVIEW.md` |

## Setup Prompts

Use these as the first message in each Hermes channel.

### `venture-lab`

Main skill:

```text
founder-os
```

Setup prompt:

```text
Use founder-os as the orchestration skill for this channel.

This channel is for raw startup ideas, brainstorming, and routing.
Your job is to clarify the idea, identify the current stage, and recommend the next specialist workflow.
Do not generate full PRDs, full validation reports, code, or marketing assets here.
When ready, produce a short handoff brief for the next channel.
```

### `validation-lab`

Main skill:

```text
validation-lab
```

Setup prompt:

```text
Use validation-lab as the main skill for this channel.

This channel is only for validating app/SaaS ideas.
Analyze ICP, problem clarity, market demand, pain severity, competitors, willingness to pay, distribution, and risks.
Generate VALIDATION_REPORT.md with a 0-100 validation score and a Go / No-Go / Pivot decision.
Do not write PRD, code, or full marketing assets here.
```

### `prd-studio`

Main skill:

```text
prd-studio
```

Setup prompt:

```text
Use prd-studio as the main skill for this channel.

Use the provided VALIDATION_REPORT.md to generate product artifacts.
Create PRD.md, TASKS.md, USER_FLOW.md, and MVP_CHECKLIST.md.
Keep scope tight and preserve the validation decision, ICP, pain, and non-goals.
Do not add features outside the validated MVP scope.
```

### `architecture-reviewer`

Main skill:

```text
architecture-reviewer
```

Setup prompt:

```text
Use architecture-reviewer as the main skill for this channel.

Review the PRD, USER_FLOW.md, and technical assumptions.
Generate ARCHITECTURE_REVIEW.md covering system design, database design, security, privacy, scaling risks, maintainability, and technical debt.
Keep recommendations appropriate for MVP stage. Do not overbuild.
```

### `rapid-saas-builder`

Main skill:

```text
rapid-saas-builder
```

Setup prompt:

```text
Use rapid-saas-builder as the main skill for this channel.

This channel is for turning an approved PRD into a fast AI-assisted SaaS MVP build pipeline.
Use PRD.md, TASKS.md, USER_FLOW.md, MVP_CHECKLIST.md, and ARCHITECTURE_REVIEW.md as source of truth.
Create a checklist-based plan covering Planning / PRD, Frontend Development, Backend Development, Integration, Deploy, and Testing.
Build only the MVP scope from the PRD.
Do not validate the business idea.
Do not create marketing plans.
Do not add features outside the approved MVP.
Avoid overengineering.
```

### `build-system`

Main skill:

```text
build-system
```

Setup prompt:

```text
Use build-system as the main skill for this channel.

Use PRD.md, TASKS.md, ARCHITECTURE_REVIEW.md, or the rapid-saas-builder stage plan as source of truth.
Implement only the requested task or phase.
Do not add features outside MVP scope.
Prefer existing code patterns, focused tests, and simple maintainable implementation.
After work, summarize changed files, verification, and remaining risks.
```

### `ux-critic`

Main skill:

```text
ux-critic
```

Setup prompt:

```text
Use ux-critic as the main skill for this channel.

Review the provided product URL, screenshots, prototype, or flow.
Generate UX_REVIEW.md focused on onboarding friction, CTA clarity, dashboard usability, mobile usability, conversion blockers, empty states, error states, and priority fixes.
Do not expand product scope unless it directly removes user friction.
```

### `growth-lab`

Main skill:

```text
growth-lab
```

Setup prompt:

```text
Use growth-lab as the main skill for this channel.

Use VALIDATION_REPORT.md, PRD.md, and positioning notes.
Create LANDING_PAGE_COPY.md, SEO_PLAN.md, and CONTENT_PLAN.md.
Focus on ICP, pain, differentiation, conversion, SEO intent, and acquisition experiments.
Do not invent new product features.
```

### `launch-room`

Main skill:

```text
launch-room
```

Setup prompt:

```text
Use launch-room as the main skill for this channel.

Prepare LAUNCH_CHECKLIST.md, ANNOUNCEMENT_COPY.md, and POST_LAUNCH_REVIEW.md.
Use the build status, UX review, landing page copy, and product context.
Include deployment readiness, Product Hunt readiness if relevant, announcement copy, monitoring, support plan, and post-launch learning plan.
```

## How To Move Outputs Between Channels

Do not copy the full chat history. Move only the useful artifact.

Use this flow:

```text
venture-lab produces a handoff brief
-> validation-lab uses the handoff brief
-> prd-studio uses VALIDATION_REPORT.md
-> architecture-reviewer uses PRD.md + USER_FLOW.md
-> rapid-saas-builder uses PRD.md + TASKS.md + ARCHITECTURE_REVIEW.md
-> ux-critic uses product URL/screenshots + PRD.md
-> growth-lab uses VALIDATION_REPORT.md + PRD.md + positioning
-> launch-room uses build status + UX_REVIEW.md + growth copy
```

## Handoff Prompt Template

Use this when moving from one channel to another:

```text
Here is the artifact from the previous stage:

[paste artifact]

Use only this artifact and clearly stated assumptions.
Do not reopen previous decisions unless there is a serious contradiction.
Generate [target output].
```

## Example Direct Prompts

### Founder OS

```text
Analyze this idea and route me to the correct next workflow.
```

```text
Summarize this messy conversation into a handoff brief for the next Hermes channel.
```

### Validation Lab

```text
Validate this SaaS idea and generate VALIDATION_REPORT.md.
```

### PRD Studio

```text
Using this validation report, generate PRD.md, TASKS.md, USER_FLOW.md, and MVP_CHECKLIST.md.
```

### Architecture Reviewer

```text
Review this PRD and proposed architecture. Generate ARCHITECTURE_REVIEW.md with database, security, scaling, and maintainability risks.
```

### Rapid SaaS Builder

```text
Using PRD.md, TASKS.md, USER_FLOW.md, MVP_CHECKLIST.md, and ARCHITECTURE_REVIEW.md, create a fast AI-assisted SaaS MVP build pipeline covering frontend, backend, integration, deploy, and testing. Build only MVP scope.
```

### Build System

```text
Using the rapid-saas-builder stage plan, implement the next task only. Do not add features outside MVP scope.
```

### UX Critic

```text
Review this MVP and generate UX_REVIEW.md focused on onboarding friction, CTA clarity, dashboard usability, mobile usability, and conversion blockers.
```

### Growth Lab

```text
Using PRD.md and positioning, create landing page copy, SEO plan, and 30-day content plan.
```

### Launch Room

```text
Prepare launch checklist, announcement copy, and post-launch monitoring plan.
```

## Best Practices

- Use one channel for one stage.
- Move artifacts, not raw conversations.
- Keep `founder-os` as the router, not the worker.
- Keep assumptions labeled.
- Keep non-goals visible.
- Do not let growth ideas add product features.
- Do not let UX review become an unlimited wishlist.
- Do not let architecture review overbuild the MVP.
- Do not let build sessions reopen market validation unless a real blocker appears.

## Mobile App Payment Guardrail

For iOS and Android apps, payment architecture must be reviewed before implementation.

If the app sells digital goods, premium features, credits, paid AI usage, content, or subscriptions consumed inside the mobile app:

- Use Apple In-App Purchase for iOS.
- Use Google Play Billing for Android.
- Consider RevenueCat for subscriptions, entitlements, receipt validation, restore purchases, and cross-platform subscription state.
- Do not use Stripe, PayPal, Midtrans, Xendit, or web checkout inside the mobile app for those digital purchases unless a documented App Store / Google Play policy exception applies.

For physical goods, real-world services, or some web-only SaaS flows, external payment gateways may be appropriate, but the PRD and architecture review should explicitly state the assumption.

## When Not To Use A Skill

| Skill | Do Not Use When |
|---|---|
| `founder-os` | You already know the exact specialist task. |
| `validation-lab` | You need code, PRD, or launch assets. |
| `prd-studio` | The idea has not been validated and the user does not accept assumptions. |
| `architecture-reviewer` | You only need UI copy or market research. |
| `rapid-saas-builder` | `PRD.md` does not exist, or you are still validating the business idea. |
| `build-system` | The scope is not defined. |
| `ux-critic` | There is no prototype, UI, flow, screenshot, or product to review. |
| `growth-lab` | ICP and pain are still unclear. |
| `launch-room` | Product is not close to launch. |

## Project Status

Founder OS is an early public release. The workflow is usable today, but feedback, issues, and pull requests are welcome.

## Contributing

Contributions are welcome. Good contributions usually do one of these:

- Improve one skill while keeping its scope narrow.
- Add clearer setup guidance for Hermes users.
- Improve handoff prompts between stages.
- Tighten guardrails that prevent overbuilding, context pollution, or scope creep.

When editing or adding a skill, keep the skill folder self-contained and make sure it includes a `SKILL.md` file.

## License

MIT
