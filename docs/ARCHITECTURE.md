# NZGCP Compliance Engine — Architecture & Implementation Plan

**Status: Planning complete. Ready to implement. Start at Phase 1.**

---

## Project Structure

```
ComplianceBrain/
├── pyproject.toml
├── .env.example
├── alembic.ini
├── alembic/
│   ├── env.py
│   └── versions/
│       └── 001_initial_schema.py
├── src/
│   └── compliance_engine/
│       ├── __init__.py
│       ├── main.py                        # FastAPI app factory (create_app)
│       ├── config.py                      # Settings via pydantic-settings
│       ├── database.py                    # SQLAlchemy engine + session factory
│       │
│       ├── models/                        # SQLAlchemy ORM models (persistence)
│       │   ├── __init__.py
│       │   ├── investment.py
│       │   ├── compliance_record.py
│       │   └── audit.py
│       │
│       ├── schemas/                       # Pydantic v2 schemas (API contract)
│       │   ├── __init__.py
│       │   ├── investment.py
│       │   ├── compliance.py
│       │   ├── esg.py
│       │   ├── document.py
│       │   └── audit.py
│       │
│       ├── rules/                         # Deterministic rule engine
│       │   ├── __init__.py
│       │   ├── base.py                    # Abstract Rule, RuleResult, RuleSet, EvaluationContext
│       │   ├── registry.py                # RuleRegistry singleton — wires all rules together
│       │   ├── exclusions/
│       │   │   ├── __init__.py
│       │   │   ├── sector_exclusions.py   # EXCL-001
│       │   │   ├── entity_exclusions.py   # EXCL-002
│       │   │   └── country_exclusions.py  # EXCL-003
│       │   ├── regulatory/
│       │   │   ├── __init__.py
│       │   │   ├── crown_entities_act.py  # REGL-001
│       │   │   ├── public_finance_act.py  # REGL-002 (appropriation limits)
│       │   │   ├── fmc_act.py             # REGL-003 (investment vehicle check)
│       │   │   └── fund_limits.py         # REGL-004, REGL-005 (size, co-invest ratio)
│       │   └── exclusion_lists/
│       │       ├── sectors.yaml
│       │       ├── countries.yaml
│       │       └── entities.yaml
│       │
│       ├── esg/                           # ESG scoring subsystem
│       │   ├── __init__.py
│       │   ├── scorer.py                  # ESGScorer orchestrator
│       │   ├── dimensions.py              # E, S, G dimension score builders
│       │   ├── crif_checker.py            # CRIF-specific alignment checks
│       │   └── unpri_checker.py           # UNPRI 6-principle alignment
│       │
│       ├── ai/                            # Claude API integration
│       │   ├── __init__.py
│       │   ├── client.py                  # Anthropic SDK wrapper
│       │   ├── document_analyser.py       # DocumentAnalyser — calls Claude, parses results
│       │   ├── prompts/
│       │   │   ├── __init__.py
│       │   │   ├── system_prompt.py       # Large NZGCP regulatory context (cached)
│       │   │   ├── document_analysis.py   # Prompt template for document analysis
│       │   │   ├── esg_analysis.py        # Prompt template for ESG scoring
│       │   │   └── risk_extraction.py     # Prompt template for risk synthesis
│       │   └── response_parser.py         # Extract + validate JSON from Claude responses
│       │
│       ├── engine/                        # Orchestration layer
│       │   ├── __init__.py
│       │   ├── compliance_engine.py       # ComplianceEngine — main orchestrator
│       │   └── verdict.py                 # VerdictAggregator
│       │
│       ├── api/                           # FastAPI routes
│       │   ├── __init__.py
│       │   ├── deps.py                    # Dependency injection (DB session, engine instances)
│       │   ├── v1/
│       │   │   ├── __init__.py
│       │   │   ├── router.py
│       │   │   ├── investments.py
│       │   │   ├── documents.py
│       │   │   ├── compliance.py
│       │   │   └── audit.py
│       │   └── health.py
│       │
│       └── services/
│           ├── __init__.py
│           ├── investment_service.py
│           ├── compliance_service.py
│           └── audit_service.py
│
└── tests/
    ├── __init__.py
    ├── conftest.py
    ├── unit/
    │   ├── test_exclusions.py
    │   ├── test_regulatory_rules.py
    │   ├── test_esg_scorer.py
    │   ├── test_verdict_aggregator.py
    │   └── test_document_analyser.py
    ├── integration/
    │   ├── test_investment_submission.py
    │   ├── test_compliance_flow.py
    │   └── test_audit_trail.py
    └── fixtures/
        ├── sample_investment.json
        ├── sample_memo.txt
        └── sample_term_sheet.txt
```

