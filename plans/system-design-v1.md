# System Design V1: Automated Meta Ads and Landing Page Generation

## Objective

Build a production system that accepts a small amount of human direction, researches creative inspiration, generates varied ad concepts, produces matching ad assets and landing page mockups, publishes ads through the Meta Marketing API, and collects performance data for learning and reporting.

The system should treat each ad and landing page as a coupled creative package. They must share the same concept, message, visual style, and tracking identity so performance can be attributed back to the exact creative strategy that produced it.

## Core Principles

- Keep humans in control of brand, offer, compliance, budget, and launch approval.
- Separate creative generation from media buying so experiments can be reviewed, queued, paused, and audited.
- Store every generated decision as structured data, not only rendered copy or HTML.
- Make each ad and landing page traceable through a shared `creative_package_id`.
- Use the real Meta Marketing API only behind a controlled publishing service with rate limiting, retries, idempotency, and approval gates.
- Design for varied creative concepts by explicitly generating multiple concept families, not small rewrites of the same ad.
- Keep generated landing pages as pure HTML/CSS mockups that can later be converted into the website's real application components.

## High-Level Architecture

The architecture has two levels of separation:

- **Logical pipeline responsibilities** define the steps and ownership concerns in the creative workflow.
- **Implementation components** define the deployable processes and storage boundaries used to run those responsibilities.

The first implementation should not treat every logical pipeline step as a separately deployed service. Use a modular monolith plus background workers, with clean internal module interfaces that can be extracted later if scale, ownership, or reliability needs justify it. The strongest early hard boundary is Meta publishing because it touches external account state, rate limits, and spend.

Logical flow:

```text
Human input
   |
   v
Campaign Brief
   |
   v
Research and Inspiration ---- Web Search Providers
   |
   v
Creative Strategy
   |
   v
Concept Generation
   |
   +--> Ad Asset Generation
   |
   +--> Landing Page Mockup
   |
   v
Creative Package Store
   |
   v
Review and Approval App
   |
   v
Meta Publishing ---- Meta Marketing API
   |
   v
Performance Collection ---- Meta Ads Insights API
   |
   v
Experiment Analysis
   |
   v
Learning Memory / Reporting
```

MVP implementation components:

```text
Core App / API
   |-- campaign briefs
   |-- creative package store
   |-- review workflow
   |-- local previews and exports
   |
   +--> Job Queue
          |
          +--> Creative Generation Worker
          |      |-- research
          |      |-- creative strategy
          |      |-- concept generation
          |      |-- ad copy and image prompts
          |      |-- landing page mockup specs
          |
          +--> Asset / Preview Worker
          |      |-- image generation
          |      |-- resizing and thumbnails
          |      |-- screenshot rendering
          |      |-- HTML/CSS and accessibility checks
          |
          +--> Metrics / Learning Job

Meta Integration Service ---- Meta Marketing API
```

The Meta Integration Service is separate once publishing is enabled. Until then, Phase 1 can stop at manual review and export.

### MVP Component Responsibilities

#### Core App / API

Handles campaign briefs, users, package storage, review workflow, local previews, exports, and status transitions.

#### Creative Generation Worker

Runs research, strategy, concept generation, ad copy, image prompts, and landing-page mockup generation as internal modules/functions. This worker owns orchestration of the logical creative flow, but each responsibility should still have a clear interface and schema.

#### Asset / Preview Worker

Handles slow and failure-prone artifact work: image generation, resizing, screenshot capture, HTML/CSS validation, accessibility checks, and persisted preview assets. This may run in the same worker process as creative generation while volume is low.

#### Meta Integration Service

A real deployment and ownership boundary introduced when moving from offline generation/export to publishing. It owns Meta auth, payload construction, idempotency, retries, rate limits, spend controls, and Meta object IDs. No other component should call Meta directly.

#### Metrics / Learning Job

Starts as a scheduled job inside the app or worker. Split it later only if ingestion volume, data freshness, or ownership requires it.

## Main Domain Objects

### Campaign Brief

Human-provided direction for a generation run.

Fields:

- `campaign_id`
- `product_id`
- `target_audience`
- `offer`
- `campaign_goal`
- `brand_constraints`
- `forbidden_claims`
- `required_claims`
- `landing_page_destination_type`
- `budget_range`
- `geo`
- `language`
- `review_owner`
- `launch_window`

