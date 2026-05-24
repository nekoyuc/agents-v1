# Implementation Plan V1: Automated Meta Ads and Landing Page Generation

## Purpose

This plan turns `plans/system-design-v1.md` into an execution checklist. It keeps the first version focused on a modular monolith plus background workers, with Meta publishing isolated behind a separate integration boundary when the system is ready to spend money.

## Target Architecture for V1

V1 should use:

- One codebase.
- Python and FastAPI for the Core App / API.
- Static HTML for internal pages and generated visual mockups. No React or frontend framework in V1.
- SQLite as the relational database.
- Raw SQL and checked-in DDL files. No migration framework in V1; local development can wipe and recreate the database.
- Local filesystem storage for generated artifacts, mounted as a Docker volume.
- Dramatiq and Redis for background jobs.
- Docker-first runtime for the app, worker, Redis, and Playwright.
- `uv` for Python dependency and lock management.
- Provider-agnostic interfaces for text generation, image generation, and web search.
- OpenAI as the default text and image generation provider.
- Tavily as the default web search provider.
- Playwright in Docker for HTML rendering and screenshots.
- No authentication in Phase 1.
- One Core App / API process.
- One worker process initially, with logical queues for creative generation, asset/preview work, and metrics jobs.
- A separate Meta Integration Service only when publishing is enabled.

Logical responsibilities remain separate modules even when they run in the same process.

## Parallel Work Model

### Can Run in Parallel Immediately

- Product and compliance research.
- Meta Marketing API research.
- Search provider and source hygiene research.
- OpenAI image generation integration behind a provider interface.
- Landing page rendering and screenshot prototype.
- Domain schema design.
- Prompt contract design.
- Core app scaffolding.
- Review UI wireframe and workflow design.

### Should Wait for Core Schemas

- Full creative generation worker implementation.
- Package review UI implementation.
- Artifact persistence and package detail screens.
- Meta payload construction.
- Performance analytics joins.

### Should Wait for Human Review Flow

- Real Meta publishing.
- Budget and launch controls.
- Automated optimization or recommendations.
- Any unattended publish path.

### Should Wait for Published Ads or Imported Metrics

- Experiment analysis.
- Learning memory weighting.
- Winner/loser recommendations.
- Concept fatigue detection.

## Phase 0: Project Foundation

Goal: establish the repo, runtime, schemas, and development conventions before feature work spreads.

### Research Checklist

- [x] Choose implementation stack: Python and FastAPI.
- [x] Choose UI approach: static HTML, no React or frontend framework.
- [x] Choose database approach: SQLite.
- [x] Choose schema management approach: raw SQL DDL, wipe/recreate locally, no migrations in V1.
- [x] Choose queue backend: Dramatiq and Redis.
- [x] Choose artifact storage approach: local filesystem mounted as a Docker volume.
- [x] Choose runtime approach: Docker-first for app, worker, Redis, and Playwright.
- [x] Choose Python dependency tooling: `uv`.
- [x] Choose authentication posture: no auth in Phase 1.
- [x] Choose provider strategy: provider-agnostic interfaces with concrete defaults.
- [x] Choose default text and image provider: OpenAI.
- [x] Choose default web search provider: Tavily.
- [x] Choose rendering/screenshot tool: Playwright in Docker.
- [x] Choose Phase 1 provider posture: real web search and real image generation.

### Development Checklist

- [ ] Create FastAPI application scaffold.
- [ ] Add `uv` project metadata and lockfile.
- [ ] Add Dockerfile for the app and worker.
- [ ] Add Docker Compose for app, worker, Redis, and Playwright-compatible runtime.
- [ ] Add configuration system for environment variables and secrets.
- [ ] Add SQLite connection management.
- [ ] Add checked-in SQL DDL for schema creation.
- [ ] Add local database reset/recreate command.
- [ ] Add queue worker entrypoint.
- [ ] Add local filesystem artifact storage abstraction.
- [ ] Add text generation provider interface with OpenAI implementation.
- [ ] Add image generation provider interface with OpenAI implementation.
- [ ] Add search provider interface with Tavily implementation.
- [ ] Add static HTML response helpers.
- [ ] Add Playwright screenshot/rendering container path.
- [ ] Add structured logging.
- [ ] Add request/job correlation IDs.
- [ ] Add test framework and CI command.
- [ ] Add seed data or local fixtures for one sample campaign.

### Acceptance Criteria

