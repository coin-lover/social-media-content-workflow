# Social Media Content Workflow

A generic, eight-stage, role-based workflow for turning account insights, niche research, and verified evidence into human-approved social media content.

The skill works with a single agent running each role sequentially or a multi-agent system assigning each role to a separate bot. It is platform-neutral, brand-neutral, and suitable for educational, expertise-led, and product-adjacent content.

## What this skill does

This repository provides:

- An eight-stage content production workflow.
- Nine reusable specialist role prompts.
- Standardised handoff artefacts between stages.
- A configurable account, audience, voice, product, and visual context.
- A mandatory research and standards review.
- A final human approval gate.
- YAML-compatible schemas for planning, drafting, review, and production.

The workflow ends with a `PublishPack`. This is an approval artefact, not evidence that content has been published.

## Scope

### Included

- Historical account analysis from supplied analytics.
- Current niche research from accessible sources.
- Daily content planning.
- Reference-post structural analysis.
- Three-angle content drafting.
- Fact-checking and editorial review.
- Hook generation.
- Visual and short-form video planning.
- Final human approval.

### Excluded

- Publishing or scheduling posts.
- Community management and comment replies.
- Post-publication performance review.
- Budget or cost tracking.
- Fabricating live data, analytics, citations, or product capabilities.

Historical analytics can be used as an input to planning. No post-publication review stage is added after approval.

## Workflow overview

```mermaid
flowchart TD
    A[Account Analyst] --> C[Chief of Staff]
    B[Trend Scout] --> C
    C --> D[Post Analyzer]
    D --> E[Writer]
    E --> F[Research and Standards Editor]
    F -->|REVISE, maximum two loops| E
    F -->|BLOCK| X[Stop topic]
    F -->|APPROVE| G[Hook Lab]
    G --> H[Visual Bot or Video Planner]
    H --> I[Human approval]
    I --> J[PublishPack]
```

## The eight stages

| Stage | Responsible role | Main input | Required output |
| --- | --- | --- | --- |
| 1. Research the account and niche | Account Analyst and Trend Scout | Historical analytics and accessible current niche posts | `AnalyticsReport`, `TrendList` |
| 2. Create the daily brief | Chief of Staff | Campaign objective and stage 1 reports | `DailyContentBrief` |
| 3. Analyse reference content | Post Analyzer | Selected reference post or supplied topic | `PostTemplate`, `ClaimList` |
| 4. Draft the content | Writer | Brief, template, verified evidence, voice examples | `DraftPack` |
| 5. Apply the editorial gate | Research and Standards Editor | Drafts, sources, domain rules, product register | `ReviewReport` |
| 6. Develop the hook | Hook Lab | Approved draft and verified evidence | `HookSet` |
| 7. Produce content assets | Visual Bot, Video Planner, or both | Approved copy and selected hook | `AssetPack` |
| 8. Obtain final human approval | Human reviewer | `AssetPack` and `ReviewReport` | `PublishPack` |

## Repository structure

```text
social-media-content-workflow/
├── SKILL.md
├── README.md
└── references/
    ├── workflow-context.md
    ├── roles.md
    └── handoff-templates.md
```

### `SKILL.md`

The main skill entry point. It defines the eight-stage procedure, status model, revision limits, and non-negotiable gates.

### `references/workflow-context.md`

The configuration layer for an account or campaign. Use it to record:

- Account and brand details.
- Mission, positioning, audience, and objective.
- Content pillars and optional content mix.
- Live, beta, planned, and retired product capabilities.
- Voice and formatting rules.
- Visual identity.
- Domain-specific safety and editorial requirements.

### `references/roles.md`

Standalone prompts for all nine specialist roles:

1. Account Analyst
2. Trend Scout
3. Chief of Staff
4. Post Analyzer
5. Writer
6. Research and Standards Editor
7. Hook Lab
8. Visual Bot
9. Video Planner

### `references/handoff-templates.md`

Logical schemas for every workflow artefact. YAML is optional, but preserve the field names and decision values when integrating the workflow with other systems.

## Requirements

- An agent or automation framework capable of reading `SKILL.md` and Markdown references.
- A human reviewer for final approval.
- Supplied account analytics when historical analysis is required.
- Access to current research sources when live niche research is required.

There are no code dependencies. Live social data and analytics are optional inputs, but the workflow must state when they are unavailable rather than inventing them.

## Installation

### Option 1: Use the source folder

Clone the repository:

```bash
git clone https://github.com/coin-lover/social-media-content-workflow.git
```

Copy the `social-media-content-workflow` folder into the skills directory used by your agent, or open the folder in a client that supports `SKILL.md` skills.

The main entry point is:

