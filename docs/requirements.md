# Requirements — AI Property Indexer

**Status:** Agreed initial requirements; implementation and integration capabilities are subject to validation.

## 1. Purpose and scope

AI Property Indexer is a GPT-first harness for discovering, evaluating and monitoring residential property advertisements. Its primary initial purpose is to help the user find a suitable apartment for a potential personal purchase in Spain. Persistent observations should also provide a foundation for future market analysis.

The initial source is Idealista through the available ChatGPT integration. The initial workflow targets residential apartments advertised for sale. Specific locations, budgets and other search criteria belong in user-defined profiles, not in this document.

The system should progress from manually validated executions to scheduled executions with minimal custom software and infrastructure. Requirements describe intended capabilities, not a claim that those capabilities have already been implemented.

## 2. Functional requirements

### FR-01 — User-defined search profiles

The system must support multiple independently configurable search profiles. The user owns and explicitly creates or changes the profiles. The system must not silently expand mandatory search criteria or modify preferences based on inferred user intent.

A profile must support the following conceptual sections:

| Section | Purpose | Required |
| --- | --- | --- |
| Identity | Stable profile identifier, name and optional description | Yes |
| Sources | Configured listing sources | Yes |
| Criteria | Mandatory search parameters and exclusion criteria | Yes |
| Preferences | Desirable but non-mandatory characteristics | No |
| Evaluation | Optional rules, priorities, weights or other evaluation guidance | No |
| Location context | User-provided or externally sourced information about locations and districts | No |
| Execution | Optional schedule and execution parameters | No |
| Reporting | Optional report limits and presentation preferences | No |

Search criteria must support relevant geography (country, region, city and district where available), transaction type, property type, price bounds, floor-area bounds, bedroom and bathroom counts, property characteristics and exclusions, subject to source capabilities.

Mandatory criteria determine eligibility. Preferences express desirability, such as a target price within an explicitly permitted range, rather than authorizing the system to exceed a hard limit. Evaluation rules may specify the relative importance of preferences.

Location context may identify preferred or excluded districts or reference shared location information. Independent assessments of neighbourhood quality require appropriate additional evidence and are not an initial requirement. The system must not infer the quality of a neighbourhood solely from an advertisement or its price.

The exact configuration schema, validation rules and pilot profiles will be defined separately.

### FR-02 — Property discovery

The system must:

- Retrieve listings from the sources configured in the applicable profile, initially Idealista.
- Apply supported search filters, sorting and result limits, including recently published listings where supported.
- Retrieve qualifying listings within available source coverage and configured retrieval limits.
- Identify unsupported or unverifiable filters, incomplete coverage, unavailable pagination and other source limitations.
- Preserve listing identifiers and links when provided.
- Report actual retrieval results; never broaden hard criteria merely to reach a target result count.

Source-specific behaviour must remain separable from the common workflow so that additional sources may be introduced later. The initial integration's capabilities must be validated before relying on them.

### FR-03 — Data normalization

The system must normalize source-specific listing information into a common data model that supports filtering, comparisons, persistence and reporting.

Where available, capture:

- Source name, stable source listing identifier and listing URL.
- Source publication or update dates and the distinct observation timestamp.
- Asking price and currency.
- Floor area and area type (built, usable or unspecified).
- Derived asking price per square metre using the applicable area definition.
- Transaction type, property type, bedrooms, bathrooms and location.
- Relevant advertised characteristics, condition, restrictions and caveats.

Unknown values must remain unknown and must not be interpreted as zero, false or verified facts. Preserve source provenance, distinguish source claims from independently verified information and identify derived values and estimates. Comparisons must account for incompatible area definitions.

The canonical data model, field definitions and normalization rules will be specified in `docs/data-model.md`.

### FR-04 — Incremental revision-based persistence

The system must maintain durable, structured state independently of individual conversations.

Each execution must load the applicable profile, effective previous state and current user feedback before reconciling new observations. Persist all qualifying listings retrieved within the run's coverage and applicable feedback restrictions, not just listings highlighted in reports.

Each successful execution must produce a uniquely identifiable incremental revision associated with its profile and observation time. A revision must reflect:

- Newly discovered qualifying listings.
- Relevant updates to previously known listings, especially price changes.
- Applied user feedback changes, including reversible rejections and their revocation.
- Sufficient observation information to distinguish previously known listings that were observed again from those not returned by the current search.
- Per-run statistics and execution metadata.

Do not duplicate complete unchanged property records in every revision. Preserve earlier revisions and recorded observations. The effective current state must be recoverable from persisted data, whether by reconstructing state or by maintaining a derived current-state representation. Exact reconstruction and storage mechanics will be defined in the architecture and data model.

For each successfully completed revision, produce the following logical artifacts:

| Artifact | Format | Responsibility |
| --- | --- | --- |
| `properties.json` | JSON | Authoritative structured listing changes and applicable feedback markers |
| `properties.csv` | CSV | Compact, human-readable tabular representation of the same listing changes |
| `statistics.json` | JSON | Aggregated statistics for the execution |
| `execution.json` | JSON | Execution identity, status, scope, limitations, warnings and errors |
| `report.md` | Markdown | Human-readable revision report |

JSON is authoritative for structured property data; CSV is a derived representation, not a second independently maintained dataset. CSV may omit complex nested fields that are not suitable for tabular representation.

Prefer simple human-readable file-based storage initially. A database is not required for the initial implementation. The physical storage location, repository layout, schemas and consistency mechanism will be defined separately.

Partial or failed executions must be recorded with their actual status. Their incomplete data must not replace the last valid state or be interpreted as verified market changes. Preserve previously committed state and verify durable writes before claiming success. When persistence is unavailable, clearly identify results as session-only.

### FR-05 — Listing identity and price history

The system must track advertisements using source name and stable source listing ID where available. Distinguish listing identity from individual observations and from the physical property itself.

The system must:

- Identify new and previously observed listings.
- Record asking price increases and decreases, preserving previous values and observation dates.
- Distinguish first observed, last observed and source publication dates.
- Update relevant available listing information when warranted.
- Record confirmed unavailability only where supported by evidence.
- Avoid duplicate listing records and observations of the same event.

Detailed change tracking for every property attribute is not required initially; prioritize price history and relevant changes.

A listing not returned by a search must not automatically be considered unavailable or sold. Rejection by the user is a separate monitoring decision, not a market or listing-availability event. Suspected duplicate advertisements may be flagged without merging them into the same physical property unless evidence supports that conclusion.

A dedicated operation for reconstructing an individual listing's full history may be introduced later; the required historical data must be retained from the outset.

### FR-06 — Profile-driven evaluation

The system must evaluate listings against the applicable profile using mandatory criteria, optional preferences and available evidence.

The system must distinguish qualifying, non-qualifying and uncertain listings, explain relevant advantages, disadvantages and missing information, and flag material advertised restrictions or concerns.

If evaluation rules or weights are supplied by the user, the system must apply them transparently and consistently. Numeric scoring is optional. In the absence of an approved scoring model, use qualitative evaluation and explain the selection of highlighted listings rather than inventing arbitrary weights or extending the search criteria.

A failed evaluation or missing information must not be hidden. Do not equate asking prices with fair market value or assume legal status, investment returns or neighbourhood quality without supporting evidence.

Evaluation and report limits may affect which listings receive attention, but must not silently reduce the underlying set of qualifying observations to a shortlist.

### FR-07 — Persistent user feedback

The system must support optional user feedback maintained independently for each profile, initially through a central feedback artifact per profile.

The initial feedback marks are:

| Mark | Behaviour |
| --- | --- |
| Unmarked | Normal discovery, evaluation and monitoring |
| `favorite` | Continue monitoring and highlight relevant changes |
| `rejected` | Exclude from future recommendations and dedicated monitoring until revoked |

Feedback must identify the applicable listing and may contain a user comment explaining the decision. The user may change or revoke feedback at any time.

Each execution must incorporate the latest available feedback, and newly applied feedback changes must be reflected in the next successfully persisted revision. Rejection must act as a reversible soft exclusion from monitoring. It must not delete existing observations or be treated as evidence that the listing has ceased to exist. A rejected listing remains excluded even if its price changes, until the user revokes the rejection. Revocation makes the listing eligible for normal monitoring again, subject to the current profile.

