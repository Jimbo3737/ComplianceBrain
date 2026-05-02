# NZGCP Compliance Framework Reference

NZGCP (New Zealand Growth Capital Partners) is a 100% Crown-owned entity. Every investment decision must be evaluated against the following regulatory obligations before capital is committed.

This document is the authoritative reference for the compliance rules implemented in the engine. When adding or updating rules, trace them back to a section here.

---

## 1. Crown Entities Act 2004

**Regulator:** Te Kawa Mataaho (Public Service Commission) / Treasury  
**Rule prefix in engine:** `REGL-CEA-*`

Key obligations for NZGCP as a Crown entity:

- Must act consistently with its functions (s.14) — investments must fall within the mandate of building NZ's early-stage investment market
- Subject to Ministerial direction (s.107) — investment policy can be directed by the responsible Minister
- Must prepare and publish a Statement of Intent (SOI) every three years (s.139) — investment activity must align with the current SOI
- Board members owe duties of care, loyalty, and must act in good faith (s.58) — governance of investment decisions must be documented
- Cannot act in a way that is inconsistent with any applicable legislation (s.14(1)(b))

**Engine implications:**
- Investments must be in NZ-based companies (registered office in NZ)
- Investment sector must align with SOI mandate (early-stage technology)
- All investment decisions must be logged with authorised decision-maker identity

---

## 2. Public Finance Act 1989

**Regulator:** The Treasury  
**Rule prefix in engine:** `REGL-PFA-*`

Key obligations:

- NZGCP can only spend within its appropriations — investment amounts must not exceed the approved appropriation for each fund in the financial year
- Must maintain proper accounting records and produce financial statements
- Material investments (above a threshold defined by Treasury) require Ministerial sign-off
- Any losses or write-offs must be reported to Treasury and Parliament

**Engine implications:**
- `funding_amount_nzd` validated against current fund appropriation remaining balance
- Amounts approaching the appropriation limit trigger a `WARNING` for manual review
- Large investments (configurable threshold) flagged as `REQUIRES_REVIEW` for Ministerial notification workflow

---

## 3. Financial Markets Conduct Act 2013 (FMC Act)

**Regulator:** Financial Markets Authority (FMA)  
**Rule prefix in engine:** `REGL-FMC-*`

Key obligations:

- NZGCP operates as a licensed managed investment scheme — must not make representations that are false or misleading (s.19)
- Investments must be in permissible financial products (equity, convertible notes, SAFEs, loans — not derivatives or complex structured products without FMA approval)
- Must have a licensed supervisor where applicable
- Due diligence obligations — must not invest without adequate information about the investee

**Engine implications:**
- `investment_vehicle` must be in the allowed set: `equity`, `convertible_note`, `safe`, `loan`
- Any investment vehicle outside this set is a hard `REJECTED` (FMC Act s.9 — unlicensed scheme)
- Geography must be in permitted jurisdictions (FMA licence scope)
- Document upload of due diligence material is required for investments above NZD 250,000

---

## 4. Crown Responsible Investment Framework (CRIF)

**Regulator:** The Treasury (Cabinet mandate, not statute)  
**Rule prefix in engine:** `ESG-CRIF-*`

The CRIF is a government-established framework for Crown Financial Institutions. NZGCP adopted it in 2022. Key requirements:

### 4.1 Negative Screening (Exclusions)
NZGCP must not invest in companies deriving significant revenue from:
- Cluster munitions, anti-personnel mines, biological/chemical/nuclear weapons (absolute exclusion, no revenue threshold)
- Tobacco manufacturing (>5% revenue threshold)
- Fossil fuel extraction — thermal coal, oil sands, new oil/gas exploration (>10% revenue threshold)
- Companies on the UN Security Council sanctions list

### 4.2 Climate Reporting
- Must measure and disclose the weighted average carbon intensity of the portfolio
- New investments must provide or obtain climate risk disclosure where material
- TCFD (Task Force on Climate-related Financial Disclosures) alignment required for investments above NZD 1M

### 4.3 ESG Integration
- ESG factors must be considered in every investment decision (not just as a screen but as value drivers)
- Investment memos must contain an ESG section
- Investee companies are encouraged to adopt ESG reporting frameworks

### 4.4 Transparency and Reporting
- NZGCP must publish an annual responsible investment report
- Individual investment ESG assessments must be retained for audit

**Engine implications:**
- `SectorExclusionRule` enforces 4.1 from `sectors.yaml`
- `ESGScorer` produces CRIF-aligned E/S/G scores using Claude API
- `CRIFChecker` validates specific CRIF requirements (climate disclosure, ESG narrative presence)
- TCFD flag raised for investments >NZD 1M without climate risk content in documents