```text
social-media-content-workflow/SKILL.md
```

### Option 2: Create a `.skill` package

From the repository root, run:

```bash
python3 - <<'PY'
from pathlib import Path
from zipfile import ZIP_DEFLATED, ZipFile

package_name = "social-media-content-workflow"
files = [Path("SKILL.md")]
files.extend(path for path in Path("references").rglob("*") if path.is_file())

with ZipFile(f"{package_name}.skill", "w", ZIP_DEFLATED) as package:
    for path in files:
        package.write(path, Path(package_name) / path)
PY
```

Import `social-media-content-workflow.skill` using your client's skill-import feature.

## Configuration

Open [`references/workflow-context.md`](references/workflow-context.md) and replace the placeholders with the account's details.

Minimal configuration:

```yaml
account_name: "Your account"
platform_accounts:
  - "Your primary platform"
mission: "The change you want to create for your audience"
positioning: "How the account should be understood"
audience: "Your primary audience"
objective: "Your current campaign objective"
content_pillars:
  - "Pillar one"
  - "Pillar two"
  - "Pillar three"
content_mix: {}
products_or_offers: []
domain_rules: []
```

### Product and claim register

Record product claims explicitly, especially when some capabilities are still planned:

```yaml
name: "Example product"
status: live|beta|planned|retired
approved_description: "A description approved for public use"
verified_capabilities:
  - "A capability supported by evidence"
prohibited_claims:
  - "A claim that must not be made"
source: "https://example.com/product"
last_verified: "YYYY-MM-DD"
```

Do not infer live capabilities from a roadmap, product name, or aspirational brand statement.

### Voice configuration

Add approved examples and clear constraints:

```yaml
language: "English"
tone:
  - "Clear"
  - "Direct"
  - "Useful"
approved_examples:
  - "Paste an approved post here"
preferred_words: []
avoid_words: []
formatting_rules:
  - "Prefer short sentences"
  - "Avoid unnecessary jargon"
```

### Visual configuration

Provide only established brand rules. If none exist, Visual Bot can propose a direction and label it as a proposal.

```yaml
style: "Clean editorial"
colours:
  - "#111111"
  - "#FFFFFF"
typography: []
logo_or_marks: []
layout_preferences:
  - "Prioritise mobile readability"
avoid:
  - "Decorative clutter"
```

## How to run

### Single-agent mode

Ask one agent to execute the stages sequentially and read the relevant role prompt at each stage.

Example request:

```text
Use the social-media-content-workflow skill.

Account: a technology education account for early-career professionals.
Objective: grow qualified newsletter subscriptions.
Platform: LinkedIn.
Format: one educational post and one carousel.
Topic: how to evaluate AI tools before adopting them.

Use the configured voice and stop after final human approval.
Do not invent live trends or analytics. Ask me for any missing evidence.
```

### Multi-agent mode

Assign each role in `references/roles.md` to a separate bot. Apply the same completed workflow context to every bot and pass only the required handoff artefact to the next role.

Recommended orchestration:

1. Run Account Analyst and Trend Scout in parallel.
2. Give both reports to Chief of Staff.
3. Pass the brief through Post Analyzer and Writer.
4. Require Research and Standards Editor approval before production.
5. Run Visual Bot, Video Planner, or both.
6. Present the complete package to a human reviewer.

Do not allow a downstream bot to accept a draft with an unresolved `REVISE`, `BLOCK`, or `[CHECK]` status.

### Research-only mode

To stop before drafting, request only stages 1 and 2:

```text
Run stages 1 and 2 only. Return AnalyticsReport, TrendList, and DailyContentBrief. Do not draft content.
```

### Production-only mode

If you already have an approved draft, start at stage 6:

```text
Start at stage 6 using this approved draft and its sources. Create HookSet and AssetPack, then stop for human approval.
```

Do not use production-only mode to bypass review of an unverified draft.

## Handoff artefacts

| Artefact | Purpose |
| --- | --- |
| `AnalyticsReport` | Summarises supplied historical account data without inventing causation. |
| `TrendList` | Records current niche posts, available metrics, limitations, and relevance. |
| `DailyContentBrief` | Defines one content assignment and its evidence requirements. |
| `PostTemplate` | Extracts a reusable structure without copying distinctive wording. |
| `ClaimList` | Tracks claims and their verification status. |
| `DraftPack` | Contains educational, contrarian, and practical draft versions with sources. |
| `ReviewReport` | Records `APPROVE`, `REVISE`, or `BLOCK` and the reasons. |
| `HookSet` | Contains ten ranked hooks and the recommended selection. |
| `AssetPack` | Combines final copy, visual or video instructions, sources, and platform requirements. |
| `PublishPack` | Records explicit human approval and the final approved content package. |

