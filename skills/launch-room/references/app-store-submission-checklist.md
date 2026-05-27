# App Store Submission Checklist

Use this reference for iOS, Android, React Native, Flutter, Expo, or other mobile apps submitted to App Store or Google Play.

## Store Readiness

- [ ] App name, subtitle, description, keywords, and screenshots are ready.
- [ ] Privacy policy URL is live.
- [ ] Support URL or support email is ready.
- [ ] App category and age rating are selected.
- [ ] Required permissions are justified.
- [ ] Test account is available for app review if login is required.
- [ ] Demo data exists if the app is empty on first launch.

## Mobile Payment Readiness

For digital goods, premium features, credits, paid AI usage, or subscriptions consumed inside the app:

- [ ] iOS products are configured in App Store Connect.
- [ ] Android products are configured in Google Play Console.
- [ ] Apple IAP is implemented for iOS purchases.
- [ ] Google Play Billing is implemented for Android purchases.
- [ ] RevenueCat or equivalent entitlement layer is configured if used.
- [ ] Product IDs match across store consoles, app code, and RevenueCat.
- [ ] Restore purchases is visible and works.
- [ ] Entitlements are checked before unlocking premium features.
- [ ] Server-side paid resources verify entitlement state.
- [ ] App copy does not steer users to prohibited external checkout.

## Submission Risk Checks

- [ ] No Stripe, PayPal, Midtrans, Xendit, or web checkout is used inside the app for in-app digital purchases unless a documented policy exception applies.
- [ ] Web checkout, if present, is clearly separated from mobile in-app purchase flows and reviewed against store policy.
- [ ] Subscription terms, free trial terms, renewal details, and cancellation expectations are clear.
- [ ] Screenshots and review notes show how reviewers can access purchase flows.

## Final Smoke Test

- [ ] Fresh install works.
- [ ] Login works.
- [ ] Core flow works.
- [ ] Purchase flow works in sandbox/test mode.
- [ ] Restore purchases works.
- [ ] Logout/login preserves entitlement state.
- [ ] Crash reporting and analytics are active.