---

## Data Models

### Pydantic v2 Schemas

#### `schemas/investment.py`

```python
from __future__ import annotations
from enum import StrEnum
from decimal import Decimal
from pydantic import BaseModel, Field
from datetime import datetime

class FundType(StrEnum):
    ELEVATE = "elevate_nz_venture_fund"
    ASPIRE = "aspire_nz_seed_fund"

class InvestmentVehicle(StrEnum):
    EQUITY = "equity"
    CONVERTIBLE_NOTE = "convertible_note"
    SAFE = "safe"
    LOAN = "loan"

class InvestmentStatus(StrEnum):
    PENDING = "pending"
    UNDER_REVIEW = "under_review"
    APPROVED = "approved"
    REQUIRES_REVIEW = "requires_review"
    REJECTED = "rejected"

class DocumentType(StrEnum):
    INVESTMENT_MEMO = "investment_memo"
    TERM_SHEET = "term_sheet"
    FINANCIAL_STATEMENTS = "financial_statements"
    DUE_DILIGENCE = "due_diligence"
    OTHER = "other"

class DocumentReference(BaseModel):
    document_id: str
    document_type: DocumentType
    filename: str

class InvestmentSubmission(BaseModel):
    company_name: str = Field(..., min_length=1, max_length=255)
    company_nzbn: str | None = Field(None, pattern=r"^\d{13}$")
    sector: str
    sub_sector: str | None = None
    geography: str = Field(..., description="ISO 3166-1 alpha-2 country code")
    registered_office_nz: bool
    funding_amount_nzd: Decimal = Field(..., gt=0)
    fund: FundType
    investment_vehicle: InvestmentVehicle
    co_investment_ratio: Decimal | None = Field(None, ge=0, le=1)
    description: str = Field(..., min_length=10)
    esg_narrative: str | None = None
    submitted_by: str
    documents: list[DocumentReference] = Field(default_factory=list)

class InvestmentResponse(BaseModel):
    investment_id: str
    status: InvestmentStatus
    submitted_at: datetime
    compliance_check_id: str | None = None
```

#### `schemas/compliance.py`

```python
class Verdict(StrEnum):
    APPROVED = "APPROVED"
    REQUIRES_REVIEW = "REQUIRES_REVIEW"
    REJECTED = "REJECTED"

class RuleOutcome(StrEnum):
    PASS = "PASS"
    FAIL = "FAIL"
    WARNING = "WARNING"
    SKIPPED = "SKIPPED"

class RuleCategory(StrEnum):
    EXCLUSION = "exclusion"
    REGULATORY = "regulatory"
    ESG = "esg"
    DOCUMENT = "document"

class RuleResult(BaseModel):
    rule_id: str
    rule_name: str
    category: RuleCategory
    outcome: RuleOutcome
    reason: str
    evidence: dict | None = None
    is_hard_rule: bool = True   # hard rules → immediate REJECTED, AI cannot override

class ComplianceCheckResponse(BaseModel):
    compliance_check_id: str
    investment_id: str
    verdict: Verdict
    overall_score: float           # 0–100
    rule_results: list[RuleResult]
    esg_score: ESGScoreResult
    ai_analysis: AIAnalysisResult | None = None
    blocking_rules: list[str]      # rule_ids that caused REJECTED
    warning_rules: list[str]
    checked_at: datetime
    checked_by_model: str | None = None

class AIAnalysisResult(BaseModel):
    summary: str
    identified_risks: list[IdentifiedRisk]
    compliance_flags: list[str]
    confidence: float              # 0.0–1.0
    model_used: str
    prompt_tokens: int
    completion_tokens: int
    cached_tokens: int             # tokens served from Claude's prompt cache

class IdentifiedRisk(BaseModel):
    risk_type: str
    description: str
    severity: str                  # LOW / MEDIUM / HIGH / CRITICAL
    regulatory_reference: str | None = None
    requires_human_review: bool
```