The full schemas are in [`references/handoff-templates.md`](references/handoff-templates.md).

## Status model

Use the following progression:

```text
BACKLOG
→ BRIEFED
→ DRAFTED
→ FACT_CHECK
→ ASSETS_READY
→ HUMAN_APPROVED
```

Two additional states handle exceptions:

- `BLOCKED`: Verification failed, domain rules were violated, or the topic is unsuitable.
- `WAITING_HUMAN`: Required information, version selection, or approval is missing.

Do not use `PUBLISHED` or `REVIEWED` in this workflow. They belong to separate publishing and analytics processes.

## Editorial gate

Research and Standards Editor must return exactly one decision.

### `APPROVE`

The draft can advance only when:

- Material claims have identifiable sources.
- No unresolved `[CHECK]` markers remain.
- Product status and capabilities are accurate.
- Domain and editorial rules are satisfied.
- The content does not materially mislead the audience.

### `REVISE`

The editor returns the draft to Writer with:

- The problematic claim or passage.
- The reason it fails review.
- Exact replacement wording or precise correction instructions.

A maximum of two revision loops is allowed.

### `BLOCK`

Stop the topic when:

- A material claim cannot be verified.
- Required information is unavailable.
- The content violates domain or safety requirements.
- Material issues remain after two revision loops.

Do not rewrite around a `BLOCK` decision or send the same draft to production through another role.

## Final human approval

Before creating `PublishPack`, the human reviewer should confirm:

- The content is useful to the intended audience.
- The hook is accurate and not misleading.
- Claims and sources are acceptable.
- Product descriptions match the approved register.
- The voice and visual direction are appropriate.
- The CTA is suitable for the campaign objective.

Example approved package:

```yaml
account: "Example account"
final_copy: "Approved content"
selected_hook: "Approved opening"
assets:
  - "path/to/approved-asset.png"
sources:
  - "https://example.com/source"
review_report: "path/to/review-report.yaml"
human_approved: true
approved_by: "Reviewer name"
approved_at: "YYYY-MM-DDTHH:MM:SSZ"
platform: "Target platform"
format: "single post"
cta: "Approved CTA"
```

Stop after this package is created.

## Data integrity rules

- Mark unavailable metrics as `unavailable`, never as zero.
- Separate observations from hypotheses.
- Do not infer causation from a small analytics sample.
- Do not invent live posts, URLs, engagement metrics, quotations, or citations.
- Do not claim to have accessed a source that was not available.
- Do not fabricate testimonials, personal experiences, customer outcomes, or product results.
- Do not describe planned capabilities as live.

## Customisation

### Change platforms

Update `DailyContentBrief.platform`, the selected format, and the asset requirements. Add platform-specific rules to the workflow context rather than changing the core workflow.

### Add a niche or regulated domain

Add domain rules to `workflow-context.md` and strengthen the Research and Standards Editor checklist. Keep the core approval gates intact.

### Change the content mix

Set an optional mix in the workflow context. If no mix is useful, leave `content_mix` empty and let the campaign objective and audience value guide planning.

### Add languages

Set the desired language and approved examples in the voice configuration. Keep claim labels, review decisions, and artefact names consistent so automation remains reliable.

### Add new roles

Add a role only when it has a distinct responsibility and a defined input and output. Do not add publishing, community management, post-publication review, or budget roles to this workflow.

## Example use cases

- Build a daily educational content brief for a specialist account.
- Turn a strong reference post into an original, evidence-led draft.
- Run a multi-agent content team with controlled handoffs.
- Produce a visual carousel or short-form video plan from an approved draft.
- Standardise content review across several brands or campaigns.
- Create a reusable approval package for a human editor.

## Privacy and safety

- Do not place access tokens, passwords, private keys, or session credentials in the workflow context.
- Remove unnecessary personal information from analytics exports.
- Use private source material only when authorised.
- Apply the relevant legal, regulatory, safety, and platform requirements for the domain.
- Keep final approval with an accountable human reviewer.

## Contributing

Contributions are welcome through issues and pull requests.

When proposing changes:

1. Keep the skill generic and free of account-specific branding.
2. Preserve the eight-stage scope and final human approval gate.
3. Do not add publishing, community management, post-publication review, or budget tracking.
4. Update the relevant reference file when changing role behaviour or handoff fields.
5. Keep `SKILL.md` concise and move detailed material into `references/`.
6. Check that all Markdown links and referenced paths resolve.
7. Describe the use case and expected behaviour in the pull request.

## License

No license has been selected for this repository yet. Contact the repository owner before redistributing or creating derivative public releases.