- [ ] A developer can run the app locally.
- [ ] A developer can run workers locally.
- [ ] The whole stack can run through Docker Compose.
- [ ] Redis is available to Dramatiq workers in Docker.
- [ ] SQLite schema can be created from checked-in DDL.
- [ ] Local database can be wiped and recreated.
- [ ] Artifacts are written to a mounted local filesystem volume.
- [ ] Tavily and OpenAI credentials can be supplied through environment variables.
- [ ] Tests can run with one command.
- [ ] A sample campaign fixture can be loaded.

### Parallelization Notes

Core app scaffolding, Docker setup, SQLite DDL, Redis/Dramatiq setup, provider interfaces, and static HTML helpers can run in parallel. The full worker implementation should wait until the initial domain schemas are stable enough to avoid churn.

## Phase 1: Offline Creative Package Generator

Goal: generate structured creative packages from a human brief using real web search and real image generation, without review UI or Meta publishing.

Detailed tracker: `plans/phase-1-implementation.md`.

### 1. Campaign Brief Module

Research checklist:

- [ ] Define required brief fields for a useful first package.
- [ ] Identify compliance fields that must be first-class data.
- [ ] Review examples of internal ad briefs to decide defaults and validation rules.

Development checklist:

- [ ] Create `campaigns` table.
- [ ] Create `campaign_briefs` table with immutable versions.
- [ ] Implement create brief API.
- [ ] Implement get brief API.
- [ ] Implement brief validation.
- [ ] Add support for cloning a prior brief.
- [ ] Add tests for required fields, forbidden claims, required claims, and invalid launch windows.

Acceptance criteria:

- [ ] A valid brief can be created and retrieved.
- [ ] Invalid briefs fail with field-level errors.
- [ ] Brief versions are immutable after submission.

### 2. Research Digest Module

Research checklist:

- [x] Choose default web search provider: Tavily.
- [ ] Decide what source types are allowed in Phase 1.
- [ ] Define source hygiene rules: citation required, no copying, deduplication, and robots/terms awareness.
- [ ] Define the research digest schema.
- [ ] Create a small fixture set for repeatable tests.

Development checklist:

- [ ] Implement query generation from a campaign brief.
- [ ] Implement search provider interface.
- [ ] Implement Tavily search provider.
- [ ] Implement fixture provider for deterministic local tests.
- [ ] Implement source deduplication.
- [ ] Implement digest generation prompt.
- [ ] Validate digest output against schema.
- [ ] Persist digest and source URLs.
- [ ] Add tests for no-source, duplicate-source, and malformed-source cases.

Acceptance criteria:

- [ ] A brief can produce a persisted research digest.
- [ ] Every digest includes source URLs or explicitly records that fixture/no-source mode was used.
- [ ] Digest content summarizes reusable patterns instead of copying source creative.

### 3. Creative Strategy Module

Research checklist:

- [ ] Define supported concept families.
- [ ] Define diversity dimensions: hook, tone, layout, audience insight, visual motif, proof type, CTA.
- [ ] Define policy-risk categories relevant to the expected product set.

Development checklist:

- [ ] Implement concept generation prompt contract.
- [ ] Create `creative_concepts` table.
- [ ] Validate concept JSON schema.
- [ ] Implement concept diversity scoring.
- [ ] Implement regeneration when concepts are too similar.
- [ ] Store `difference_from_prior_concepts`.
- [ ] Store `policy_risk_notes`.
- [ ] Add tests for duplicate concepts and missing required concept fields.

Acceptance criteria:

- [ ] One brief and digest can produce multiple distinct concepts.
- [ ] Near-duplicate concepts are rejected or flagged.
- [ ] Each concept explains how it differs from the others.

### 4. Concept Package Generation Module

Research checklist:

- [ ] Define ad copy constraints by placement.
- [ ] Define landing page section patterns.
- [ ] Define tracking parameter requirements.
- [ ] Define package-level status lifecycle.

Development checklist:

- [ ] Create `creative_packages` table.
- [ ] Create `ad_variants` table.
- [ ] Create `landing_page_mockups` table.
- [ ] Implement ad copy generation prompt.
- [ ] Implement image prompt generation prompt.
- [ ] Implement landing page spec generation prompt.
- [ ] Generate UTM parameters and internal tracking IDs.
- [ ] Validate generated package JSON.
- [ ] Persist package, variants, landing page mockup, and tracking plan.
- [ ] Add package lifecycle status: `draft`, `generated`, `reviewed`, `approved`, `queued`, `publishing`, `live`, `paused`, `archived`.
- [ ] Add tests for missing CTA, missing destination URL, excessive claims, invalid tracking IDs, and malformed HTML.

Acceptance criteria:

