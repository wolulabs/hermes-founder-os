# Refactor Rules

Refactor only when it helps the current task or reduces immediate risk.

## Good Reasons To Refactor

- Duplicate logic is causing bugs.
- Existing structure blocks the requested change.
- Tests require isolating logic.
- A function is too complex to safely modify.
- Naming hides important behavior.

## Bad Reasons To Refactor

- Personal taste.
- Hypothetical future features.
- Making architecture look cleaner without behavior benefit.
- Rewriting working code during a narrow bug fix.

## Refactor Checklist

- Define the behavior that must remain unchanged.
- Add tests first when risk is high.
- Keep refactor separate from feature work when possible.
- Avoid broad formatting churn.
- Summarize behavior-preserving changes clearly.