---

## 5. UN Principles for Responsible Investment (UNPRI)

**Rule prefix in engine:** `ESG-UNPRI-*`

NZGCP is a UNPRI signatory. The six principles and their engine implications:

| Principle | Description | Engine Check |
|---|---|---|
| 1 | Incorporate ESG issues into investment analysis and decision-making | ESG scoring required on all proposals |
| 2 | Be active owners and incorporate ESG into ownership policies | Investment terms must allow governance rights (checked in term sheet) |
| 3 | Seek appropriate disclosure on ESG issues by entities invested in | ESG narrative or document required |
| 4 | Promote acceptance and implementation of UNPRI in the investment industry | Co-investors flagged if known non-signatories (advisory only) |
| 5 | Work to enhance effectiveness of implementing UNPRI | Internal process check (audit trail completeness) |
| 6 | Report on activities and progress toward implementing UNPRI | Annual report obligation (out of scope for engine — tracked separately) |

---

## 6. Investment Exclusions — Full Lists

### 6.1 Sector Exclusions

Managed in `src/compliance_engine/rules/exclusion_lists/sectors.yaml`.

| Category | Keywords / ANZSIC | Framework | Hard/Soft |
|---|---|---|---|
| Cluster munitions & prohibited weapons | cluster munitions, anti-personnel mines, biological weapons, chemical weapons, nuclear weapons | Crown Weapons Policy | Hard |
| Tobacco manufacturing | tobacco, cigarette, nicotine product (manufacturing) | CRIF | Hard |
| Fossil fuel extraction | thermal coal, coal mining, oil sands, oil exploration, gas extraction | CRIF | Hard (>10% revenue) |
| Gambling (primary) | casino, gambling operations | SOI scope | Soft (WARNING) |
| Adult content | adult entertainment, pornography | SOI scope | Soft (WARNING) |
| High-interest consumer lending | payday lending, predatory lending | SOI scope | Soft (WARNING) |

### 6.2 Country/Geography Exclusions

Managed in `src/compliance_engine/rules/exclusion_lists/countries.yaml`.

- Companies must be registered in New Zealand (Crown Entities Act mandate) — this is a hard rule independent of the YAML
- Additionally, investments in companies with principal operations in FATF high-risk jurisdictions are flagged for review
- UN Security Council sanctioned countries: hard exclusion (entity must have no operations there)

### 6.3 Entity Exclusions

Managed in `src/compliance_engine/rules/exclusion_lists/entities.yaml`.

- OFAC SDN (Specially Designated Nationals) list — hard exclusion
- UN Security Council consolidated sanctions list — hard exclusion
- NZ Police financial intelligence watchlist (updated quarterly) — hard exclusion
- Any entity with a pending or active FMA enforcement action — soft exclusion (REQUIRES_REVIEW)

---

## 7. Official Information Act 1982 (OIA)

**Regulator:** Office of the Ombudsman  
**Rule prefix in engine:** N/A (out of scope for decision engine — compliance is a process obligation)

NZGCP must respond to OIA requests within 20 working days. The compliance engine contributes by:
- Maintaining a complete, retrievable audit trail for every investment decision
- Storing the full reasoning (rule results + AI analysis) for every compliance check
- Providing the `GET /audit/{investment_id}` endpoint to retrieve the full decision record

No engine rules enforce OIA directly, but the audit trail design is explicitly architected to support OIA responses.

---

## 8. Fund-Specific Limits

These are configurable in `.env` / `Settings`:

| Parameter | Elevate NZ Venture Fund | Aspire NZ Seed Fund |
|---|---|---|
| Maximum single investment | NZD 5,000,000 | NZD 1,000,000 |
| Maximum NZGCP co-investment ratio | 49% of round | 49% of round |
| Minimum co-investor requirement | Must have at least 1 private co-investor | Must have at least 1 private co-investor |
| Geography | NZ-registered company | NZ-registered company |
| Stage | Series A / Growth | Pre-seed / Seed |

---

## Regulatory Change Log

| Date | Change | Impact on Engine |
|---|---|---|
| 2022 | CRIF adopted by NZGCP | ESG scoring, CRIF checker added |
| 2024 | NZGCP SOI 2024–2028 published | Fund limits may need review against new SOI |

When regulations change, update the relevant `rules/exclusion_lists/*.yaml` file or `config.py` limits, add a new rule in the appropriate `rules/regulatory/` or `rules/exclusions/` module, and update this log.
