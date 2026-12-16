# Content Workflow Handoff Templates

## Contents

1. AnalyticsReport
2. TrendList
3. DailyContentBrief
4. PostTemplate and ClaimList
5. DraftPack
6. ReviewReport
7. HookSet
8. AssetPack
9. PublishPack

Use these as logical schemas. YAML is optional, but preserve the field names and decision values. Mark unavailable fields as `unavailable`, not as zero.

## 1. AnalyticsReport

```yaml
account: ""
period: YYYY-MM-DD to YYYY-MM-DD
data_completeness: complete|partial
missing_fields: []
top_posts:
  by_impressions: []
  by_profile_visits: []
  by_quality_signals: []
bottom_posts:
  - url_or_id: ""
    observations: []
    hypotheses: []
pillar_and_format_observations: []
publishing_time_observations: []
repeat_next: ""
stop_next: ""
planning_recommendations: []
```

## 2. TrendList

```yaml
niche: ""
collected_at: ISO-8601 timestamp
live_data_available: true|false
limitations: []
posts:
  - url: ""
    author: ""
    topic: ""
    age_hours: 0
    views: unavailable
    likes: unavailable
    replies: unavailable
    reposts: unavailable
    saves: unavailable
    engagement_per_hour: unavailable
    relevance: ""
    rank_reason: ""
manual_research_queries: []
```

## 3. DailyContentBrief

```yaml
date: YYYY-MM-DD
account: ""
objective: ""
topic: ""
audience_question: ""
content_pillar: ""
platform: ""
format: single post|thread|carousel|image|video|other
video_duration_seconds: null
angle: ""
evidence_required: []
approved_voice_examples: []
product_mention: none
cta: ""
owner: Writer
status: BRIEFED
```

## 4. PostTemplate and ClaimList

```yaml
reference_url: ""
hook_analysis: ""
format_analysis: ""
structure: []
audience_trigger: ""
reusable_template: |
  {TOPIC}
  {AUDIENCE}
  {INSIGHT}
  {EVIDENCE}
  {CTA}
claims:
  - claim: ""
    verification_required: true
    source: ""
    status: unverified|verified|blocked
```

## 5. DraftPack

```yaml
topic: ""
platform: ""
versions:
  - id: A
    angle: educational
    text: ""
    sources: []
  - id: B
    angle: contrarian but defensible
    text: ""
    sources: []
  - id: C
    angle: practical or example-led
    text: ""
    sources: []
unresolved_checks: []
status: DRAFTED
```

## 6. ReviewReport

```yaml
decision: APPROVE|REVISE|BLOCK
claims_checked:
  - claim: ""
    source: ""
    result: verified|unverified|incorrect
issues:
  - severity: material|minor
    problem: ""
    exact_replacement: ""
product_status_checked: true
domain_rules_checked: true
unresolved_checks: []
revision_loop: 0
reviewer_notes: ""
```

Apply these rules:

- `APPROVE` requires no unresolved material issues or `[CHECK]` markers.
- `REVISE` returns the draft to Writer with precise changes.
- `BLOCK` stops the topic.
- Block after two revision loops if material issues remain.

## 7. HookSet

```yaml
hooks:
  - rank: 1
    text: ""
    type: number|result|mistake|question|insight|contrarian
    word_count: 0
    evidence: ""
    ranking_reason: ""
recommended_hook: ""
selected_hook: ""
```

## 8. AssetPack

```yaml
final_copy: ""
selected_hook: ""
sources: []
visual:
  required: false
  concept: ""
  editable_layout: ""
  image_prompt: ""
  on_image_copy: ""
  alt_text: ""
  dimensions: ""
  safe_area: ""
video:
  required: false
  duration_seconds: null
  storyboard:
    - time: ""
      visual: ""
      on_screen_text: ""
      voiceover: ""
      supporting_source: ""
      production_note: ""
platform_adaptations: []
status: ASSETS_READY
```

## 9. PublishPack

```yaml
account: ""
final_copy: ""
selected_hook: ""
assets: []
sources: []
review_report: ""
human_approved: false
approved_by: ""
approved_at: ""
platform: ""
format: ""
cta: ""
```

Create `PublishPack` only after explicit human approval. Set `human_approved: true`, record the approver and timestamp, and stop the workflow. This package is an approval artefact, not evidence that publication occurred.
