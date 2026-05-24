# Phase 1 Implementation Plan: Offline Creative Package Generator

## Goal

Build a Docker-first FastAPI application that accepts a campaign brief, performs real web research through a provider interface, generates creative concepts and packages through model provider interfaces, generates initial image assets, stores everything in SQLite and the local filesystem, and exposes static HTML views for local preview and manual export.

Phase 1 does not include review workflow, authentication, Meta publishing, performance metrics, or automated optimization.

## Chosen Stack

- **API/app**: Python + FastAPI.
- **UI**: static HTML responses, no React or frontend framework.
- **Database**: SQLite.
- **Schema management**: raw SQL DDL, no migration framework.
- **Queue**: Dramatiq + Redis.
- **Runtime**: Docker-first with Docker Compose.
- **Dependency management**: `uv`.
- **Text generation**: provider interface, OpenAI default.
- **Image generation**: provider interface, OpenAI default.
- **Web search**: provider interface, Tavily default.
- **Artifacts**: local filesystem mounted as a Docker volume.
- **HTML rendering/screenshots**: Playwright in Docker is available, but screenshot jobs are Phase 2 unless needed for smoke checks.
- **Auth**: none in Phase 1. Phase 1 must remain local-only.

## Phase 1 Non-Goals

- [ ] No Meta API integration.
- [ ] No ad account credentials.
- [ ] No spend, launch, pause, or budget controls.
- [ ] No user login.
- [ ] No production landing pages.
- [ ] No React or app frontend framework.
- [ ] No database migrations.
- [ ] No metrics ingestion.
- [ ] No automated winner/loser recommendations.

## Definition of Done

- [ ] `docker compose up` starts the app, worker, and Redis.
- [ ] SQLite schema can be created from checked-in DDL.
- [ ] Local database can be wiped and recreated with one command.
- [ ] A campaign brief can be submitted through an API endpoint.
- [ ] A generation job can run from brief to creative packages.
- [ ] Tavily-backed research can produce a persisted research digest.
- [ ] OpenAI-backed text generation can produce concepts, ad variants, image prompts, and landing mockups.
- [ ] OpenAI-backed image generation can produce local image artifacts.
- [ ] Generated packages are visible through static HTML pages.
- [ ] Generated packages can be manually exported.
- [ ] Tests pass with one command.
- [ ] Fixture providers allow deterministic tests without real provider calls.

## Proposed Repository Structure

```text
.
|-- app/
|   |-- __init__.py
|   |-- main.py
|   |-- config.py
|   |-- db.py
|   |-- ids.py
|   |-- logging.py
|   |-- routes/
|   |   |-- __init__.py
|   |   |-- briefs.py
|   |   |-- packages.py
|   |   |-- previews.py
|   |   `-- exports.py
|   |-- domain/
|   |   |-- __init__.py
|   |   |-- briefs.py
|   |   |-- research.py
|   |   |-- concepts.py
|   |   |-- packages.py
|   |   |-- assets.py
|   |   `-- artifacts.py
|   |-- providers/
|   |   |-- __init__.py
|   |   |-- text.py
|   |   |-- image.py
|   |   |-- search.py
|   |   |-- openai_text.py
|   |   |-- openai_image.py
|   |   |-- tavily_search.py
|   |   `-- fixtures.py
|   |-- prompts/
|   |   |-- research_digest.md
|   |   |-- creative_concepts.md
|   |   |-- creative_package.md
|   |   `-- landing_mockup.md
|   |-- schemas/
|   |   |-- __init__.py
|   |   |-- brief.py
|   |   |-- research_digest.py
|   |   |-- concept.py
|   |   |-- creative_package.py
|   |   |-- asset.py
|   |   `-- export.py
|   |-- services/
|   |   |-- __init__.py
|   |   |-- brief_service.py
|   |   |-- generation_service.py
|   |   |-- research_service.py
|   |   |-- concept_service.py
|   |   |-- package_service.py
|   |   |-- asset_service.py
|   |   `-- export_service.py
|   |-- storage/
|   |   |-- __init__.py
|   |   |-- artifacts.py
|   |   `-- repositories.py
|   |-- templates/
|   |   |-- index.html
|   |   |-- package_list.html
|   |   |-- package_detail.html
|   |   |-- landing_preview.html
|   |   `-- error.html
|   `-- workers/
|       |-- __init__.py
|       |-- broker.py
|       `-- jobs.py
|-- db/
|   |-- schema.sql
|   `-- seed.sql
|-- scripts/
|   |-- reset_db.sh
|   |-- run_app.sh
|   |-- run_worker.sh
|   `-- generate_sample.sh
|-- tests/
|   |-- test_briefs.py
|   |-- test_research.py
|   |-- test_generation.py
|   |-- test_assets.py
|   |-- test_exports.py
|   `-- fixtures/
|       |-- sample_brief.json
|       |-- sample_research.json
|       `-- sample_package.json
|-- artifacts/
|   `-- .gitkeep
|-- docker-compose.yml
|-- Dockerfile
|-- pyproject.toml
|-- uv.lock
`-- README.md
```

