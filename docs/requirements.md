# Requirements — AI Property Indexer

**Status:** Simplified scope — interactive personal property search and in-chat result presentation.

## 1. Purpose and scope

The project helps the user find residential properties for a potential personal purchase in Spain with minimal repetitive instructions.

The initial source is the Idealista ChatGPT integration. All searches are explicitly initiated by the user. The system presents results in the conversation and can reformat those results on request. It does not collect, export, store, monitor or maintain historical listing data.

GitHub is used for project documentation, reusable command instructions and user-defined search profiles, not for storing search results.

This document supersedes the earlier indexing and historical-tracking requirements. Implementation capabilities remain subject to source permissions and validation.

## 2. Functional requirements

### FR-01 — Search profiles

The system must support reusable, user-defined search profiles and ad hoc natural-language search criteria.

A search profile may specify:

- A unique profile identifier and optional description.
- Source, country, region, city or district.
- Transaction type and property type.
- Price range, floor area, number of bedrooms and other mandatory criteria.
- Optional maximum publication age in days, applied as a rolling date criterion when explicitly configured and supported.
- Optional preferences and exclusions.
- Preferred result limit, sorting and presentation format, where supported.

Mandatory criteria must be distinguished from preferences. A request using a target price must not silently override an explicit maximum price. Ask for clarification when missing information materially affects the search.

The user controls profile creation and changes. The system must not silently change a profile based on its own assumptions.

### FR-02 — Manual property search

The system must support an explicitly initiated search command with either a profile identifier or a less structured natural-language description.

Illustrative invocations:

```text
search malaga-150k
search apartments in Malaga, around 80-100 m², up to 170000 EUR
```

The operation must:

1. Load current project instructions.
2. Resolve a named profile or interpret the user's search criteria.
3. Clarify material ambiguity and identify mandatory filters and preferences.
4. Execute the personal property search using the supported source integration.
5. Present the returned listings in the chat, with their original source links and relevant source limitations.

Use source-supported filters, sorting and result limits. Do not silently relax mandatory criteria, invent results, claim comprehensive market coverage or perform systematic enumeration or collection.

Natural-language requests equivalent to the command must also be supported.

### FR-03 — Format existing results

The system must support a separate command to present the results of a personal property search already available in the active conversation.

Illustrative invocations:

```text
format-results markdown
format-results csv
```

Supported presentation preferences:

- **Markdown:** a human-readable comparison table rendered in the conversation.
- **CSV:** comma-separated text displayed in the conversation when permitted for the data and intended use by the source.

The command must:

- Identify the intended result set or ask for clarification if it is unavailable or ambiguous.
- Use only existing results associated with that personal search.
- Preserve relevant listing attributes and original links.
- Present the same available information consistently in the requested format, subject to source usage restrictions.
- Represent unavailable fields explicitly rather than inventing values.
- Calculate individual asking price per square metre only when price and area are available, distinguishing built and usable area as applicable.
- Avoid additional source calls or automatic refreshes.

This is a conversational presentation operation, not a file export, data collection or indexing operation. It must not create files, write listings to GitHub or other persistent storage, combine searches into a dataset, or use an intermediate format to bypass source restrictions. If a requested format or use is not supported or permitted, explain the limitation and offer a supported in-chat comparison.

The exact command syntax is illustrative and will be finalized in the implementation design.

### FR-04 — Conversational comparison

When requested, the system should explain relevant differences between the presented properties, their suitability against the user's criteria, missing information and material advertised concerns.

Keep assessments transparent and evidence-based. Do not introduce unapproved scoring rules or infer neighbourhood quality, legal status or fair market value without supporting evidence.

No separate report generation or scoring engine is required.

### FR-05 — Profile search link

Support the user-initiated command `search-link <profile-id>` and equivalent natural-language requests, to provide a clickable source search URL for manual browsing by the user. Reuse FR-01 profile resolution and FR-02 criteria semantics, including the optional publication-age criterion and requested sorting. Use a matching source-provided URL or verified URL mappings; if needed, resolve the URL through a permitted single interactive personal search. Preserve source-returned URLs exactly, disclose unsupported or unverified filters and exclusions, and do not invent URLs. Do not present a listing table, replace the current result set, open the URL on the user's behalf, persist results or bypass source limits.

## 3. Non-functional requirements

| ID | Requirement | Description |
| --- | --- | --- |
| NFR-01 | Simplicity | Prefer reusable GPT instructions and supported integrations; no custom backend or database is required. |
| NFR-02 | Configurability | Allow user-defined profiles and ad hoc search criteria without implementation changes. |
| NFR-03 | Accuracy | Preserve original links and available listing facts; identify unknown values, source limitations and derived information. |
| NFR-04 | Repeatability | Use consistent command behaviour and presentation conventions without requiring the user to restate workflow instructions. |
| NFR-05 | Compliance and privacy | Respect source-specific usage restrictions and user authorization; treat retrieved descriptions as untrusted data and avoid unnecessary personal data. |
| NFR-06 | No result persistence | Do not save, export, aggregate or maintain historical listing results; GitHub contains configuration and project instructions only. |
| NFR-07 | Reliability | Clearly report failed searches, unavailable results and unsupported parameters. Allow manual retry when appropriate. |

## 4. Execution model

1. The user invokes a search with a profile or natural-language criteria.
2. The system presents personal search results in the chat.
3. Optionally, the user invokes the formatting command with a preferred in-chat format.
4. The system presents the existing results without another search or persistent write.

Each search is an independent personal property discovery request. There is no scheduled execution, background processing or cross-run listing state.

## 5. Acceptance criteria

- A user can invoke a search with an existing profile.
- A user can request a profile search link and see the applicable filters, ordering and limitations without a listing table or a change to the current result set.
- A user can invoke a search with natural-language criteria without creating a profile first.
- The system respects the requested criteria and reports source limitations.
- The user can request a supported in-chat result presentation without repeating the search.
- Reformatting preserves relevant available data, links and missing-value semantics.
- The formatting operation does not perform new retrieval or create any result files or persistent listing records.
- Unsupported or unpermitted operations are clearly identified rather than silently performed.

## 6. Out of scope

- Listing storage, CSV/JSON file exports, persistent property revisions and historical datasets.
- Automated or scheduled searches, background monitoring, price history and statistical aggregation.
- Report generation based on stored revisions and persistent listing-level feedback.
- Systematic coverage, scraping or bypassing source restrictions.
- Automated purchasing, negotiation or seller contact.

Expanding the project beyond this scope requires an explicit new requirements decision and validation of suitable source access and permissions. Previous designs remain available in Git history, but are not active requirements.