### Research Digest

A structured summary of external inspiration gathered from web search.

Fields:

- `research_digest_id`
- `campaign_id`
- `queries_used`
- `source_urls`
- `observed_hooks`
- `visual_patterns`
- `copy_patterns`
- `landing_page_patterns`
- `risks_or_policy_notes`
- `opportunities`

The digest should not copy competitor creative. It should extract reusable patterns such as framing, emotional angle, offer structure, proof mechanism, layout rhythm, and visual motif.

### Creative Concept

A unique strategic idea before assets are produced.

Fields:

- `concept_id`
- `campaign_id`
- `concept_family`
- `hook`
- `audience_insight`
- `message_angle`
- `visual_style`
- `landing_page_narrative`
- `proof_points`
- `cta`
- `difference_from_prior_concepts`
- `policy_risk_notes`

Example concept families:

- Problem agitation and relief
- Before-and-after transformation
- Product-as-system
- Social proof
- Expert explanation
- Myth-busting
- Comparison
- Seasonal or contextual trigger
- Founder or behind-the-scenes story
- Interactive quiz or diagnostic framing

### Creative Package

The deployable unit joining ads and landing page mockups.

Fields:

- `creative_package_id`
- `campaign_id`
- `concept_id`
- `ad_variants`
- `landing_page_mockup`
- `tracking_plan`
- `review_status`
- `meta_publish_status`
- `created_at`
- `approved_at`
- `launched_at`

### Ad Variant

Fields:

- `ad_variant_id`
- `creative_package_id`
- `placement_targets`
- `primary_text`
- `headline`
- `description`
- `cta`
- `image_prompt`
- `image_asset_id`
- `image_url`
- `destination_url`
- `utm_parameters`
- `meta_ad_id`
- `meta_creative_id`
- `status`

### Landing Page Mockup

Fields:

- `landing_page_id`
- `creative_package_id`
- `slug`
- `html`
- `css`
- `visual_style_tokens`
- `sections`
- `conversion_goal`
- `tracking_events`
- `preview_url`

## Logical Pipeline Responsibilities

The following sections describe logical responsibilities. In the MVP, most of these should be implemented as modules inside the Core App / API or background workers rather than as separately deployed services.

### 1. Campaign Brief

Purpose:

Collect and validate the small amount of human input needed to start generation.

Responsibilities:

- Provide a concise brief form or API endpoint.
- Validate required inputs before generation starts.
- Normalize product, audience, offer, and brand constraints.
- Store immutable brief versions so later analysis knows exactly what the model received.
- Load reusable brand profiles, product descriptions, legal disclaimers, and forbidden language.

Implementation requirements:

- Database table for briefs and brief versions.
- Admin UI or internal API.
- Brand safety fields must be first-class data, not freeform notes only.
- Support cloning prior briefs for repeatable campaigns.

### 2. Research and Inspiration

Purpose:

Use web search to find current creative and landing page inspiration relevant to the product, market, audience, and offer.

Responsibilities:

- Generate search queries from the brief.
- Search across web, competitor pages, ad libraries where permitted, trend reports, and public marketing examples.
- Extract patterns without copying exact creative.
- Store source URLs and summarized observations.
- Feed a compact research digest to creative strategy.

Implementation requirements:

- Search provider abstraction so providers can be swapped.
- HTML fetching and parsing with robots.txt and terms-of-service awareness.
- Source deduplication.
- Prompt templates that force pattern extraction rather than imitation.
- Citation storage for every research digest.
- Optional manual source curation by a reviewer.

### 3. Creative Strategy

Purpose:

Turn the brief and research digest into a set of distinct creative directions.

Responsibilities:

- Select multiple concept families for the generation run.
- Enforce diversity between concepts.
- Define the message, hook, visual style, landing page narrative, and CTA for each concept.
- Check concepts against brand and policy constraints before asset generation.

Implementation requirements:

- LLM generation with structured JSON output.
- A concept diversity scorer that compares concepts by hook, tone, layout, audience insight, and visual motif.
- Rejection and regeneration loop for concepts that are too similar.
- Policy-risk classifier before publishing.
- Persistent concept memory so future runs avoid repeating the same idea too often.

