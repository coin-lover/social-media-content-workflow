---
name: social-media-content-workflow
description: Run an eight-stage, role-based social media content workflow from account and trend research through drafting, fact-checking, hooks, visual or video production, and final human approval. Use when planning or producing educational social content, building a multi-agent content pipeline, creating a daily content brief, defining specialist role prompts, or standardising content handoffs for any brand or niche. The workflow ends at human approval and excludes publishing, community replies, post-publication review, and budget tracking.
---

# Social Media Content Workflow

## Purpose

Transform account analytics, relevant niche posts, and verified evidence into a human-approved social content pack for any brand, niche, or platform. Keep every role specialised and pass standardised artefacts between stages.

Stop after stage 8. Do not publish content, draft community replies, review post-publication performance, or track costs.

## Configure the run

Read [references/workflow-context.md](references/workflow-context.md) and collect only missing essentials:

- Account or brand name.
- Objective, audience, and content pillars.
- Target platform and desired format.
- Topic, or permission for Trend Scout to propose topics.
- Voice examples, visual guidelines, and product facts when relevant.
- Account analytics when available.
- Verified evidence or permission to research it.

Never fabricate inaccessible analytics, live posts, metrics, sources, experiences, or product information. Use `WAITING_HUMAN` when required input is unavailable.

## Load the references

- Read [references/roles.md](references/roles.md) when executing a role or constructing a multi-agent run.
- Read [references/handoff-templates.md](references/handoff-templates.md) when creating workflow artefacts.

## Run the eight stages

### 1. Research the account and niche

Run Account Analyst and Trend Scout in parallel when both inputs are available.

- Account Analyst creates `AnalyticsReport` from supplied historical account data.
- Trend Scout creates `TrendList` from accessible current niche posts.
- Mark unavailable live data explicitly and provide manual research instructions instead.

### 2. Create the daily brief

Run Chief of Staff with the objective, `AnalyticsReport`, and `TrendList`.

Create one `DailyContentBrief` containing the audience question, content pillar, angle, format, evidence requirements, product mention, CTA, and owner.

### 3. Analyse the reference content

Run Post Analyzer on the selected reference post or supplied topic.

Create `PostTemplate` and `ClaimList`. Extract structure without copying distinctive wording.

### 4. Draft the content

Run Writer with the brief, template, verified evidence, and approved voice examples.

Create `DraftPack` with educational, contrarian, and practical versions. Keep unsupported statements marked `[CHECK]` and do not advance them as approved facts.

### 5. Apply the editorial gate

Run Research & Standards Editor on `DraftPack` and its sources.

Create `ReviewReport` with exactly one decision:

- `APPROVE`: advance to stage 6.
- `REVISE`: return precise replacement instructions to Writer.
- `BLOCK`: stop the topic and set status to `BLOCKED`.

Allow at most two revision loops. Block the topic if material issues remain. Do not advance with unresolved `[CHECK]` markers.

### 6. Develop the hook

Run Hook Lab on the approved draft.

Create `HookSet` with ten ranked openings of at most twelve words each. Use verified numbers only. Select the recommended hook unless the user wants to choose.

### 7. Produce the content assets

Run Visual Bot, Video Planner, or both according to the brief.

Create `AssetPack` with the final copy, selected hook, layout or storyboard, on-screen text, alt text, platform specifications, sources, and production notes.

### 8. Obtain final human approval

Present `AssetPack` and `ReviewReport` for human review.

Check audience value, hook accuracy, sources, factual claims, brand voice, and CTA. Set `HUMAN_APPROVED = true` only after explicit human approval and create `PublishPack`.

End the workflow here.

## Track status

```text
BACKLOG
→ BRIEFED
→ DRAFTED
→ FACT_CHECK
→ ASSETS_READY
→ HUMAN_APPROVED
```

Use `BLOCKED` for failed verification or unsuitable topics. Use `WAITING_HUMAN` for missing information, version selection, or approval.

## Enforce the gates

- Do not skip the Research & Standards Editor.
- Do not publish or imply that publication has occurred.
- Do not add community management, post-publication analytics, or cost-control stages.
- Do not describe planned capabilities as live.
- Do not invent citations, experiences, metrics, or product capabilities.
- Apply the user's domain-specific safety, regulatory, and editorial requirements when relevant.