## Docker and Runtime Checklist

### Docker Compose Services

- [ ] `app`: FastAPI server.
- [ ] `worker`: Dramatiq worker.
- [ ] `redis`: Redis broker.
- [ ] Shared SQLite volume mounted into `app` and `worker`.
- [ ] Shared artifact volume mounted into `app` and `worker`.

### Required Environment Variables

- [ ] `DATABASE_PATH=/data/app.db`
- [ ] `ARTIFACT_ROOT=/artifacts`
- [ ] `REDIS_URL=redis://redis:6379/0`
- [ ] `TEXT_PROVIDER=openai`
- [ ] `IMAGE_PROVIDER=openai`
- [ ] `SEARCH_PROVIDER=tavily`
- [ ] `OPENAI_API_KEY`
- [ ] `TAVILY_API_KEY`
- [ ] `USE_FIXTURE_PROVIDERS=false`
- [ ] `LOG_LEVEL=info`

### Runtime Tasks

- [ ] Add Dockerfile with `uv` install path.
- [ ] Add Docker Compose app command.
- [ ] Add Docker Compose worker command.
- [ ] Mount `./artifacts` into `/artifacts`.
- [ ] Mount SQLite data volume into `/data`.
- [ ] Confirm app can connect to Redis.
- [ ] Confirm worker can connect to Redis.
- [ ] Confirm app and worker can both access SQLite.
- [ ] Confirm app and worker can both access artifact storage.

## Database DDL

Use raw SQL in `db/schema.sql`. IDs should be application-generated strings, not SQLite autoincrement IDs.

### Tables

- [ ] `campaigns`
- [ ] `campaign_briefs`
- [ ] `research_digests`
- [ ] `creative_concepts`
- [ ] `creative_packages`
- [ ] `ad_variants`
- [ ] `landing_page_mockups`
- [ ] `asset_records`
- [ ] `generation_jobs`
- [ ] `artifact_records`

### Minimum Columns

#### `campaigns`

- [ ] `campaign_id text primary key`
- [ ] `name text not null`
- [ ] `created_at text not null`
- [ ] `updated_at text not null`

#### `campaign_briefs`

- [ ] `brief_id text primary key`
- [ ] `campaign_id text not null`
- [ ] `brief_version integer not null`
- [ ] `product_id text`
- [ ] `target_audience text not null`
- [ ] `offer text not null`
- [ ] `campaign_goal text not null`
- [ ] `brand_constraints_json text not null`
- [ ] `forbidden_claims_json text not null`
- [ ] `required_claims_json text not null`
- [ ] `landing_page_destination_type text not null`
- [ ] `budget_range text`
- [ ] `geo text`
- [ ] `language text not null`
- [ ] `review_owner text`
- [ ] `launch_window text`
- [ ] `created_at text not null`

#### `research_digests`

- [ ] `research_digest_id text primary key`
- [ ] `campaign_id text not null`
- [ ] `brief_id text not null`
- [ ] `queries_used_json text not null`
- [ ] `source_urls_json text not null`
- [ ] `observed_hooks_json text not null`
- [ ] `visual_patterns_json text not null`
- [ ] `copy_patterns_json text not null`
- [ ] `landing_page_patterns_json text not null`
- [ ] `risks_or_policy_notes_json text not null`
- [ ] `opportunities_json text not null`
- [ ] `raw_provider_response_json text`
- [ ] `created_at text not null`

