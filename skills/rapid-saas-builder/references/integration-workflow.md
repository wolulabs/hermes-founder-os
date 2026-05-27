# Integration Workflow

Use this workflow to connect frontend, backend, and required services.

## Integration Types

- Frontend to backend.
- Database.
- Authentication.
- Email.
- Payments.
- Mobile in-app purchases.
- AI provider.
- File storage.
- Analytics.
- Third-party APIs.

## Checklist

- [ ] List required integrations from PRD.
- [ ] Mark optional integrations as deferred.
- [ ] For mobile apps, classify purchase type before choosing payment integration.
- [ ] For in-app digital goods or subscriptions, plan Apple IAP and Google Play Billing, often via RevenueCat.
- [ ] Confirm credentials and environment variables.
- [ ] Implement one integration at a time.
- [ ] Add timeout and failure handling.
- [ ] Add logging for failed external calls.
- [ ] Add manual fallback where possible.
- [ ] Verify end-to-end happy path.

## Integration Plan Format

```text
Integration:
Required for MVP: yes/no
User-facing value:
Credentials needed:
Failure behavior:
Manual fallback:
Test method:
```

## Guardrails

- Do not integrate every possible tool.
- Start with one critical integration.
- Avoid brittle automation before workflow is proven.
- Do not store secrets in code.
- Keep external API assumptions explicit.
- Do not use Stripe, PayPal, Midtrans, Xendit, or web checkout inside a mobile app for in-app digital purchases unless platform policy explicitly allows the use case.
