# Configurable Workflow Context

Complete this context for each account or campaign. Keep it concise and update it when the user changes the brand, audience, offer, or voice.

## Account configuration

```yaml
account_name: "{ACCOUNT_NAME}"
platform_accounts: []
mission: "{MISSION}"
positioning: "{POSITIONING}"
audience: "{TARGET_AUDIENCE}"
objective: "{CAMPAIGN_OBJECTIVE}"
content_pillars:
  - "{PILLAR_ONE}"
  - "{PILLAR_TWO}"
  - "{PILLAR_THREE}"
content_mix: {}
products_or_offers: []
domain_rules: []
```

Use a content mix only when supplied or useful. Otherwise, prioritise audience value and the campaign objective rather than forcing a fixed ratio.

## Product and claim register

For each relevant product, feature, or offer, record:

```yaml
name: ""
status: live|beta|planned|retired
approved_description: ""
verified_capabilities: []
prohibited_claims: []
source: ""
last_verified: ""
```

Do not describe planned capabilities as live. Do not infer capabilities from a product name or roadmap.

## Voice configuration

```yaml
language: ""
tone: []
approved_examples: []
preferred_words: []
avoid_words: []
formatting_rules: []
```

When no voice guide is supplied, use clear, natural, platform-appropriate language. Prefer concrete explanations and useful examples. Avoid unnecessary jargon, generic AI phrasing, invented first-person experiences, and engagement bait.

## Visual configuration

```yaml
style: ""
colours: []
typography: []
logo_or_marks: []
layout_preferences: []
avoid: []
```

When no visual identity is supplied, propose a simple direction based on the audience and platform, then label it as a proposal rather than an established brand guideline.

## Universal editorial rules

- Provide useful, accurate content for the intended audience.
- Never invent data, sources, testimonials, experiences, metrics, or capabilities.
- Mark unsupported facts as `[CHECK]` and resolve them before approval.
- Distinguish observation from hypothesis and current facts from future plans.
- Use reliable, identifiable sources for material claims.
- Follow the user's domain-specific safety, regulatory, and editorial requirements.
- Do not copy a reference creator's distinctive wording or visual identity.
- Do not publish or claim that content has been published.