#### `creative_concepts`

- [ ] `concept_id text primary key`
- [ ] `campaign_id text not null`
- [ ] `brief_id text not null`
- [ ] `research_digest_id text not null`
- [ ] `concept_family text not null`
- [ ] `hook text not null`
- [ ] `audience_insight text not null`
- [ ] `message_angle text not null`
- [ ] `visual_style text not null`
- [ ] `landing_page_narrative text not null`
- [ ] `proof_points_json text not null`
- [ ] `cta text not null`
- [ ] `difference_from_prior_concepts text not null`
- [ ] `policy_risk_notes_json text not null`
- [ ] `created_at text not null`

#### `creative_packages`

- [ ] `creative_package_id text primary key`
- [ ] `campaign_id text not null`
- [ ] `brief_id text not null`
- [ ] `concept_id text not null`
- [ ] `research_digest_id text not null`
- [ ] `tracking_plan_json text not null`
- [ ] `review_status text not null default 'generated'`
- [ ] `meta_publish_status text not null default 'not_applicable'`
- [ ] `created_at text not null`
- [ ] `updated_at text not null`

#### `ad_variants`

- [ ] `ad_variant_id text primary key`
- [ ] `creative_package_id text not null`
- [ ] `placement_targets_json text not null`
- [ ] `primary_text text not null`
- [ ] `headline text not null`
- [ ] `description text`
- [ ] `cta text not null`
- [ ] `image_prompt text not null`
- [ ] `image_asset_id text`
- [ ] `destination_url text not null`
- [ ] `utm_parameters_json text not null`
- [ ] `status text not null default 'generated'`
- [ ] `created_at text not null`

#### `landing_page_mockups`

- [ ] `landing_page_id text primary key`
- [ ] `creative_package_id text not null`
- [ ] `slug text not null`
- [ ] `html text not null`
- [ ] `css text not null`
- [ ] `visual_style_tokens_json text not null`
- [ ] `sections_json text not null`
- [ ] `conversion_goal text not null`
- [ ] `tracking_events_json text not null`
- [ ] `preview_url text`
- [ ] `created_at text not null`

#### `asset_records`

- [ ] `asset_id text primary key`
- [ ] `creative_package_id text not null`
- [ ] `ad_variant_id text`
- [ ] `asset_type text not null`
- [ ] `provider text not null`
- [ ] `prompt text`
- [ ] `local_path text not null`
- [ ] `mime_type text`
- [ ] `width integer`
- [ ] `height integer`
- [ ] `provider_response_json text`
- [ ] `status text not null`
- [ ] `created_at text not null`

#### `generation_jobs`

- [ ] `generation_job_id text primary key`
- [ ] `brief_id text not null`
- [ ] `status text not null`
- [ ] `step text not null`
- [ ] `error_message text`
- [ ] `created_at text not null`
- [ ] `updated_at text not null`

#### `artifact_records`

- [ ] `artifact_id text primary key`
- [ ] `creative_package_id text`
- [ ] `artifact_type text not null`
- [ ] `local_path text not null`
- [ ] `metadata_json text not null`
- [ ] `created_at text not null`

### Database Checklist

- [ ] Create `db/schema.sql`.
- [ ] Create `scripts/reset_db.sh`.
- [ ] Add repository functions for each table.
- [ ] Store JSON as text with application-level validation.
- [ ] Add indexes for `campaign_id`, `brief_id`, `creative_package_id`, and `created_at`.
- [ ] Add tests that reset the database and create the schema from scratch.

## Domain Schemas

Use Pydantic models for API input/output and model/provider output validation.

### Brief Schema

- [ ] `CampaignBriefCreate`
- [ ] `CampaignBrief`
- [ ] Validate required fields.
- [ ] Validate `language` default.
- [ ] Validate forbidden and required claims are arrays.
- [ ] Validate launch window as text in Phase 1, no scheduling logic.

