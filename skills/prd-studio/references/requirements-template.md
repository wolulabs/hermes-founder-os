# Requirements Template

## Functional Requirement Format

```text
FR-[number]: The system shall [behavior] so that [user outcome].
Acceptance criteria:
- Given [context], when [action], then [result].
```

## Non-Functional Requirement Categories

- Performance
- Reliability
- Security
- Privacy
- Accessibility
- Observability
- Maintainability
- Compatibility
- Platform compliance
- Store payment compliance

## Example

```text
FR-001: The system shall allow a user to upload a CSV file of customer feedback so that feedback can be analyzed without integrations.

Acceptance criteria:
- Given a valid CSV, when the user uploads it, then the system displays parsed rows.
- Given an invalid CSV, when the user uploads it, then the system explains the required format.
```

## Requirement Rules

- Avoid vague words like easy, fast, powerful, and seamless unless measured.
- Include constraints from validation.
- Include manual fallback requirements when relevant.
- Keep requirements independent where possible.
- For mobile app monetization, classify the purchased item before choosing a payment provider.
- For in-app digital goods, subscriptions, premium features, credits, or content consumed in the app, require Apple IAP on iOS and Google Play Billing on Android unless a documented policy exception applies.
- For cross-platform subscriptions, consider RevenueCat to manage entitlements, receipts, product mapping, and subscription state across iOS, Android, and web.
