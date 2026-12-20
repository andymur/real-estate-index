# AI Property Indexer

**Status:** Initial design / MVP discovery

## Overview

AI Property Indexer is a GPT-first harness for discovering, evaluating and monitoring residential real estate listings. It combines project instructions, configurable search criteria, real estate data sources, persistent observations and repeatable workflows.

The initial use case is the Spanish residential property market, using Idealista as the first data source. The project is intended to support both the search for suitable properties and a better understanding of how asking prices evolve over time.

## Goals

- Discover properties matching configurable search profiles.
- Maintain a shortlist of promising listings with links and transparent reasoning.
- Observe new listings and changes to existing listings, including asking prices.
- Compare comparable properties using normalized attributes, such as price per square metre.
- Build a historical dataset for market analysis.
- Progress from manually triggered searches to scheduled, repeatable execution where supported.
- Minimize custom software and infrastructure while retaining a reliable, auditable workflow.

## Initial scope

| Area | Initial scope |
| --- | --- |
| Market | Spain |
| Source | Idealista via the available ChatGPT integration |
| Transaction | Purchase / sale listings |
| Property type | Residential apartments |
| Search profiles | Configurable; Málaga is a candidate for the first pilot |
| Execution | Manual, with automation introduced after validation |
| Storage | Persistent structured data; technology to be decided |
| Outputs | Search reports, shortlists and observed price changes |

Search parameters, such as location, budget, floor area and property characteristics, will be defined separately. Pilot criteria should not become permanent project-wide restrictions.

### Out of scope for the MVP

- Automated purchasing, negotiation or contacting sellers.
- Production-scale crawling or bypassing source access restrictions.
- Automated property valuation or guarantees of investment returns.
- Integration of additional property portals before the first workflow is validated.

## Conceptual architecture

```mermaid
flowchart TD
    T[Manual or scheduled trigger] --> S[Search profile]
    S --> D[Discovery / Idealista]
    D --> N[Normalize and validate]
    N --> H[Reconcile with historical observations]
    H --> P[(Persistent storage)]
    H --> E[Evaluate and compare]
    E --> R[Report and shortlist]
```

These are logical responsibilities, not necessarily independently deployed services or separate agents. A single GPT session may perform the initial workflow.

## Operating workflow

1. Load the relevant search profile and current project instructions.
2. Discover listings from the configured source.
3. Normalize available listing information and record the time of observation.
4. Filter and evaluate results against the search criteria.
5. Reconcile results with previously observed listings when stored data is available.
6. Persist valid observations and produce a report of relevant findings.
7. Record source limitations, incomplete searches and unsuccessful operations.

A listing's asking price is not its transaction price. The dataset represents observed listings, not official market statistics or a complete census of properties.

## Proposed repository structure

```text
ai-property-indexer/
├── README.md
├── AGENTS.md
├── config/
│   ├── spain.yaml
│   └── search-profiles.yaml
├── agents/
│   ├── discovery.md
│   ├── evaluation.md
│   └── reporting.md
├── docs/
│   ├── requirements.md
│   ├── architecture.md
│   ├── data-model.md
│   └── decisions.md
├── data/
│   ├── properties/
│   └── observations/
└── reports/
```

Only the initial root documents are defined at this stage. Other files and directories are planned and will be introduced when needed. The storage and repository layout may change based on practical validation.

## Roadmap

| Phase | Deliverable |
| --- | --- |
| 1. Foundation | Initial project instructions and requirements |
| 2. Source validation | Repeatable manual searches; documented Idealista capabilities and limitations |
| 3. Data foundation | Search profiles, canonical data model and persistent storage |
| 4. History | Listing identity, deduplication and price observations |
| 5. Evaluation | Transparent filtering, comparison and shortlisting |
| 6. Automation | Scheduled execution, reliable state updates and notifications |
| 7. Analytics | Market trends and comparable-property statistics |
| 8. Expansion | Additional markets or listing sources |

## Design principles

- **GPT-first:** Prefer supported connectors, project context and declarative instructions over custom services.
- **Incremental:** Validate manual workflows before automating them.
- **Source-independent:** Keep provider-specific behavior separate from the canonical data model.
- **Evidence-based:** Preserve source links and observation timestamps; distinguish facts from estimates.
- **Persistent:** Treat stored records, not chat history, as the source of truth once persistence is implemented.
- **Idempotent:** Repeated execution should not create duplicate listings or duplicate observations of the same event.
- **Historical:** Keep previous price observations and avoid silently overwriting history.
- **Explainable:** Make criteria, exclusion reasons and evaluation logic visible.
- **Privacy-conscious:** Minimize unnecessary personal data and avoid publishing private search preferences.
- **Compliant:** Respect source permissions, access limitations and applicable terms.

## Open decisions

- Which listing fields and pagination options are accessible through the Idealista integration?
- What search coverage and freshness can be reliably achieved?
- Which initial search profiles and evaluation rules should be supported?
- Which storage mechanism supports history, deduplication and reliable updates with minimal infrastructure?
- Can the required source and storage operations run during scheduled GPT executions?
- Which components need custom code, if any?
- What reporting cadence and notification thresholds are useful?

Record material decisions in the planned decision log after validation. Do not treat unverified platform capabilities as established architecture.