#### `schemas/esg.py`

```python
class ESGDimensionScore(BaseModel):
    score: float                   # 0–10
    rationale: str
    positive_factors: list[str]
    negative_factors: list[str]
    data_quality: str              # HIGH / MEDIUM / LOW / INSUFFICIENT

class ESGScoreResult(BaseModel):
    environmental: ESGDimensionScore
    social: ESGDimensionScore
    governance: ESGDimensionScore
    composite_score: float         # weighted: E×0.35 + S×0.30 + G×0.35
    crif_aligned: bool
    unpri_aligned: bool
    climate_risk_assessed: bool
    scoring_basis: str             # SELF_REPORTED / AI_ASSISTED / ANALYST_VERIFIED
```

### SQLAlchemy ORM Models

**`models/investment.py`** → table `investments`
- `id` (UUID PK), `company_name`, `company_nzbn`, `sector`, `sub_sector`, `geography`
- `registered_office_nz` (Boolean), `funding_amount_nzd` (Numeric 20,4), `fund`, `investment_vehicle`
- `co_investment_ratio` (Numeric), `description` (Text), `esg_narrative` (Text)
- `submitted_by`, `status`, `created_at`, `updated_at`

**`models/compliance_record.py`** → table `compliance_checks`
- `id` (UUID PK), `investment_id` (FK → investments.id)
- `verdict`, `overall_score` (Float)
- `rule_results_json` (JSON), `esg_score_json` (JSON), `ai_analysis_json` (JSON)
- `blocking_rules_json` (JSON), `checked_at`, `model_used`

**`models/audit.py`** → table `audit_log`
- `id` (UUID PK), `event_type` (String, indexed), `investment_id` (String, indexed)
- `compliance_check_id` (String, nullable), `actor` (String), `payload` (JSON)
- `timestamp` (DateTime, indexed), `ip_address` (String, nullable)

---

## API Endpoints

Base URL: `/api/v1`

| Method | Path | Request | Response | Notes |
|---|---|---|---|---|
| `GET` | `/health` | — | `{status, version}` | Liveness check |
| `POST` | `/investments/submit` | `InvestmentSubmission` | `InvestmentResponse` | Triggers compliance check inline |
| `GET` | `/investments/{id}` | — | `InvestmentResponse` | |
| `POST` | `/compliance/check` | `{investment_id, force_recheck}` | `ComplianceCheckResponse` | Re-trigger check |
| `GET` | `/compliance/{check_id}` | — | `ComplianceCheckResponse` | |
| `GET` | `/compliance/investment/{id}/latest` | — | `ComplianceCheckResponse` | |
| `POST` | `/documents/upload` | `DocumentUploadRequest` | `{document_id}` | |
| `POST` | `/documents/analyse` | `DocumentAnalysisRequest` | `DocumentAnalysisResult` | |
| `GET` | `/audit/{investment_id}` | `?limit&offset` | `AuditLogResponse` | Full decision history |
| `GET` | `/rules` | — | `list[RuleMetadata]` | All configured rules |

**Investment submission flow** (`POST /investments/submit`):
1. Validate `InvestmentSubmission` via Pydantic
2. Persist investment (status=PENDING), write `INVESTMENT_SUBMITTED` audit event
3. Call `ComplianceEngine.evaluate(investment)` (via `BackgroundTasks` for async)
4. Update investment status to verdict, return `InvestmentResponse` with `compliance_check_id`

