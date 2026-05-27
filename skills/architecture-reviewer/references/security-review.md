# Security Review

Security review should be proportional to product risk and data sensitivity.

## Check

- Authentication.
- Authorization.
- Data ownership.
- Sensitive data handling.
- Secrets management.
- Input validation.
- File upload safety.
- Payment handling.
- Mobile in-app purchase receipt validation, if applicable.
- Subscription entitlement checks, if applicable.
- Audit logs.
- Dependency risk.

## High-Risk Data

- PII.
- Payment data.
- Health data.
- Financial data.
- Legal data.
- Credentials.
- Customer business data.

## Recommendations

- Use managed auth when possible.
- Avoid storing secrets unless necessary.
- Encrypt sensitive data at rest where appropriate.
- Validate server-side.
- Apply least privilege.
- Log security-relevant actions.
- For mobile digital subscriptions or premium features, validate purchase state server-side or through a trusted entitlement service such as RevenueCat. Do not trust only client-side flags.
