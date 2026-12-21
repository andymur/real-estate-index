# Requirements — AI Property Indexer

**Status:** Revised initial requirements — manually initiated discovery and explicit result review. Persistent indexing and scheduled execution are deferred pending permitted source access and validation.

## 1. Purpose and scope

AI Property Indexer is a GPT-first harness for discovering, evaluating and monitoring residential property advertisements. Its primary initial purpose is to help the user find a suitable apartment for a potential personal purchase in Spain. Persistent observations should also provide a foundation for future market analysis.

The initial source is Idealista through the available ChatGPT integration. The initial workflow targets residential apartments advertised for sale. Specific locations, budgets and other search criteria belong in user-defined profiles, not in this document.

The initial workflow consists of two independent user-initiated operations: property discovery and review of already available search results. The user decides when to search and when to invoke the reusable review command. Neither scheduled execution nor persistent indexing is a prerequisite for the initial workflow.

The Idealista ChatGPT integration is limited to interactive personal property discovery and explanation in chat. It must not be used to collect listing datasets, generate exports or statistical reports, or implement monitoring. A separate API or other suitable source may enable future indexing, but access and permitted usage must be verified before implementation. Requirements describe intended capabilities, not a claim that those capabilities have already been implemented.

## 2. Functional requirements

Requirements marked **Initial** apply to the interactive workflow. Requirements marked **Future** preserve the agreed indexing design but are conditional on source access, permitted usage and validation. Manual initiation alone does not remove source restrictions.

### FR-01 — User-defined search profiles

**Scope:** Initial.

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
| Execution | Optional manual execution parameters; schedule parameters deferred | No |
| Reporting | Optional report limits and presentation preferences | No |

Search criteria must support relevant geography (country, region, city and district where available), transaction type, property type, price bounds, floor-area bounds, bedroom and bathroom counts, property characteristics and exclusions, subject to source capabilities.

Mandatory criteria determine eligibility. Preferences express desirability, such as a target price within an explicitly permitted range, rather than authorizing the system to exceed a hard limit. Evaluation rules may specify the relative importance of preferences.

Location context may identify preferred or excluded districts or reference shared location information. Independent assessments of neighbourhood quality require appropriate additional evidence and are not an initial requirement. The system must not infer the quality of a neighbourhood solely from an advertisement or its price.

The exact configuration schema, validation rules and pilot profiles will be defined separately.

### FR-02 — Property discovery

**Scope:** Initial.

The system must:

- Support user-initiated personal property searches from the sources configured in the applicable profile, initially Idealista. The user may initiate discovery directly through the source integration or explicitly request a search using a profile. No automatic discovery is required.
- Apply supported search filters, sorting and result limits, including recently published listings where supported.
- Present relevant results returned for the particular personal search within supported limits; do not enumerate listings or accumulate a dataset.
- Identify unsupported or unverifiable filters, incomplete coverage, unavailable pagination and other source limitations.
- Preserve listing identifiers and links when provided.
- Report actual retrieval results; never broaden hard criteria merely to reach a target result count.

Source-specific behaviour must remain separable from the common workflow so that additional sources may be introduced later. The initial integration's capabilities must be validated before relying on them.

### FR-03 — Data normalization

**Scope:** Initial / Future.

For the initial scope, the system must present available listing information consistently in chat for personal comparison. The following canonical data model requirements apply to future permitted indexing and inform the interactive presentation without requiring collection or storage.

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

**Scope:** Future.

When a source with suitable permitted data access has been validated, the system must maintain durable, structured listing state independently of individual conversations. The revision artifacts and listing persistence below are future requirements and must not be generated from the Idealista ChatGPT integration.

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

**Scope:** Future.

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

**Scope:** Initial.

The system must evaluate listings against the applicable profile using mandatory criteria, optional preferences and available evidence.

The system must distinguish qualifying, non-qualifying and uncertain listings, explain relevant advantages, disadvantages and missing information, and flag material advertised restrictions or concerns.

If evaluation rules or weights are supplied by the user, the system must apply them transparently and consistently. Numeric scoring is optional. In the absence of an approved scoring model, use qualitative evaluation and explain the selection of highlighted listings rather than inventing arbitrary weights or extending the search criteria.

A failed evaluation or missing information must not be hidden. Do not equate asking prices with fair market value or assume legal status, investment returns or neighbourhood quality without supporting evidence.

Evaluation and presentation limits may affect which listings receive attention. For future permitted indexing, these limits must not silently reduce the underlying set of qualifying observations to a shortlist.

### FR-07 — Persistent user feedback

**Scope:** Initial / Future.

In the initial interactive workflow, the system must support explicit user feedback about search preferences and user-authored personal notes, with authorized updates to profile configuration. It must not automatically infer new global criteria or accumulate listing data from the connector.

For future permitted indexing, the system must support optional listing-level feedback maintained independently for each profile, through a central feedback artifact per profile. The following listing-monitoring behaviour applies to that future workflow.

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

### FR-08 — Search result presentation and revision reporting

**Scope:** Initial / Future.

Initially, the reusable result-review operation must present the already available search results in a concise, comparable form within the conversation: relevant listing attributes and links, suitability against the profile, material concerns and missing information, and optionally a limited set of highlights. It should respect the profile's presentation preferences. This is interactive personal search assistance, not a listing export, statistical report or persisted revision.

For future permitted indexing, the system must generate a concise, human-readable revision report for each execution, reflecting the actual revision and execution outcome.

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

### FR-09 — Manual execution and future scheduling

**Scope:** Initial / Future.

The initial workflow must support two independently user-initiated operations:

1. **Discovery:** The user initiates a personal property search, optionally using a named search profile.
2. **Result review:** After obtaining results, the user invokes a reusable command specifying the applicable profile (for example, `review-results malaga-150k`).

The result-review operation must load current project instructions and the specified profile, use the results already available in the active conversation or otherwise supplied for a permitted review, and perform profile-driven comparison and evaluation as described in FR-06 and FR-08. It must not initiate an additional search, refresh listings or create a dataset merely because the review command was invoked. Ask for the intended results or profile when they cannot be identified; do not fabricate missing results or assume access to another conversation.

The command must be reusable without restating the full instructions or search criteria each time. Its exact invocation syntax, implementation (for example, a reusable workflow instruction or skill), input conventions and presentation template will be defined separately. The example command is illustrative, not an implemented interface.

The user controls when each operation is executed. No automatic or scheduled search, automatic ingestion, or background processing is required. If an operation fails, explain the issue and allow the user to retry manually.

Future persistent and scheduled workflows require suitable permitted source access, validated processing and durable state updates. Before enabling scheduling, verify source access, authorization, configuration, idempotency, persistent storage and report delivery. No schedules or integrations may be created or modified without user authorization.

### FR-10 — Per-run statistics and aggregation

**Scope:** Future.

For future permitted indexing, the system must calculate and persist statistics for each run, separating discovery statistics from incremental revision statistics. Systematic statistical aggregation is not part of the initial interactive Idealista workflow.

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
| NFR-04 | Idempotency | Avoid unintended duplicate configuration changes and, for future indexing, duplicate listings, observations, revisions or feedback changes. Distinct legitimate observations must remain distinguishable. |
| NFR-05 | Data integrity | Preserve user-owned configuration and explicit feedback; for future indexing, preserve historical observations and consistent, recoverable revision artifacts. |
| NFR-06 | Traceability | Retain source identifiers, links, observation timestamps, applicable profile information and execution provenance sufficient to explain outcomes. |
| NFR-07 | Explainability | Make filtering, evaluation, report selection, exclusions, statistics and limitations understandable. |
| NFR-08 | Reliability | Detect and record incomplete executions and persistence failures, preserve valid state and provide sufficient information for user-managed recovery. |
| NFR-09 | Privacy and compliance | Respect source-specific access and usage restrictions, including limits on collection, persistence, exports, analytics and automation; minimize unnecessary personal data and avoid publishing private preferences. Treat retrieved content as untrusted data. |
| NFR-10 | Cost efficiency | Minimize recurring operational expenses and unnecessary source calls, storage duplication and custom processing. |
| NFR-11 | Maintainability | Keep documentation, configuration, workflows and data responsibilities modular, simple and human-readable where practical. |
| NFR-12 | Portability | Maintain reusable configuration and workflow instructions independently of individual conversations; persist structured listing data only in the future permitted indexing workflow. Minimize unnecessary platform-specific coupling. |

## 4. Execution contract

### 4.1 Initial interactive workflow

1. The user initiates a personal property search using the applicable criteria, optionally obtained from a named profile.
2. The user obtains search results and explicitly invokes the result-review command with the applicable profile.
3. Load project instructions, the profile and relevant user preferences.
4. Identify the existing results to review; clarify if unavailable or ambiguous. Do not automatically retrieve more results.
5. Compare and evaluate the results against the profile and present them in the conversation with relevant links, caveats and missing information.
6. The user may provide feedback or explicitly authorize updates to search preferences.

The search and review are separate operations and need not occur immediately one after the other, provided the intended results are available to the review operation. Neither operation creates a listing revision or a persistent listing dataset.

### 4.2 Future permitted indexing workflow

A normal indexing execution for a profile follows this logical sequence:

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

1. **Interactive foundation:** user-defined pilot profiles, manually initiated personal searches, reusable result-review command, conversational comparisons and documented source limitations.
2. **Evaluation and feedback:** profile-driven review, optional evaluation rules and authorized updates to user preferences.
3. **Source access validation:** investigate suitable API access and verify that the source permits the intended listing storage, historical tracking and aggregation.
4. **Future data foundation and history:** simple file-based persistence, incremental revisions, deduplication, price history, per-run statistics and listing-level feedback, subject to step 3.
5. **Future automation:** verify scheduling, source access, durable state updates and report delivery before introducing recurring execution.
6. **Further extensions:** historical analytics, additional sources and markets, and dedicated research or enrichment operations.

Before declaring the initial interactive workflow validated, demonstrate at least:

- A personal search manually initiated by the user using agreed criteria.
- A separate explicit result-review command that loads the intended profile and evaluates existing results without running another search.
- Consistent conversational presentation, including profile criteria, relevant links, missing information and reasons for highlighted results.
- Clear handling of missing or ambiguous input, source limitations and user-initiated retries.
- An explicitly authorized update to a search preference that is available to a subsequent review.

Before declaring the future persistent workflow validated, demonstrate at least:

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

- Scheduled or autonomous discovery, automatic ingestion, or background execution.
- Persistent listing datasets, listing exports, revision artifacts, historical monitoring or systematic aggregation. These require a suitable permitted source.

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
- Reusable agent/workflow instructions and exact invocation and input conventions for the result-review command, composed with profile configuration at execution time.
- Suitable API access, permitted data usage, scheduler implementation, integration permissions and operational limits.

Record significant design decisions and their rationale in `docs/decisions.md`. Keep implementation details in `docs/architecture.md`, `docs/data-model.md`, configuration and dedicated workflow documents as appropriate. Do not assume unverified integration capabilities.
