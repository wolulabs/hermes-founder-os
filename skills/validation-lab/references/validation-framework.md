# Validation Framework

## Idea Compression

Use:

```text
For [specific ICP] who struggle with [painful problem], this product helps them [desired outcome] by [unique mechanism], unlike [current alternative].
```

If this sentence is vague, validation should start with ICP and pain clarification.

## ICP Definition

Capture:

- User
- Buyer
- Budget owner
- Industry or segment
- Company size or maturity
- Trigger event
- Current workaround
- Cost of inaction
- Buying urgency

Reject broad ICPs like "small businesses", "creators", "students", or "everyone" unless narrowed by workflow and trigger event.

## Evidence Hierarchy

Strongest evidence:

1. Paid pilots, deposits, LOIs, procurement conversations.
2. Users already using a manual or concierge version.
3. Specific interviews with painful stories and current workarounds.
4. Search demand, review complaints, community threads, job posts, RFPs.
5. Competitors with visible traction.
6. Survey interest.
7. Compliments, likes, or "I would use this."

Score conservatively when evidence is weak.

## Demand Checks

Look for:

- Search intent around pain, job, alternative, or category.
- Repeated public complaints.
- Existing tools with active customers.
- People paying for software, agencies, freelancers, templates, or internal labor.
- Recent platform, regulatory, or workflow changes.
- Urgent moments that force action.

## Monetization Checks

Ask:

- Who pays?
- What budget does this come from?
- What is the ROI story?
- Is the use case recurring?
- Can payment be tested before build?
- Is the price compatible with acquisition cost?
- If this is a mobile app, is the purchase for digital goods/services consumed in the app, physical goods, real-world services, or web-only access?
- If this is a mobile app selling digital goods, premium features, credits, paid AI usage, or subscriptions consumed in the app, does the validation plan account for Apple IAP, Google Play Billing, RevenueCat, platform fees, and app-review risk?

Do not treat mobile in-app digital subscriptions like normal web checkout. Pricing validation can still use interviews, mock pricing, waitlists, or paid web pilots, but the final mobile implementation must respect App Store and Google Play payment rules.

## Decision Logic

- Go: evidence supports demand, payment, distribution, and focused MVP.
- Conditional Go: one or two assumptions need immediate tests.
- Pivot: broad domain is promising but ICP, pain, offer, or channel is wrong.
- No-Go: weak pain, weak willingness to pay, poor distribution, or unjustified complexity.

## 7-Day Validation Plan

Include:

- 10-20 target user interviews.
- 30-100 targeted outreach messages.
- Competitor review mining.
- Smoke test landing page or paid pilot offer.
- Clear pass/fail criteria.

Pass/fail criteria should include behavior, not compliments.
