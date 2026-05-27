# Mobile App Requirements

Use this reference when the PRD is for iOS, Android, React Native, Flutter, Expo, or any app intended for App Store or Google Play distribution.

## Required Mobile PRD Sections

Add or verify:

- Target platforms: iOS, Android, web, tablet.
- Distribution: App Store, Google Play, TestFlight, internal testing, sideloading, web.
- Authentication requirements.
- Offline behavior.
- Push notification requirements.
- Deep links or universal links.
- Device permissions.
- App review risks.
- Payment and subscription model.
- Analytics and crash reporting.
- Privacy policy and data deletion requirements.

## Payment Classification

Before choosing a payment provider, classify what the user buys:

| Purchase Type | Examples | Default Payment Route |
|---|---|---|
| In-app digital goods or services | Premium features, credits, content, subscriptions, AI usage consumed in app | Apple IAP on iOS, Google Play Billing on Android |
| Physical goods | Merchandise, food delivery, physical products | External payment gateway may be allowed |
| Real-world services | Ride booking, appointments, in-person services | External payment gateway may be allowed |
| Web-only SaaS access | Subscription purchased outside the mobile app and used across platforms | Needs policy review; avoid in-app steering to external payment unless allowed |
| Donations or regulated categories | Nonprofit donations, gambling, financial services | Requires category-specific policy review |

## Mobile Payment Guardrail

For apps distributed through App Store or Google Play:

- Do not specify Stripe, PayPal, Midtrans, Xendit, or other external payment gateways for in-app purchases of digital goods, premium features, credits, or subscriptions consumed in the mobile app unless a documented platform-policy exception applies.
- Default to Apple In-App Purchase for iOS digital purchases.
- Default to Google Play Billing for Android digital purchases.
- Consider RevenueCat when the product needs subscriptions, entitlements, receipts, trials, restore purchases, paywalls, or cross-platform access.
- If the app also has a web app, define entitlement sync carefully so users who buy on web can access allowed content in mobile without violating app-store rules.

## PRD Payment Requirement Pattern

Use:

```text
MOB-PAY-001: The app shall use platform-compliant in-app purchase mechanisms for digital subscriptions and premium features.

Acceptance criteria:
- Given an iOS user buys a digital subscription in the app, when they purchase, then the purchase is processed through Apple In-App Purchase.
- Given an Android user buys a digital subscription in the app, when they purchase, then the purchase is processed through Google Play Billing.
- Given a subscribed user opens the app on another device, when entitlements sync, then access is restored based on verified subscription state.
```

## RevenueCat Requirement Pattern

Use when RevenueCat is appropriate:

```text
MOB-PAY-002: The app shall use RevenueCat to manage mobile subscription products, receipt validation, entitlement status, restore purchases, and cross-platform subscription state.

Acceptance criteria:
- Products are mapped to App Store Connect and Google Play Console product IDs.
- The app checks entitlement status before unlocking premium features.
- Restore purchases is available on iOS and Android.
- Subscription state changes are reflected without requiring manual support.
```

## Red Flags

- PRD says "use Stripe for iOS subscription purchase inside the app."
- PRD says "use web checkout button inside mobile app" for digital subscriptions.
- PRD includes premium credits consumed in app but does not mention IAP or Play Billing.
- PRD includes paid AI generations in mobile app but treats them like normal web checkout.
- PRD omits restore purchases for mobile subscriptions.
- PRD does not separate web billing from mobile in-app billing.