- [ ] A valid brief can produce at least three creative packages.
- [ ] Each package has a concept, ad variants, image prompts, landing page mockup, and tracking plan.
- [ ] Each package is traceable by `creative_package_id`, `concept_id`, and `ad_variant_id`.

### 5. Initial Image Asset Generation

Research checklist:

- [x] Choose default image provider: OpenAI.
- [ ] Define minimum viable generated image dimensions for Phase 1 previews.
- [ ] Define image artifact naming convention.
- [ ] Define provider failure and retry policy for initial generation.

Development checklist:

- [ ] Create `asset_records` table.
- [ ] Implement image generation provider interface.
- [ ] Implement OpenAI image generation provider.
- [ ] Implement image generation job.
- [ ] Store image prompt, provider metadata, original generated file, and local file path.
- [ ] Link generated image assets to ad variants.
- [ ] Add fixture image provider for deterministic tests.
- [ ] Add tests for provider failure, missing image prompt, and duplicate generation.

Acceptance criteria:

- [ ] Image prompts can produce persisted local image assets.
- [ ] Each generated ad variant can reference a generated image asset.
- [ ] Failed image generation jobs are recorded and retryable.

### 6. Local Preview and Manual Export

Research checklist:

- [ ] Decide export format for ad copy, image prompts, landing mockup, and tracking metadata.
- [ ] Decide whether local preview is static files, app-rendered pages, or both.

Development checklist:

- [ ] Implement package detail API.
- [ ] Implement HTML/CSS sanitizer for generated landing mockups.
- [ ] Implement static preview route.
- [ ] Implement manual export endpoint.
- [ ] Store exported artifacts in the local filesystem artifact store.
- [ ] Add tests for preview route, sanitizer rejection, and export completeness.

Acceptance criteria:

- [ ] A generated package can be previewed locally.
- [ ] A generated package can be exported without Meta publishing.
- [ ] Export includes ad copy, image prompts, landing mockup, and tracking metadata.

### Phase 1 Parallelization Notes

Brief schema, Tavily search provider, OpenAI provider interfaces, prompt contracts, and static preview prototype can run in parallel. The full package generator should wait for the concept schema and package schema. Image generation can start once image prompt records and artifact storage are available. Export can start once package persistence exists.

## Phase 2: Asset Generation and Review

Goal: harden generated image assets, add screenshots, artifact validation, and human review workflow.

### 1. Asset Processing and Validation

Research checklist:

- [ ] Define supported placements and image dimensions.
- [ ] Define text-density and brand-safety checks.

Development checklist:

- [ ] Implement resize, crop, thumbnail, and compression jobs.
- [ ] Store prompts, provider response metadata, original assets, and variants.
- [ ] Add tests for provider failure, invalid dimensions, duplicate generation, and rejected assets.

Acceptance criteria:

- [ ] Generated image assets can be resized and thumbnailed.
- [ ] Placement-specific variants are persisted locally.
- [ ] Invalid assets are visible in the package validation results.

### 2. Landing Preview Rendering

Research checklist:

- [x] Choose screenshot renderer: Playwright in Docker.
- [ ] Define mobile and desktop viewport requirements.
- [ ] Define accessibility and contrast checks.

Development checklist:

- [ ] Implement screenshot generation job.
- [ ] Implement HTML/CSS validation.
- [ ] Implement responsive viewport checks.
- [ ] Implement basic accessibility checks.
- [ ] Persist screenshots and validation results.
- [ ] Add tests for broken HTML, missing headings, low contrast, and mobile overflow.

Acceptance criteria:

- [ ] Every package can produce desktop and mobile screenshots.
- [ ] Validation failures are attached to the package for review.
- [ ] Preview artifacts are immutable per package version.

### 3. Review and Approval App

Research checklist:

- [ ] Define approval roles.
- [ ] Define editable fields.
- [ ] Define rejection and regeneration reasons.
- [ ] Define audit trail requirements.

Development checklist:

- [ ] Create `review_decisions` table.
- [ ] Implement package list view.
- [ ] Implement package detail view with ad and landing preview side by side.
- [ ] Show concept rationale, sources, policy notes, claims, and generated artifacts.
- [ ] Implement approve, reject, edit, and request regeneration actions.
- [ ] Implement diff view for edited copy.
- [ ] Enforce approval before publishing.
- [ ] Add tests for review permissions, status transitions, edit history, and audit records.

Acceptance criteria:

- [ ] A reviewer can approve or reject a package.
- [ ] Every review action creates an audit record.
- [ ] Publishing cannot be requested for an unapproved package.

### Phase 2 Parallelization Notes