---

## Rule Engine

### Base Abstractions (`rules/base.py`)

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass

@dataclass
class EvaluationContext:
    investment: InvestmentSubmission
    documents: list[dict]         # parsed document metadata
    external_lists: dict          # loaded YAML exclusion data
    fund_config: dict             # fund-specific limits from Settings

class Rule(ABC):
    rule_id: str
    rule_name: str
    category: RuleCategory
    is_hard_rule: bool = True
    regulatory_reference: str | None = None

    @abstractmethod
    def evaluate(self, ctx: EvaluationContext) -> RuleResult: ...

    def _pass(self, reason, evidence=None) -> RuleResult: ...
    def _fail(self, reason, evidence=None) -> RuleResult: ...
    def _warn(self, reason, evidence=None) -> RuleResult: ...


class RuleSet:
    def evaluate_all(self, ctx: EvaluationContext) -> list[RuleResult]:
        # Evaluates rules in order; short-circuits on hard FAIL
        ...
```

### Rule IDs

| ID | Name | Category | Hard? | Ref |
|---|---|---|---|---|
| EXCL-001 | Prohibited Sector Exclusion | exclusion | Yes | CRIF §4 |
| EXCL-002 | Sanctioned Entity Exclusion | exclusion | Yes | OFAC / UN |
| EXCL-003 | Country Exclusion | exclusion | Yes | CRIF / FATF |
| REGL-001 | NZ Registration Required | regulatory | Yes | Crown Entities Act s.14 |
| REGL-002 | Fund Size Limit | regulatory | Yes | PFA / SOI |
| REGL-003 | FMC Investment Vehicle Check | regulatory | Yes | FMC Act |
| REGL-004 | Co-Investment Ratio | regulatory | No (WARNING) | SOI |
| REGL-005 | Appropriation Proximity Warning | regulatory | No (WARNING) | PFA |

### Exclusion YAML structure (`sectors.yaml`)

```yaml
excluded_sectors:
  - name: "Prohibited Weapons"
    keywords: ["cluster munitions", "anti-personnel mines", "biological weapons",
               "chemical weapons", "nuclear weapons"]
    framework: "Crown_Weapons_Policy"
  - name: "Tobacco Manufacturing"
    keywords: ["tobacco", "cigarette", "nicotine product"]
    framework: "CRIF"
  - name: "Fossil Fuel Extraction"
    keywords: ["thermal coal", "coal mining", "oil sands", "oil exploration", "gas extraction"]
    framework: "CRIF"
```

---

## Claude API Integration

### Client (`ai/client.py`)

```python
import anthropic

class AnthropicClient:
    MODEL = "claude-sonnet-4-6"

    def __init__(self, settings: Settings):
        self._client = anthropic.Anthropic(api_key=settings.ANTHROPIC_API_KEY)

    async def create_message(
        self,
        system_blocks: list[dict],
        messages: list[dict],
        max_tokens: int = 4096,
        temperature: float = 0.1,
    ) -> anthropic.types.Message:
        return self._client.messages.create(
            model=self.MODEL,
            max_tokens=max_tokens,
            temperature=temperature,
            system=system_blocks,
            messages=messages,
        )
```

### Prompt Caching (`ai/prompts/system_prompt.py`)

The large static regulatory context block is marked with `cache_control: {type: ephemeral}`. Anthropic caches this for 5 minutes — repeated compliance checks within a batch pay only for the user-message tokens, reducing Claude API cost by 70–90%.

```python
def get_system_prompt_blocks() -> list[dict]:
    return [
        {
            "type": "text",
            "text": NZGCP_REGULATORY_CONTEXT,  # ~3000 tokens of regulatory text
            "cache_control": {"type": "ephemeral"},
        }
    ]