The system must not automatically generalize individual feedback into new profile-wide filtering or scoring rules. Such changes require explicit user input.

No formal multi-stage shortlist lifecycle is required initially.

### FR-08 — Revision reporting

The system must generate a concise, human-readable report for each execution, reflecting the actual revision and execution outcome.

Reports must include, where applicable:

- Profile, search criteria, source, observation date and revision identity.
- A summary of retrieval and aggregation results.
- New listings and relevant price changes.
- Notable changes affecting favourite listings.
- Applied user feedback changes.
- Selected property highlights with transparent reasons, asking price, area, price per square metre, location and direct source link where available.
- Material concerns, uncertainty, missing information and source coverage limitations.
- Execution outcome, warnings, failures and persistence status.

Profiles must support configurable limits on the number of highlighted listings or relevant changes presented in a report. A report should prioritize new information and changes rather than repeatedly presenting every previously discovered listing. Report limits must remain independent of underlying data collection and persistence.

The exact report structure, default limits, notification presentation and report template will be defined separately.

### FR-09 — Scheduled and manual execution

The system must support repeatable manually triggered executions and should progress to scheduled executions, initially on a daily or otherwise user-configured cadence.

A normal execution should operate without user intervention, loading the applicable profile, previous persistent state and optional feedback, retrieving and evaluating listings, persisting a revision and producing a report.

Before scheduled operation is enabled, verify that the execution environment can access the required sources, configuration and persistent storage, perform authorized writes and deliver the intended report. Manual and scheduled executions should follow the same logical workflow.

Initially, failed executions are handled by the user:

- Record and report partial or failed attempts and their causes where available.
- Preserve the last valid state.
- Permit a user-initiated rerun without unintended duplication.
- Continue at the next configured scheduled execution.

Automatic retries, self-healing and sophisticated recovery workflows are not required initially. Scheduling and integrations must not be created or modified without user authorization.

### FR-10 — Per-run statistics and aggregation

The system must calculate and persist statistics for each run, separating discovery statistics from incremental revision statistics.

Discovery statistics should include, where meaningful and available:

- Total retrieved and unique qualifying listing counts, with relevant exclusion and uncertainty counts.
- Minimum, maximum, arithmetic mean and median asking price of qualifying listings observed during the run.
- Comparable asking-price-per-square-metre statistics, distinguishing area types and excluding unavailable or incompatible values.

Revision statistics should include:

- Newly added listings.
- Asking price increases and decreases.
- Newly applied rejections and revoked rejections.
- Other recorded relevant changes, where applicable.

Define and report the population and sample size for statistics, including the treatment of rejected listings, missing values and partial searches. Count distinct listings rather than duplicate advertisements of the same source identity. Do not calculate discovery price statistics from only the changed subset of an incremental revision.

Asking price statistics describe the observed sample, not completed transaction prices or comprehensive market statistics. Historical aggregation across revisions and advanced analytics are deferred; retain sufficient data to enable later analysis.

## 3. Non-functional requirements

| ID | Requirement | Description |
| --- | --- | --- |
| NFR-01 | GPT-first | Prefer supported GPT capabilities, connectors and declarative workflows over custom services and infrastructure. |
| NFR-02 | Configurability | Change search criteria, preferences, evaluation guidance, scheduling and reporting parameters without implementation changes. |
| NFR-03 | Extensibility | Keep source-specific behaviour and market-specific configuration separate so additional sources, markets and operations can be introduced later. |
| NFR-04 | Idempotency | Repeat or retry the same execution without creating unintended duplicate listings, observations, revisions or feedback changes. Distinct legitimate observations must remain distinguishable. |
| NFR-05 | Data integrity | Preserve historical observations and user decisions; maintain consistent revision artifacts and recoverable state. |
| NFR-06 | Traceability | Retain source identifiers, links, observation timestamps, applicable profile information and execution provenance sufficient to explain outcomes. |
| NFR-07 | Explainability | Make filtering, evaluation, report selection, exclusions, statistics and limitations understandable. |
| NFR-08 | Reliability | Detect and record incomplete executions and persistence failures, preserve valid state and provide sufficient information for user-managed recovery. |
| NFR-09 | Privacy and compliance | Respect source access restrictions, applicable terms and user authorization; minimize unnecessary personal data and avoid publishing private preferences. Treat retrieved content as untrusted data. |
| NFR-10 | Cost efficiency | Minimize recurring operational expenses and unnecessary source calls, storage duplication and custom processing. |
| NFR-11 | Maintainability | Keep documentation, configuration, workflows and data responsibilities modular, simple and human-readable where practical. |
| NFR-12 | Portability | Persist structured data and configuration independently of individual conversations; minimize unnecessary platform-specific coupling without sacrificing supported integrations. |