Asset provider integration, screenshot rendering, and review UI wireframes can run in parallel. The final review screen depends on package persistence and preview artifact contracts. Approval gates should be implemented before any Meta integration work is connected to real credentials.

## Phase 3: Meta Publishing MVP

Goal: publish approved packages through a controlled Meta boundary.

### 1. Meta API Research

Research checklist:

- [ ] Confirm required Meta app type, permissions, and review path.
- [ ] Confirm token types, token lifetimes, and account access model.
- [ ] Confirm campaign, ad set, creative, ad, and image upload payloads.
- [ ] Confirm rate limits and retryable error classes.
- [ ] Confirm validation or dry-run options.
- [ ] Confirm special handling for restricted categories.
- [ ] Confirm naming conventions for campaigns, ad sets, creatives, and ads.

### 2. Meta Integration Service

Development checklist:

- [ ] Create `meta_publish_records` table.
- [ ] Add secrets management for Meta tokens.
- [ ] Implement Meta client wrapper.
- [ ] Implement payload builder from approved package data.
- [ ] Implement image upload flow.
- [ ] Implement creative creation flow.
- [ ] Implement ad creation flow.
- [ ] Implement campaign/ad set selection or creation flow.
- [ ] Implement idempotency keys from `creative_package_id` and `ad_variant_id`.
- [ ] Implement queue-backed publish job.
- [ ] Implement per-account rate limiter.
- [ ] Implement retries and dead-letter handling.
- [ ] Implement dry-run or validation mode where possible.
- [ ] Persist Meta object IDs and raw API responses.
- [ ] Add tests with mocked Meta API responses.

Acceptance criteria:

- [ ] Only approved packages can request publishing.
- [ ] Duplicate publish requests do not create duplicate Meta objects.
- [ ] Partial failures are visible, retryable, and do not lose Meta IDs already created.
- [ ] No component outside the Meta boundary calls Meta directly.

### 3. Launch Controls

Development checklist:

- [ ] Add launch window checks.
- [ ] Add budget cap checks.
- [ ] Add account-level kill switch.
- [ ] Add pause, resume, and archive operations.
- [ ] Add publishing status display in review UI.
- [ ] Add alerts for publish failure, rejected ads, and token expiration.

Acceptance criteria:

- [ ] A package cannot launch outside configured controls.
- [ ] Operators can pause all generated ads for an account.
- [ ] Publish status is auditable from request through completion or failure.

### Phase 3 Parallelization Notes

Meta API research can start during Phase 1. Mocked payload construction can start once package schemas stabilize. Real publishing should wait for review approvals, launch controls, token storage, and idempotent publish records.

## Phase 4: Metrics and Learning Loop

Goal: collect performance data, connect it to creative packages, and produce useful learning.

### 1. Metrics Collection

Research checklist:

- [ ] Confirm available Meta Insights fields and attribution windows.
- [ ] Confirm website analytics source and event schema.
- [ ] Define metric freshness requirements.
- [ ] Define minimum spend and volume thresholds for analysis.

Development checklist:

- [ ] Create `performance_snapshots` table.
- [ ] Create mapping from Meta IDs to internal IDs.
- [ ] Implement scheduled insights ingestion.
- [ ] Implement incremental sync by time window.
- [ ] Implement backfill.
- [ ] Join Meta metrics to landing page analytics by tracking IDs.
- [ ] Add alerts for rejected ads, no delivery, tracking failures, and ingestion failures.
- [ ] Add tests for missing Meta IDs, duplicate snapshots, and partial metric windows.

Acceptance criteria:

- [ ] Metrics can be traced to campaign, concept, package, and ad variant.
- [ ] Sync jobs are idempotent.
- [ ] Missing or delayed metrics are visible.

### 2. Experiment Analysis

Research checklist:

- [ ] Define winner/loser thresholds by campaign goal.
- [ ] Define normalization rules for spend, audience, placement, and launch time.
- [ ] Define how human edits affect attribution to generated concepts.

Development checklist:

- [ ] Create `learning_memories` table.
- [ ] Implement package-level performance summary.
- [ ] Implement concept-family performance summary.
- [ ] Implement minimum data thresholds.
- [ ] Implement recommendations: scale, pause, regenerate, continue testing.
- [ ] Feed structured learnings into future concept generation.
- [ ] Add tests for low-data suppression, spend normalization, and edited-copy attribution.

Acceptance criteria:

- [ ] Reports show performance by concept family, hook, audience, visual style, and landing pattern.
- [ ] Recommendations are not emitted before minimum data thresholds are met.
- [ ] Future generation can reference prior learnings without blindly repeating winners.