```

`NZGCP_REGULATORY_CONTEXT` must contain:
- NZGCP mandate and funds overview
- Full Crown Entities Act obligations
- Full CRIF requirements and exclusions
- FMC Act permitted vehicles
- ESG scoring rubric (E/S/G dimension descriptions)
- Output format instructions (strict JSON schema)

### Document Analyser (`ai/document_analyser.py`)

```python
class DocumentAnalyser:
    async def analyse_document(self, document_text, document_type, investment, focus) -> DocumentAnalysisResult:
        # Build system blocks (cached) + user message (not cached)
        # Call Claude, parse JSON response
        ...

    async def analyse_esg(self, narrative, investment) -> dict:
        # Same pattern, different prompt template
        ...

    async def synthesise_risks(self, investment, doc_analyses) -> AIAnalysisResult:
        # Aggregates all document analyses into a unified risk picture
        ...
```

### Response Parser (`ai/response_parser.py`)

Extracts JSON from Claude's response robustly:
1. Try `json.loads(text)` directly
2. Extract from ```json ... ``` markdown block
3. Find first `{...}` block in the text
4. Raise `ValueError` if all fail (captured in audit log)

---

## Compliance Engine Orchestrator

### `engine/compliance_engine.py`

```python
class ComplianceEngine:
    """
    Evaluation order:
    1. Exclusion rules    → hard FAIL = immediate REJECTED, skip AI (cost saving)
    2. Regulatory rules   → hard + soft
    3. ESG scoring        → AI-assisted via Claude
    4. Document analysis  → AI
    5. Verdict aggregation
    6. Audit trail write
    """
    async def evaluate(self, investment: InvestmentSubmission) -> ComplianceCheckResponse:
        ...
```

### `engine/verdict.py` — VerdictAggregator

Aggregation logic (in priority order — earlier rules win):

| Condition | Verdict |
|---|---|
| Any hard rule FAIL | REJECTED (AI cannot override) |
| ESG composite < 3.0 | REJECTED |
| Any soft rule FAIL | REQUIRES_REVIEW |
| ESG composite < 5.0 | REQUIRES_REVIEW |
| Any AI CRITICAL risk | REQUIRES_REVIEW |
| All pass | APPROVED |

**Score formula:** `(rule_pass_rate × 40) + (esg_normalised × 60)` → 0–100

---

## Configuration (`config.py`)

```python
class Settings(BaseSettings):
    ANTHROPIC_API_KEY: str          # required — set in .env
    DATABASE_URL: str = "sqlite:///./compliance.db"
    CLAUDE_MODEL: str = "claude-sonnet-4-6"
    ELEVATE_MAX_INVESTMENT_NZD: Decimal = Decimal("5000000")
    ASPIRE_MAX_INVESTMENT_NZD: Decimal = Decimal("1000000")
    ELEVATE_MAX_CO_INVESTMENT_RATIO: Decimal = Decimal("0.49")
    ASPIRE_MAX_CO_INVESTMENT_RATIO: Decimal = Decimal("0.49")
    ESG_REJECTION_THRESHOLD: float = 3.0
    ESG_REVIEW_THRESHOLD: float = 5.0
```

---

## Testing

### Key fixtures (`tests/conftest.py`)

```python
@pytest.fixture
def mock_anthropic_client():
    """Mock Claude client — no live API calls during tests."""
    client = AsyncMock(spec=AnthropicClient)
    client.MODEL = "claude-sonnet-4-6"
    client.create_message.return_value = _build_mock_response()
    return client

@pytest.fixture
def test_client(db_session, mock_anthropic_client):
    app = create_app()
    app.dependency_overrides[get_db] = lambda: db_session
    app.dependency_overrides[AnthropicClient] = lambda: mock_anthropic_client
    return TestClient(app)

@pytest.fixture
def clean_investment():
    """Valid investment that should pass all rules."""
    return {"company_name": "CleanTech NZ Ltd", "sector": "Software Development",
            "geography": "NZ", "registered_office_nz": True, ...}

@pytest.fixture
def excluded_investment(clean_investment):
    return {**clean_investment, "sector": "Tobacco Manufacturing"}
