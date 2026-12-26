# AgentJobs

**The job board for people who build AI Agents.**

AgentJobs is a validation-stage product experiment exploring whether AI Agent developers and the companies hiring them need a dedicated job platform, rather than another generic AI/ML job board.

This repository does **not** contain a finished job platform. It contains the market-validation system built before committing to platform development: a landing-page experiment, a developer survey instrument, structured validation schemas, competitor research, and a metrics pipeline that turns collected evidence into an explicit go / no-go decision.

## Why this project exists

The hypothesis is that generic job platforms underserve both sides of the AI Agent hiring market:

- AI Agent developers struggle to find roles that are genuinely about building agents, rather than generic AI/ML work.
- Companies struggle to reach developers with agent-specific skills such as LangGraph, tool calling, workflow automation, RAG, and LLM application engineering.
- Skill requirements for agent roles are difficult to express with generic job-board taxonomies.

AgentJobs tests that hypothesis before building the full marketplace.

## Current status

Validation stage. The implemented scope is the evidence-collection and decision system:

- Landing page with three value-proposition variants and server-side A/B assignment
- Email subscription capture with source-channel and variant attribution
- A 14-question developer survey instrument with machine-checked metric bindings
- Interview, company, survey, subscriber, social-post, and competitor data schemas
- Competitor research covering 36 platforms
- A validation metrics pipeline with explicit pass / fail thresholds
- Deployment configuration for Railway and Render

The full job platform — developer/company accounts, job posting, search, skill-tag matching, applications, and messaging — is specified as a conditional MVP and is only justified if the validation metrics pass.

## Repository map

| Path | Purpose |
| --- | --- |
| `landing/` | Zero-dependency Python landing page, A/B variants, subscription API, SQLite storage, privacy page, deployment and promotion guides |
| `survey/` | Developer demand survey: human-readable instrument, machine-readable questions, consistency checker, and tests |
| `validation/` | Data schemas, CSV templates, interview guides, survey distribution plan, competitor research, and metrics computation |
| `.spec-workflow/specs/agentjobs/` | Product requirements, MVP boundaries, design, risk analysis, validation metrics, technology decisions, and task plan |
| `railway.json`, `render.yaml` | Deployment configuration for the landing service |

## Quick start

The validation tools use the Python standard library and require Python 3.9+.

Run the landing page:

```bash
python3 landing/server.py
```

Then open:

- Landing page: `http://127.0.0.1:8000/`
- Privacy page: `http://127.0.0.1:8000/privacy`

Validate the survey instrument:

```bash
python3 survey/check_instrument.py
```

Prepare validation data from the templates and compute metrics:

```bash
mkdir -p validation/data
cp validation/schemas/templates/*.csv validation/data/
python3 validation/compute_metrics.py --data-dir validation/data
```

Run the tests:

```bash
python3 -m unittest discover -s landing/tests
python3 -m unittest discover -s survey/tests
python3 -m unittest discover -s validation/tests
```

## Engineering decisions

- **Validation before platform development.** The repository intentionally separates market validation from the conditional platform MVP, so weak evidence cannot be hidden behind feature work.
- **Attribution is built into data collection.** Landing-page variants are assigned server-side, stored in a sticky cookie, and recorded with each subscription and source channel.
- **Missing data is not treated as zero.** The metrics pipeline distinguishes missing columns, invalid values, zero denominators, and insufficient sample sizes instead of silently producing misleading conclusions.
- **Thresholds live in the specification.** Validation thresholds are parsed from the metrics document at runtime, keeping the decision rules and executable checks in sync.
- **Zero-dependency validation stack.** The landing page, survey checker, and metrics pipeline use Python's standard library to minimize setup and operational complexity during validation.
- **Explicit MVP boundaries.** Advanced matching, community features, salary analytics, native mobile apps, HR integrations, and complex payments are excluded from the first platform MVP.

## What is not implemented yet

- Developer and company accounts
- Job posting, search, applications, and messaging
- Email delivery and double opt-in confirmation
- Production job matching
- A public production deployment guarantee

These are deliberate boundaries, not hidden gaps. The next product decision depends on the validation evidence.

## Contribution and authorship

AgentJobs is an original solo-founder project by Alan Zheng. This repository documents the product hypothesis, validation design, implementation, competitor research, and decision framework created for the project.

## License

No license has been granted yet. All rights reserved unless a license file is added to this repository.