### 4. Concept Generation

Purpose:

Produce concrete ad and landing page specifications from approved creative concepts.

Responsibilities:

- Generate ad copy variants for each concept.
- Generate image prompts and art direction.
- Generate landing page section plan, copy, HTML, and CSS.
- Generate style tokens shared by ad image prompts and landing page CSS.
- Produce tracking metadata and UTM parameters.

Implementation requirements:

- Schema-validated model outputs.
- Separate prompts for strategy, ad copy, image direction, and landing page mockup.
- Deterministic package assembly once generation outputs are accepted.
- Asset naming convention based on `creative_package_id`.
- Automated checks for missing CTA, destination URL, excessive claims, and broken HTML.

### 5. Ad Asset Generation

Purpose:

Create unique image assets for each ad variant.

Responsibilities:

- Generate image assets from the image prompts.
- Produce placement-specific crops or sizes.
- Validate dimensions, file size, format, and text density where applicable.
- Store original prompts, generated image files, thumbnails, and metadata.

Implementation requirements:

- Image generation provider abstraction.
- Asset store such as S3, GCS, or equivalent.
- Image processing worker for resize, crop, compression, and safe filenames.
- Human review preview before publishing.
- Versioning so rejected images are not overwritten.

### 6. Landing Page Mockup

Purpose:

Generate pure HTML/CSS mockups that visually match the ad concept.

Responsibilities:

- Render a standalone mockup for each creative package.
- Keep the page visually connected to the ad through colors, typography, imagery, section rhythm, and message hierarchy.
- Include conversion-focused sections: hero, value proposition, proof, product explanation, objections, CTA.
- Avoid app-specific implementation details until conversion into the real web app.

Implementation requirements:

- HTML and CSS sanitizer.
- Static preview renderer.
- Screenshot generation for review.
- Accessibility checks for contrast, headings, and form labels.
- Responsive viewport checks for mobile and desktop.
- Export format that downstream web engineers can convert into framework components.

### 7. Creative Package Store

Purpose:

Keep every generated artifact and decision attached to a package.

Responsibilities:

- Store briefs, research digests, concepts, ad variants, assets, landing pages, reviews, publish records, and metrics.
- Provide package-level search and audit history.
- Keep immutable versions for generated artifacts.

Implementation requirements:

- Relational database for metadata and relationships.
- Object storage for images, HTML exports, screenshots, and model logs.
- Event log for lifecycle transitions.
- Strong IDs shared across systems.

Recommended lifecycle:

```text
draft -> generated -> reviewed -> approved -> queued -> publishing -> live -> paused -> archived
```

### 8. Review and Approval App

Purpose:

Let humans approve, reject, edit, or request regeneration before spend begins.

Responsibilities:

- Show ad preview and landing page preview side by side.
- Show concept rationale, target audience, sources, policy notes, and claims.
- Allow approval per package or per ad variant.
- Allow copy edits and regeneration requests.
- Require explicit approval before Meta publishing.

Implementation requirements:

- Internal authenticated web UI.
- Role-based approval permissions.
- Audit trail for every edit and approval.
- Diff view between generated and edited copy.
- Bulk review for high-volume campaigns.

### 9. Meta Publishing

Purpose:

Own all communication with Meta's Marketing API for campaign, ad set, creative, ad, and media operations.

Responsibilities:

- Authenticate with Meta using approved app credentials and account access.
- Upload image assets.
- Create or reuse campaigns and ad sets.
- Create ad creatives with copy, image, CTA, and landing page URL.
- Create ads from approved creative packages.
- Pause, resume, update, or archive ads.
- Persist Meta object IDs and API responses.
- Handle rate limits, transient errors, idempotency, retries, and partial failure.

Implementation requirements:

- Use Meta's official Marketing API documentation as the source of truth during implementation:
  - Marketing API overview: https://developers.facebook.com/docs/marketing-api/
  - Ad Creative reference: https://developers.facebook.com/docs/marketing-api/reference/ad-creative/
  - Ads Insights API: https://developers.facebook.com/docs/marketing-api/insights/