```

### Test targets

- `test_exclusions.py`: tobacco → REJECTED, weapons keyword → REJECTED, SaaS → PASS
- `test_regulatory_rules.py`: non-NZ company → REJECTED, oversized investment → REJECTED
- `test_esg_scorer.py`: low ESG score → REJECTED, CRIF alignment checks
- `test_verdict_aggregator.py`: hard fail overrides AI, soft fail → REQUIRES_REVIEW
- `test_document_analyser.py`: mock Claude, verify prompt construction and JSON parsing
- `test_investment_submission.py`: end-to-end via TestClient
- `test_audit_trail.py`: every decision produces complete audit records

Target: **>85% coverage**

---

## `pyproject.toml`

```toml
[project]
name = "compliance-engine"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115.0",
    "uvicorn[standard]>=0.30.0",
    "pydantic>=2.9.0",
    "pydantic-settings>=2.5.0",
    "sqlalchemy>=2.0.36",
    "alembic>=1.13.0",
    "anthropic>=0.40.0",
    "pyyaml>=6.0.2",
    "python-multipart>=0.0.12",
    "aiofiles>=24.1.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.3.0",
    "pytest-asyncio>=0.24.0",
    "httpx>=0.27.0",
    "pytest-cov>=5.0.0",
]

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
```

---

## Implementation Sequence

Build phases in order — each phase is independently testable before moving on.

### Phase 1 — Foundation
1. `pyproject.toml`, `.env.example`
2. `src/compliance_engine/config.py`
3. `src/compliance_engine/database.py`
4. All Pydantic schemas (`schemas/`)
5. All SQLAlchemy ORM models (`models/`)
6. Alembic initial migration

### Phase 2 — Rule Engine
7. `rules/base.py` — `Rule`, `RuleSet`, `EvaluationContext`
8. `rules/exclusion_lists/*.yaml`
9. `rules/exclusions/` — EXCL-001, EXCL-002, EXCL-003
10. `rules/regulatory/` — REGL-001 through REGL-005
11. `rules/registry.py`
12. Unit tests for all rules

### Phase 3 — AI Integration
13. `ai/client.py`
14. `ai/prompts/system_prompt.py` (write full NZGCP regulatory context with `cache_control`)
15. `ai/prompts/document_analysis.py`, `esg_analysis.py`, `risk_extraction.py`
16. `ai/response_parser.py`
17. `ai/document_analyser.py`
18. Unit tests with mock Claude

### Phase 4 — ESG Engine
19. `esg/dimensions.py`
20. `esg/crif_checker.py`, `esg/unpri_checker.py`
21. `esg/scorer.py`
22. Unit tests for ESG scoring

### Phase 5 — Orchestration
23. `engine/verdict.py`
24. `engine/compliance_engine.py`
25. Unit tests for verdict logic

### Phase 6 — Services & API
26. `services/audit_service.py`
27. `services/investment_service.py`, `services/compliance_service.py`
28. `api/deps.py`
29. All route modules (`api/v1/`)
30. `main.py` — `create_app()` factory
31. Integration tests

### Phase 7 — Hardening
32. Error handling middleware
33. Structured JSON logging with `investment_id` in log context
34. Coverage report (target >85%)
35. `.env.example` and README with curl examples

---

## Key Architectural Decisions

**AI cannot override hard rules.** `VerdictAggregator` checks `is_hard_rule=True` failures before consulting AI. `ComplianceEngine` skips all AI calls when a hard exclusion fires — correct AND cheaper.

**Prompt caching first.** The `NZGCP_REGULATORY_CONTEXT` in `system_prompt.py` should be written once, carefully, and marked as cached. It is the highest-leverage cost optimisation in the system.

**Dependency injection for testability.** `AnthropicClient` and `get_db` are FastAPI dependencies. Tests override them with `app.dependency_overrides` — zero live API or DB calls needed.

**SQLite in dev, PostgreSQL in prod.** `DATABASE_URL` in `.env` is the only change required. No SQLite-specific queries anywhere in the ORM layer.