### Research Digest Schema

- [ ] `ResearchQuerySet`
- [ ] `ResearchSource`
- [ ] `ResearchDigest`
- [ ] Require source URLs for real provider mode.
- [ ] Allow fixture/no-source mode only when `USE_FIXTURE_PROVIDERS=true`.

### Concept Schema

- [ ] `CreativeConcept`
- [ ] `CreativeConceptSet`
- [ ] Require `difference_from_prior_concepts`.
- [ ] Require `policy_risk_notes`.
- [ ] Require at least three concepts per generation run.

### Package Schema

- [ ] `CreativePackage`
- [ ] `AdVariant`
- [ ] `LandingPageMockup`
- [ ] `TrackingPlan`
- [ ] Require `creative_package_id`.
- [ ] Require `concept_id`.
- [ ] Require every ad variant to have `ad_variant_id`.
- [ ] Require every ad variant to have UTM parameters.

### Asset Schema

- [ ] `ImageGenerationRequest`
- [ ] `ImageGenerationResult`
- [ ] `AssetRecord`
- [ ] Require local path after persistence.
- [ ] Record provider metadata.
- [ ] Record failed status and error text for failed jobs.

## Provider Interfaces

### Text Provider

Interface:

```python
class TextProvider:
    async def generate_json(self, *, prompt_name: str, input: dict, schema: type) -> dict:
        ...
```

Checklist:

- [ ] Define provider interface.
- [ ] Implement OpenAI provider.
- [ ] Implement fixture provider.
- [ ] Add timeout handling.
- [ ] Add schema validation after generation.
- [ ] Store prompt name and version in logs or provider metadata.
- [ ] Add tests for malformed JSON and schema rejection.

### Search Provider

Interface:

```python
class SearchProvider:
    async def search(self, *, queries: list[str], max_results: int) -> list[dict]:
        ...
```

Checklist:

- [ ] Define provider interface.
- [ ] Implement Tavily provider.
- [ ] Implement fixture provider.
- [ ] Deduplicate URLs.
- [ ] Store query strings.
- [ ] Store source URLs.
- [ ] Add tests for empty results and duplicate URLs.

### Image Provider

Interface:

```python
class ImageProvider:
    async def generate_image(self, *, prompt: str, output_path: str, size: str) -> dict:
        ...
```

Checklist:

- [ ] Define provider interface.
- [ ] Implement OpenAI provider.
- [ ] Implement fixture provider.
- [ ] Persist generated files to artifact storage.
- [ ] Return width, height, MIME type, provider metadata, and local path.
- [ ] Add tests for provider failure and missing output file.

## Artifact Storage

Root: `ARTIFACT_ROOT`.

Suggested layout:

```text
artifacts/
|-- campaigns/
|   `-- {campaign_id}/
|       `-- packages/
|           `-- {creative_package_id}/
|               |-- ads/
|               |   `-- {ad_variant_id}.png
|               |-- landing/
|               |   |-- index.html
|               |   `-- style.css
|               |-- exports/
|               |   `-- package.json
|               `-- logs/
|                   `-- generation.json
```

Checklist:

- [ ] Implement path builder helpers.
- [ ] Prevent path traversal.
- [ ] Create directories before writing.
- [ ] Write generated images.
- [ ] Write landing HTML/CSS export files.
- [ ] Write package JSON export file.
- [ ] Add tests for artifact path creation.

## Worker Jobs

Use Dramatiq jobs with JSON-serializable payloads.

### Job: `generate_creative_packages`

Payload:

```json
{
  "brief_id": "brief_...",
  "num_concepts": 3,
  "packages_per_concept": 1
}
```

Steps:

- [ ] Load brief.
- [ ] Create `generation_jobs` row.
- [ ] Generate research queries.
- [ ] Call search provider.
- [ ] Generate and persist research digest.
- [ ] Generate concepts.
- [ ] Score concept diversity.
- [ ] Persist concepts.
- [ ] Generate packages.
- [ ] Persist packages, ad variants, and landing mockups.
- [ ] Enqueue image generation jobs.
- [ ] Mark generation job complete or failed.