- App review and required permissions for ads management and ads read access.
- Token storage in a secrets manager.
- Idempotency keys based on `creative_package_id` and `ad_variant_id`.
- Queue-backed publishing worker.
- Per-account rate limiter.
- Dry-run mode that validates payloads without launching ads where possible.
- Dead-letter queue for failed publishing jobs.
- Manual fallback path for packages that need Ads Manager intervention.

Boundary:

No other component should call Meta directly. Other components request publishing through this boundary.

### 10. Performance Collection

Purpose:

Collect delivery and conversion data for each ad and creative package.

Responsibilities:

- Pull ad, ad set, campaign, and creative status.
- Pull insights such as spend, impressions, reach, clicks, CTR, CPC, CPM, conversions, CPA, ROAS where available.
- Join Meta metrics to landing page analytics and conversion events.
- Store time-series snapshots.
- Detect ads with no delivery, rejected status, high spend with poor conversion, or tracking failures.

Implementation requirements:

- Scheduled ingestion jobs.
- Separate read path from publishing path.
- Incremental sync by time window.
- Backfill support.
- Mapping table for Meta IDs to internal IDs.
- Alerting for rejected ads, token expiration, API errors, and metric anomalies.

### 11. Experiment Analysis

Purpose:

Turn performance data into decisions and learning for future creative generation.

Responsibilities:

- Compare creative packages by concept family, hook, audience, visual style, and landing page pattern.
- Identify winners and losers based on the campaign goal.
- Recommend scaling, pausing, or regenerating.
- Feed structured learnings into future briefs and concept generation.

Implementation requirements:

- Metric normalization by spend, audience, placement, and launch time.
- Configurable success metrics per campaign.
- Minimum data thresholds before declaring a winner.
- Reporting UI for package-level and concept-level performance.
- Learning memory table for reusable findings.

## Data Flow

1. A user creates a campaign brief.
2. The research module generates search queries, retrieves sources, and creates a research digest.
3. The creative strategy module generates distinct concepts from the brief and digest.
4. The concept generation module creates ad variants, image prompts, landing page mockups, and tracking metadata.
5. The asset worker generates and processes images.
6. The preview worker renders previewable HTML/CSS.
7. The creative package store records all artifacts and lifecycle events.
8. A human reviews the package and approves launch.
9. The Meta integration service creates media, creatives, ads, and stores Meta IDs.
10. The metrics job collects performance data.
11. The analysis job updates reports and learning memory.
12. Future generation runs use the learning memory to improve concept selection and avoid repetition.

## API and Queue Boundaries

Recommended synchronous APIs:

- Create campaign brief.
- Get creative package.
- Submit review decision.
- Preview landing page.
- Get performance summary.

Recommended asynchronous jobs:

- Research gathering.
- Concept generation.
- Image generation.
- Landing page rendering and screenshots.
- Publishing to Meta.
- Insights collection.
- Experiment analysis.

Recommended event topics:

- `brief.created`
- `research.completed`
- `concepts.generated`
- `package.generated`
- `package.approved`
- `publishing.requested`
- `publishing.completed`
- `publishing.failed`
- `metrics.synced`
- `analysis.completed`

## Storage Model

Use a relational database for operational data:

- `campaigns`
- `campaign_briefs`
- `research_digests`
- `creative_concepts`
- `creative_packages`
- `ad_variants`
- `landing_page_mockups`
- `asset_records`
- `review_decisions`
- `meta_publish_records`
- `performance_snapshots`
- `learning_memories`

Use object storage for large artifacts:

- Generated images
- Cropped image variants
- HTML/CSS exports
- Landing page screenshots
- Model input/output logs
- Research source snapshots where legally permitted

## Human Input Model

The system should ask for only enough input to create useful constraints:

- Product or offer being promoted
- Target audience
- Campaign goal
- Geography and language
- Budget or test size
- Brand voice and visual guidance
- Claims that must be included
- Claims or themes that must be avoided
- Compliance notes
- Approval owner

Everything else should be generated, but editable.

## Creative Variety Strategy

Variety must be explicit in the architecture.

Mechanisms:

- Generate a required number of different concept families per campaign.
- Score concept similarity and regenerate near-duplicates.
- Maintain memory of prior concepts used for the same product.
- Require each concept to state why it is different from the others.
- Vary visual style tokens across packages: color palette, composition, photography vs illustration, density, mood, typography direction.
- Vary landing page narrative patterns, not just ad copy.
- Track performance by concept family so the system learns which forms of variety are meaningful.

## Tracking and Attribution

Every ad destination URL should include tracking parameters:

- `utm_source=meta`
- `utm_medium=paid_social`
- `utm_campaign`
- `utm_content`
- `creative_package_id`
- `concept_id`
- `ad_variant_id`

The landing page should emit analytics events tied to these IDs:

- `landing_page_view`
- `cta_click`
- `lead_submit`
- `purchase`
- `scroll_depth`
- `form_start`

Meta data and website analytics should be joined in the warehouse by the internal creative IDs and destination URL parameters.

## Compliance and Risk Controls

Required controls:

- Human approval before spend.
- Brand and legal claim validation.
- Meta policy precheck prompt/classifier.
- Restricted category handling for credit, housing, employment, politics, health, and other sensitive areas.
- Audit trail of generated copy, edits, approvals, and launch payloads.
- Budget caps and launch windows.
- Ability to pause all generated ads for an account.
- Secret management for Meta tokens.
- Clear handling of user data and conversion tracking consent requirements.

## Observability

Track:

- Generation success and failure rate.
- Time from brief to reviewable package.
- Review approval rate.
- Publishing success and failure rate.
- Meta API errors by endpoint and account.
- Rate limit events.
- Spend by generated package.
- Landing page preview render failures.
- Metric sync lag.
- Concept repetition score.

Alert on:

- Failed publishing jobs.
- Ads rejected by Meta.
- Spend above configured limit.
- Missing conversion tracking.
- Expired or invalid Meta tokens.
- Sudden metric ingestion failures.

## Suggested Initial Implementation Phases

### Phase 1: Offline Creative Package Generator

Build the brief, research, concept generation, ad copy, image prompt, and landing page mockup flow without Meta publishing.

Deliverables:

- Campaign brief schema.
- Research digest generator.
- Structured concept generator.
- Creative package JSON schema.
- Static HTML/CSS mockup generator.
- Local preview pages.
- Manual export of ad copy and assets.

### Phase 2: Asset Generation and Review

Add generated images, package storage, screenshots, and a review UI.

Deliverables:

- Image generation integration.
- Asset storage.
- Landing page screenshot rendering.
- Internal review screen.
- Approval workflow and audit trail.
- Similarity scoring for creative variety.

### Phase 3: Meta Publishing MVP

Connect approved packages to the real Meta Marketing API.

Deliverables:

- Meta app setup and permissions.
- Secrets and token storage.
- Campaign/ad set/ad creative/ad creation flow.
- Image upload flow.
- Queue-backed publisher.
- Idempotent publish records.
- Pause and archive operations.
- Dry-run or validation mode where available.

### Phase 4: Metrics and Learning Loop

Collect performance data and feed learnings into future generation.

Deliverables:

- Insights ingestion.
- Website analytics event join.
- Package performance dashboard.
- Winner/loser analysis.
- Learning memory.
- Automated recommendations for scaling, pausing, and regenerating.

### Phase 5: Scale and Governance

Harden the system for high-volume generation and controlled spend.

Deliverables:

- Multi-account support.
- Budget governance.
- Advanced policy review.
- Bulk approval workflows.
- Experiment scheduler.
- Concept fatigue detection.
- Automated regression tests for generated HTML/CSS.

## Open Design Decisions

- Whether generated landing pages are only mockups or also hosted as temporary test pages.
- Whether ad campaigns and ad sets are created by this system or selected from existing Meta structures.
- Which image generation provider to use.
- Which web search provider to use.
- Whether review edits should update the structured concept or only the final artifacts.
- How much automated optimization is allowed before requiring human approval.
- Which website analytics platform will provide conversion data.
- Whether the system will support only image ads initially or include video and carousel formats later.

## Immediate Next Step

Produce a detailed implementation plan for each component, starting with Phase 1. The next plan should define concrete schemas, service interfaces, queue jobs, prompt contracts, validation rules, and acceptance tests for the offline creative package generator.
