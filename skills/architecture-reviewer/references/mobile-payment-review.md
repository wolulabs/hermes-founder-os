# Mobile Payment Review

Use this reference when reviewing architecture for iOS, Android, React Native, Flutter, Expo, or any mobile app distributed through App Store or Google Play.

## Core Rule

For in-app digital goods, premium features, credits, subscriptions, paid AI usage, or content consumed inside the app:

- iOS should use Apple In-App Purchase.
- Android should use Google Play Billing.
- RevenueCat is often a practical abstraction for subscriptions, entitlements, receipt validation, restore purchases, and cross-platform state.
- External payment gateways such as Stripe, PayPal, Midtrans, Xendit, or direct web checkout should not be recommended for in-app digital purchases unless a documented store-policy exception applies.

## Architecture Review Checklist

- [ ] The PRD classifies purchase type: digital goods, physical goods, real-world services, or web-only SaaS.
- [ ] iOS digital purchases use Apple IAP.
- [ ] Android digital purchases use Google Play Billing.
- [ ] RevenueCat or equivalent entitlement layer is considered for subscriptions.
- [ ] Product IDs are mapped between App Store Connect, Google Play Console, and the app.
- [ ] Entitlements are checked before unlocking premium features.
- [ ] Restore purchases is included.
- [ ] Subscription state changes are handled.
- [ ] Server-side receipt validation or trusted entitlement verification is defined.
- [ ] Web billing and mobile billing are separated clearly.
- [ ] The app does not steer users to prohibited external checkout for in-app digital goods.

## RevenueCat Architecture Pattern

Recommended for many MVP mobile subscription apps:

```text
Mobile App
  -> RevenueCat SDK
  -> Apple IAP / Google Play Billing
  -> RevenueCat entitlement state
  -> App backend checks entitlement when premium server-side features are used
```

Use the backend to protect server-side premium features such as AI generation, exports, or paid APIs. Do not rely only on local UI gating.

## When External Payment Gateways May Be Appropriate

External payment gateways may be appropriate for:

- Physical goods.
- Real-world services.
- Some web-only SaaS checkout flows.
- Some region-specific or entitlement-specific cases.
- Categories with explicit platform-policy exceptions.

When recommending external payment for a mobile app, state the assumption and require policy confirmation.

## Common Architecture Findings

### Finding: Wrong payment provider for mobile digital subscription

Risk:

- App Store or Google Play rejection.
- Payment policy violation.
- Broken restore purchases.
- Entitlement mismatch across platforms.

Recommendation:

- Replace direct Stripe/PayPal/Midtrans mobile checkout with Apple IAP and Google Play Billing.
- Use RevenueCat for subscription products, entitlements, receipt validation, and restore purchases if cross-platform support is needed.

Priority:

- P0 before app submission.

### Finding: Entitlements only stored client-side

Risk:

- Users may unlock premium features without valid purchase state.
- Server-side paid resources can be abused.

Recommendation:

- Verify entitlement state through RevenueCat webhooks/API or server-side receipt validation before premium server-side actions.

Priority:

- P1 for MVP, P0 if paid server-side resources are expensive.
