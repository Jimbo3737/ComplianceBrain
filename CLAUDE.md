# ComplianceBrain — NZGCP Compliance Engine

## What This Project Is

A compliance engine for **New Zealand Growth Capital Partners (NZGCP)**, a 100% Crown-owned venture capital agency. NZGCP invests in early-stage NZ tech companies via two funds:
- **Elevate NZ Venture Fund** — venture capital investments (up to NZD 5M per deal)
- **Aspire NZ Seed Fund** — seed-stage investments (up to NZD 1M per deal)

The engine evaluates investment proposals against NZ regulatory obligations and responsible investment standards before any capital is committed. A mistake here means Crown liability — so correctness and auditability are paramount.

## Development Branch

All development goes on: `claude/nzgcp-compliance-engine-YOJky`

Never push to main without an explicit request.

## Tech Stack

| Layer | Choice | Rationale |
|---|---|---|
| Language | Python 3.12 | Strong data/AI ecosystem, type safety via Pydantic |
| API framework | FastAPI | Async-native, Pydantic integration, OpenAPI docs |
| Schema validation | Pydantic v2 | Strict typing for compliance data models |
| ORM | SQLAlchemy 2.0 | Swappable DB (SQLite dev → PostgreSQL prod) |
| Migrations | Alembic | Schema version control |
| AI | Anthropic SDK (Claude claude-sonnet-4-6) | Document analysis, ESG assessment |
| Testing | pytest + pytest-asyncio | Async-compatible test suite |

## Project Status

**Phase: Planning complete, implementation not yet started.**

The architecture is fully designed — see `docs/ARCHITECTURE.md` for the complete implementation plan including file structure, schemas, API routes, and build sequence.

Start implementation at **Phase 1** in `docs/ARCHITECTURE.md`.

## Compliance Framework Summary

NZGCP must comply with:

1. **Crown Entities Act 2004** — governance, Ministerial accountability
2. **Public Finance Act 1989** — appropriation limits, financial reporting
3. **Financial Markets Conduct Act 2013** — financial products, anti-misleading conduct
4. **Crown Responsible Investment Framework (CRIF)** — ESG, climate reporting
5. **UN Principles for Responsible Investment (UNPRI)** — 6 principles
6. **Investment Exclusions** — prohibited sectors (weapons, tobacco, fossil fuels, sanctioned entities)
7. **Official Information Act 1982** — transparency obligations

Full details in `docs/NZGCP_COMPLIANCE_FRAMEWORK.md`.

## Architecture Overview

The engine has three layers:

```
Investment Proposal
        │
        ▼
┌───────────────────┐
│  Deterministic    │  Hard rules: exclusions + regulatory limits
│  Rule Engine      │  Cannot be overridden by AI. FAIL = immediate REJECTED.
└────────┬──────────┘
         │ (only if no hard FAIL)
         ▼
┌───────────────────┐
│  AI Analysis      │  Claude API analyses documents + scores ESG
│  (Claude API)     │  Uses prompt caching for cost efficiency
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│  Verdict          │  Aggregates all results → APPROVED / REQUIRES_REVIEW / REJECTED
│  Aggregator       │  Full audit trail written for every decision
└───────────────────┘
```

## Key Design Principles

- **AI cannot override hard rules.** Exclusions and regulatory violations always produce `REJECTED`, regardless of AI assessment.
- **Prompt caching.** The large NZGCP regulatory context block is marked `cache_control: ephemeral` — reused across calls within a 5-minute window, cutting Claude API costs by 70–90% on batch checks.
- **Full audit trail.** Every rule evaluation, AI analysis, and verdict is logged with actor, timestamp, and full payload. Required for Crown accountability.
- **Async where it matters.** Claude API calls and DB writes are async. Deterministic rule evaluation is synchronous.

## Running Locally

```bash
# Install dependencies
pip install -e ".[dev]"

# Copy and configure env
cp .env.example .env
# Edit .env and set ANTHROPIC_API_KEY

# Run migrations
alembic upgrade head

# Start server
uvicorn src.compliance_engine.main:app --reload

# Run tests (no live Claude API calls — uses mocks)
pytest tests/ -v
```

## Key Files

| File | Purpose |
|---|---|
| `src/compliance_engine/engine/compliance_engine.py` | Main orchestrator |
| `src/compliance_engine/rules/base.py` | Rule/RuleSet abstractions |
| `src/compliance_engine/rules/registry.py` | All rules wired together |
| `src/compliance_engine/ai/client.py` | Anthropic SDK wrapper |
| `src/compliance_engine/ai/prompts/system_prompt.py` | Cached regulatory context |
| `src/compliance_engine/engine/verdict.py` | Verdict aggregation logic |
| `src/compliance_engine/schemas/compliance.py` | Core data contracts |
| `tests/conftest.py` | Test fixtures incl. mock Claude client |

## Further Reading

- `docs/NZGCP_COMPLIANCE_FRAMEWORK.md` — regulatory obligations in detail
- `docs/ARCHITECTURE.md` — full implementation plan, schemas, API routes, build sequence