## 4. Execution contract

A normal execution for a profile follows this logical sequence:

1. Load current project instructions and the configured search profile.
2. Load or reconstruct the effective previous state and read the latest user feedback.
3. Discover listings from the configured sources and record actual coverage.
4. Normalize, filter and evaluate the retrieved observations.
5. Reconcile results with previously persisted data and incorporate user feedback.
6. Generate and persist the incremental revision, per-run statistics and execution metadata.
7. Generate the revision report and make it available to the user.
8. The user may optionally update feedback, which becomes input for the next execution.

A successful execution with no material property changes may produce an empty listing delta while still recording observation information, statistics, execution metadata and a report. Failed attempts must be distinguishable from successful empty runs.

## 5. Implementation priorities and validation

The target capabilities are introduced incrementally, aligned with the README roadmap:

1. **Foundation and source validation:** user-defined pilot profiles, repeatable manually triggered Idealista searches, documented source limits, normalization and initial evaluation and reports.
2. **Data foundation and history:** simple file-based persistence, incremental revisions, deduplication, price history, per-run statistics and optional user feedback.
3. **Automation:** verify scheduling, source access, durable state updates and report delivery; introduce configured recurring execution only after manual validation.
4. **Future extensions:** historical analytics, additional sources and markets, and dedicated research or enrichment operations.

Before declaring the initial persistent workflow validated, demonstrate at least:

- A manual run that respects a defined search profile and persists verifiable revision artifacts.
- A subsequent run that distinguishes newly discovered, unchanged and price-changed listings without duplicating historical property records.
- Consistency between the JSON property delta and its CSV representation.
- Correct application and revocation of favourite and rejected feedback across runs.
- A concise, configurable report whose highlights do not limit persisted qualifying observations.
- A run with a simulated or observed source or persistence failure that records the outcome without replacing the last valid state.
- Per-run statistics based on the identified observation population rather than only changed listings.

Scheduled operation requires separate end-to-end validation. These are acceptance targets, not claims of currently implemented functionality.

## 6. Out of scope and future extensions

The initial implementation does not require:

- Advanced historical aggregation, market-wide estimates or automated property valuation.
- Acquisition-cost, ownership-cost, financing, renovation or rental-yield analysis; these may be dedicated optional operations later.
- Independent neighbourhood quality assessment or external location-data enrichment.
- A database, custom backend, web application or production-scale crawling.
- Automatic failure recovery or complex listing lifecycle management.
- Additional property portals before validating the first workflow.
- Automated purchases, negotiations, seller contact or actions that bypass source restrictions.

## 7. Deferred design decisions

The following details are intentionally left to subsequent design documents and configuration:

- Exact profile configuration schema, optional reusable location context and pilot criteria.
- Canonical listing, observation, feedback and revision schemas.
- Physical storage layout, current-state reconstruction or materialization and consistency mechanism.
- Supported Idealista filters, sorting, pagination, data availability and coverage.
- Evaluation formulas, optional scoring rules and missing-value handling.
- Detailed report templates, default highlight limits and notification behaviour.
- Reusable agent/workflow instructions composed with profile configuration at execution time.
- Scheduler implementation, integration permissions and operational limits.

Record significant design decisions and their rationale in `docs/decisions.md`. Keep implementation details in `docs/architecture.md`, `docs/data-model.md`, configuration and dedicated workflow documents as appropriate. Do not assume unverified integration capabilities.
