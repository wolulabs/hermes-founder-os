# Task Breakdown Template

Use this for `TASKS.md`.

```markdown
# TASKS.md

## Phase 0: Setup
- [ ] [task]

## Phase 1: Core MVP
- [ ] [task]

## Phase 2: Validation Support
- [ ] [task]

## Phase 3: Polish And QA
- [ ] [task]

## Deferred
- [ ] [explicitly deferred task]
```

## Task Quality Rules

- Each task should be implementable and reviewable.
- Include tests or verification steps for risky tasks.
- Separate product behavior from engineering setup.
- Mark dependencies.
- Keep deferred items visible to prevent stealth scope creep.

## Task Item Format

```text
- [ ] Build [component/workflow] to [outcome].
  Acceptance: [observable behavior].
  Depends on: [dependency or none].
```
