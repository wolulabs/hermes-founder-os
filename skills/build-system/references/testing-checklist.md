# Testing Checklist

Choose tests based on risk.

## Unit Tests

Use for:

- Pure functions.
- Validation logic.
- Data transforms.
- Scoring logic.
- Edge cases.

## Integration Tests

Use for:

- API routes.
- Database reads/writes.
- Auth boundaries.
- External service adapters with mocks.

## UI Tests

Use for:

- Critical onboarding flows.
- Form submission.
- Navigation.
- Empty/error/success states.

## Manual Verification

Always note:

- Command run.
- Environment.
- Result.
- Anything not tested.

## Minimum Checklist

- Core happy path works.
- Main error state works.
- No obvious regressions.
- Build/lint/test command passes when available.
- User-facing text is clear.