### Phase 4 Parallelization Notes

Metrics schema and analytics event design can start early. Actual performance analysis should wait until either real published ads exist or representative imported data is available.

## Phase 5: Scale and Governance

Goal: harden the system for more volume, more accounts, and stricter controls.

Research checklist:

- [ ] Define multi-account ownership and permissions.
- [ ] Define budget governance policy.
- [ ] Define retention policy for generated artifacts and model logs.
- [ ] Define advanced policy review needs for restricted categories.

Development checklist:

- [ ] Add multi-account support.
- [ ] Add account-level budget governance.
- [ ] Add bulk review workflows.
- [ ] Add experiment scheduler.
- [ ] Add concept fatigue detection.
- [ ] Add regression tests for generated HTML/CSS.
- [ ] Add queue concurrency controls.
- [ ] Add operational dashboards.
- [ ] Add artifact retention jobs.

Acceptance criteria:

- [ ] Operators can safely manage multiple ad accounts.
- [ ] Spend controls are enforced across generated campaigns.
- [ ] High-volume generation does not bypass review, audit, or policy controls.

## Cross-Cutting Checklists

### Data and Schema

- [ ] Every generated artifact has a stable internal ID.
- [ ] Every package includes `creative_package_id`, `concept_id`, and `ad_variant_id`.
- [ ] Generated artifacts are immutable after review starts.
- [ ] Edits create new versions or explicit audit records.
- [ ] Large artifacts live in the local filesystem artifact store, not relational rows.
- [ ] Model inputs and outputs are retained for debugging and audit where legally permitted.

### Prompt and Model Contracts

- [ ] Every model output has a JSON schema.
- [ ] Every prompt has a version.
- [ ] Failed schema validation triggers retry or reviewable failure.
- [ ] Prompts include brand constraints, forbidden claims, required claims, and policy notes.
- [ ] Generation avoids copying competitor creative and stores source citations separately.
- [ ] Tests cover malformed model output.

### Security and Compliance

- [ ] Meta tokens are stored only in a secrets manager.
- [ ] Phase 1 has no auth and must stay local-only.
- [ ] Internal users are authenticated before shared review environments or publishing.
- [ ] Approval permissions are role-based.
- [ ] Restricted category handling is explicit.
- [ ] Spend requires human approval.
- [ ] All publish payloads are auditable.
- [ ] User data and conversion tracking consent requirements are documented.

### Observability

- [ ] Every request and job has a correlation ID.
- [ ] Generation success/failure is tracked.
- [ ] Queue latency is tracked.
- [ ] Time from brief to reviewable package is tracked.
- [ ] Review approval rate is tracked.
- [ ] Publishing success/failure is tracked.
- [ ] Metric sync lag is tracked.
- [ ] Alerts exist for publish failures, rejected ads, spend limits, token expiration, and ingestion failures.

### Testing

- [ ] Unit tests cover schema validation and domain logic.
- [ ] Integration tests cover brief-to-package generation with fixtures.
- [ ] Worker tests cover retries and idempotency.
- [ ] Preview tests cover sanitizer and rendering failures.
- [ ] Meta tests use mocked API responses.
- [ ] Review workflow tests cover status transitions and permissions.
- [ ] Metrics tests cover idempotent sync and missing data.

## Suggested Execution Order

1. Phase 0 foundation.
2. Phase 1 brief, schemas, Tavily research, concepts, packages, initial image generation, local preview, export.
3. Phase 2 assets, screenshots, review app, approval gates.
4. Phase 3 Meta API research, mocked publisher, launch controls, real publishing.
5. Phase 4 metrics ingestion, reporting, learning memory.
6. Phase 5 scale and governance.

## First Two-Week Slice

Recommended scope:

- [ ] App scaffold.
- [ ] Docker Compose for app, worker, Redis, and local volumes.
- [ ] SQLite DDL and reset/recreate command.
- [ ] Campaign brief schema and API.
- [ ] Creative package schema.
- [ ] Search provider interface with Tavily implementation.
- [ ] Text and image provider interfaces with OpenAI implementations.
- [ ] Prompt contracts for research digest, concepts, and package generation.
- [ ] Worker entrypoint for offline generation.
- [ ] Initial image generation job.
- [ ] Local package preview route.
- [ ] Manual export.
- [ ] Tests for brief validation and brief-to-package generation with fixture providers.

Out of scope for the first slice:

- [ ] Real Meta publishing.
- [ ] Metrics ingestion.
- [ ] Automated optimization.
- [ ] Multi-account governance.