### Job: `generate_ad_image`

Payload:

```json
{
  "creative_package_id": "pkg_...",
  "ad_variant_id": "adv_..."
}
```

Steps:

- [ ] Load ad variant.
- [ ] Build artifact path.
- [ ] Call image provider.
- [ ] Persist `asset_records` row.
- [ ] Update `ad_variants.image_asset_id`.
- [ ] Record failure and retry eligibility if provider fails.

### Worker Checklist

- [ ] Configure Dramatiq broker from `REDIS_URL`.
- [ ] Add worker entrypoint.
- [ ] Ensure jobs are idempotent enough for retries.
- [ ] Add job status updates.
- [ ] Add structured logs with `generation_job_id`.
- [ ] Add tests with fixture providers.

## API Routes

### Brief Routes

- [ ] `POST /api/briefs`
  - Creates campaign and brief or creates brief under existing campaign.
  - Returns `brief_id` and `campaign_id`.

- [ ] `GET /api/briefs/{brief_id}`
  - Returns persisted brief.

- [ ] `POST /api/briefs/{brief_id}/generate`
  - Enqueues `generate_creative_packages`.
  - Returns `generation_job_id`.

### Package Routes

- [ ] `GET /api/packages`
  - Lists generated packages.

- [ ] `GET /api/packages/{creative_package_id}`
  - Returns package detail with concept, ad variants, landing mockup, assets, and tracking metadata.

- [ ] `GET /api/packages/{creative_package_id}/export`
  - Returns package JSON export or writes export artifact and returns path.

### Job Routes

- [ ] `GET /api/jobs/{generation_job_id}`
  - Returns generation job status.

## Static HTML Routes

No frontend framework. Use static HTML string builders or simple templates without client-side build tooling.

- [ ] `GET /`
  - Links to package list and sample brief instructions.

- [ ] `GET /packages`
  - Static HTML list of generated packages.

- [ ] `GET /packages/{creative_package_id}`
  - Static HTML package detail with ad variants, image assets, concept rationale, research summary, and landing preview link.

- [ ] `GET /packages/{creative_package_id}/landing`
  - Renders generated landing mockup HTML/CSS as a visual preview.

- [ ] `GET /packages/{creative_package_id}/export`
  - Triggers or displays manual export path.

Checklist:

- [ ] Escape all stored text by default.
- [ ] Render generated landing mockups in a constrained preview route.
- [ ] Add clear local-only warning in server logs, not as primary UI copy.
- [ ] Add tests for package list, package detail, and landing preview routes.

## Prompt Contracts

Prompts should be versioned by file name or metadata inside each prompt.

### `research_digest.md`

Input:

- [ ] Campaign brief.
- [ ] Search queries.
- [ ] Search results.

Output:

- [ ] `ResearchDigest` JSON.
- [ ] Source URLs.
- [ ] Observed hooks.
- [ ] Visual patterns.
- [ ] Copy patterns.
- [ ] Landing page patterns.
- [ ] Risks or policy notes.
- [ ] Opportunities.

### `creative_concepts.md`

Input:

- [ ] Campaign brief.
- [ ] Research digest.
- [ ] Number of concepts.

Output:

- [ ] `CreativeConceptSet` JSON.
- [ ] At least three concepts.
- [ ] Concept family.
- [ ] Hook.
- [ ] Audience insight.
- [ ] Message angle.
- [ ] Visual style.
- [ ] Landing page narrative.
- [ ] Proof points.
- [ ] CTA.
- [ ] Difference from prior concepts.
- [ ] Policy risk notes.

### `creative_package.md`

Input:

- [ ] Campaign brief.
- [ ] Research digest.
- [ ] Creative concept.

Output:

- [ ] `CreativePackage` JSON.
- [ ] Ad variants.
- [ ] Image prompts.
- [ ] Landing page mockup.
- [ ] Tracking plan.
- [ ] UTM parameters.

### `landing_mockup.md`

Input:

- [ ] Creative concept.
- [ ] Campaign brief.
- [ ] Visual style tokens.

Output:

- [ ] HTML.
- [ ] CSS.
- [ ] Section list.
- [ ] Conversion goal.
- [ ] Tracking events.

Prompt checklist:

- [ ] Every prompt includes brand constraints.
- [ ] Every prompt includes forbidden claims.
- [ ] Every prompt includes required claims.
- [ ] Every prompt instructs the model not to copy competitor creative.
- [ ] Every prompt requires schema-valid JSON.
- [ ] Every prompt has fixture tests.

## Validation Rules

- [ ] Brief must include target audience, offer, campaign goal, landing page destination type, and language.
- [ ] Research digest must include source URLs in real-provider mode.
- [ ] Concepts must be distinct by concept family, hook, and visual style.
- [ ] Packages must include at least one ad variant.
- [ ] Ad variants must include CTA, destination URL, image prompt, and UTM parameters.
- [ ] Landing mockup must include HTML and CSS.
- [ ] Generated HTML must not include external scripts.
- [ ] Generated HTML must not include forms that submit to real external endpoints.
- [ ] Image generation requires non-empty prompt.
- [ ] Export requires package, ad variants, landing mockup, and tracking plan.

## Testing Plan

### Unit Tests

- [ ] Brief validation.
- [ ] ID generation.
- [ ] SQLite repository create/read operations.
- [ ] Artifact path builders.
- [ ] Provider selection from config.
- [ ] Schema validation for model outputs.
- [ ] UTM generation.
- [ ] HTML sanitizer.

### Integration Tests

- [ ] Reset database from DDL.
- [ ] Create brief through API.
- [ ] Enqueue generation job with fixture providers.
- [ ] Generate research digest with fixture provider.
- [ ] Generate concepts with fixture text provider.
- [ ] Generate package with fixture text provider.
- [ ] Generate image asset with fixture image provider.
- [ ] View package detail HTML.
- [ ] Export package JSON.

### Provider Smoke Tests

These should be opt-in and skipped by default unless credentials are present.

- [ ] Tavily search smoke test.
- [ ] OpenAI text generation smoke test.
- [ ] OpenAI image generation smoke test.

### Docker Tests

- [ ] App starts in Docker.
- [ ] Worker starts in Docker.
- [ ] Redis is reachable from app and worker.
- [ ] SQLite file is created in mounted volume.
- [ ] Artifact file is created in mounted volume.

## Parallel Implementation Workstreams

### Track A: Runtime Foundation

Can start immediately.

- [ ] `uv` project setup.
- [ ] Dockerfile.
- [ ] Docker Compose.
- [ ] Config loading.
- [ ] Logging.
- [ ] Redis/Dramatiq wiring.
- [ ] SQLite connection helper.
- [ ] Reset database script.

Depends on:

- [ ] None.

### Track B: Data Model and Repositories

Can start immediately after DDL outline is accepted.

- [ ] `db/schema.sql`.
- [ ] Repository helpers.
- [ ] Pydantic schemas.
- [ ] ID helpers.
- [ ] Fixture seed data.

Depends on:

- [ ] Agreement on minimum Phase 1 tables.

### Track C: Provider Interfaces

Can start immediately.

- [ ] Text provider interface.
- [ ] Search provider interface.
- [ ] Image provider interface.
- [ ] Fixture providers.
- [ ] OpenAI text provider.
- [ ] OpenAI image provider.
- [ ] Tavily search provider.

Depends on:

- [ ] Config loading from Track A.

### Track D: Generation Pipeline

Can start after Track B schemas and Track C fixture providers exist.

- [ ] Research service.
- [ ] Concept generation service.
- [ ] Package generation service.
- [ ] Asset generation service.
- [ ] Generation worker jobs.
- [ ] Job status records.

Depends on:

- [ ] Domain schemas.
- [ ] Repository helpers.
- [ ] Fixture providers.

### Track E: API and Static HTML

Can start after Track B has initial repositories.

- [ ] Brief API.
- [ ] Generate endpoint.
- [ ] Job status endpoint.
- [ ] Package API.
- [ ] Package list HTML.
- [ ] Package detail HTML.
- [ ] Landing preview route.
- [ ] Export route.

Depends on:

- [ ] Repository helpers.
- [ ] Static HTML helper pattern.

### Track F: Tests and Verification

Can start once each track exposes first usable functions.

- [ ] Unit tests.
- [ ] Integration tests with fixture providers.
- [ ] Docker smoke checks.
- [ ] Optional real-provider smoke tests.

Depends on:

- [ ] Test framework setup.
- [ ] Fixture providers.

## Suggested Agent Assignments

For multiple Codex agents, split work this way:

- [ ] Agent 1: Docker, `uv`, config, logging, Redis/Dramatiq, SQLite reset.
- [ ] Agent 2: DDL, repositories, domain schemas, ID helpers.
- [ ] Agent 3: provider interfaces, fixture providers, OpenAI providers, Tavily provider.
- [ ] Agent 4: generation services and worker jobs.
- [ ] Agent 5: API routes, static HTML routes, export path.
- [ ] Agent 6: tests, fixtures, Docker smoke verification.

Coordination rule:

- [ ] Track B owns schema names and IDs.
- [ ] Track C owns provider interfaces.
- [ ] Track D consumes schemas and providers, but does not change their contracts without updating the plan.
- [ ] Track E consumes repositories and services, but does not embed provider logic.

## Phase 1 Task Checklist

### Foundation

- [ ] Create `pyproject.toml`.
- [ ] Add `uv.lock`.
- [ ] Add Dockerfile.
- [ ] Add `docker-compose.yml`.
- [ ] Add FastAPI app entrypoint.
- [ ] Add Dramatiq worker entrypoint.
- [ ] Add Redis broker config.
- [ ] Add app config module.
- [ ] Add logging module.

### Database

- [ ] Add `db/schema.sql`.
- [ ] Add `scripts/reset_db.sh`.
- [ ] Add SQLite helper.
- [ ] Add repository functions.
- [ ] Add schema reset test.

### Providers

- [ ] Add text provider interface.
- [ ] Add image provider interface.
- [ ] Add search provider interface.
- [ ] Add fixture providers.
- [ ] Add OpenAI text provider.
- [ ] Add OpenAI image provider.
- [ ] Add Tavily search provider.
- [ ] Add provider smoke tests, skipped by default.

### Generation

- [ ] Add prompt files.
- [ ] Add research service.
- [ ] Add concept service.
- [ ] Add package service.
- [ ] Add asset service.
- [ ] Add generation worker job.
- [ ] Add image worker job.
- [ ] Add generation status tracking.

### API and HTML

- [ ] Add brief create endpoint.
- [ ] Add brief get endpoint.
- [ ] Add generation enqueue endpoint.
- [ ] Add job status endpoint.
- [ ] Add package list endpoint.
- [ ] Add package detail endpoint.
- [ ] Add package export endpoint.
- [ ] Add index HTML route.
- [ ] Add package list HTML route.
- [ ] Add package detail HTML route.
- [ ] Add landing preview route.

### Export

- [ ] Write landing HTML artifact.
- [ ] Write landing CSS artifact.
- [ ] Write package JSON artifact.
- [ ] Include ad copy.
- [ ] Include image prompts.
- [ ] Include image asset paths.
- [ ] Include UTM parameters.
- [ ] Include research sources.

### Verification

- [ ] Run unit tests.
- [ ] Run integration tests with fixture providers.
- [ ] Run Docker Compose smoke test.
- [ ] Run optional Tavily smoke test.
- [ ] Run optional OpenAI text smoke test.
- [ ] Run optional OpenAI image smoke test.
- [ ] Generate one real package from a sample brief.
- [ ] Confirm package preview renders.
- [ ] Confirm export artifact exists.

## Open Questions Before Coding

- [ ] Which OpenAI text model should be the default?
- [ ] Which OpenAI image model and size should be the default?
- [ ] What should the first sample product/offer be?
- [ ] Should generated landing mockup HTML be stored exactly as produced, sanitized version only, or both?
- [ ] Should package generation create one package per concept or multiple variants per concept in Phase 1?
- [ ] Should real-provider smoke tests run manually only, or under an explicit environment flag in CI?
