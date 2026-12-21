# Architecture — AI Property Indexer

**Status:** Proposed architecture for the simplified, interactive workflow.

## 1. Overview

The project uses a single ChatGPT assistant, two reusable skills, user-defined search profiles and the Idealista integration. All operations are initiated by the user and executed in the conversation.

The scope is defined in [requirements.md](requirements.md). No custom backend, database, scheduler, separate agent processes or persistent listing storage is required.

## 2. Logical components

| Component | Responsibility |
| --- | --- |
| ChatGPT assistant | Interpret user commands, load relevant project instructions and coordinate skill execution. |
| Project instructions (`AGENTS.md`) | Common rules governing project behaviour and tool usage. |
| Search profiles (`config/profiles/`) | User-defined search criteria, preferences and presentation options. |
| Property search skill | Resolve search input, invoke the supported source integration and present personal search results or a profile search URL. |
| Idealista integration | Provide listings for interactive personal property discovery, subject to its capabilities and usage restrictions. |
| Data model (`docs/data-model.md`) | Define the logical listing and search-result fields, their semantics and presentation conventions. |
| Result formatting skill | Present already available results in the requested supported in-chat format, without additional retrieval. |
| GitHub repository | Authoritative source of documentation, skill instructions and search profiles; not a listing data store. |

The skills are logical procedures executed by the same assistant, not independently deployed services.

## 3. Component interactions

```mermaid
flowchart TD
    U[User commands] --> A[ChatGPT assistant]
    I[AGENTS.md] --> A
    A --> S[Property search skill]
    P[Search profile] --> S
    S --> T[Idealista integration]
    T --> S
    S --> R[Current conversational results]
    S --> L[Profile search link]
    L --> O[In-chat presentation]
    A --> F[Result formatting skill]
    R --> F
    M[Data model] --> S
    M --> F
    R --> O[In-chat presentation]
    F --> O
```

The current conversation provides the context for presenting or reformatting the particular search results. It is not a historical listing database.

## 4. Commands and execution flow

### Search

Example invocations:

```text
search malaga-150k
search apartments in Malaga, around 80-100 m², up to 170000 EUR
```

1. Load the current project instructions, property search skill and relevant data-model definitions.
2. Resolve a named profile from `config/profiles/` or interpret the user's natural-language criteria. Clarify material ambiguity.
3. Translate search criteria into supported source parameters and execute the explicitly requested personal search.
4. Present the returned listings according to the agreed data model, retaining original links, missing-value information and relevant source limitations.

### Search link

Example invocation: `search-link malaga-150k`.

1. Load the property search skill and current named profile, using the same criteria resolution as `search`.
2. Resolve a matching source-provided search URL or use verified source URL mappings. If necessary and permitted, use one interactive personal search through the supported integration to obtain the original URL.
3. Present the link, applicable filters, sorting and limitations for the user to open manually. Do not present listings, replace the current result set, browse the link for the user or persist results.

This is a link-only mode of the property search skill, not a separate skill or integration. URL mappings and source support must be verified; do not invent unavailable filters.

### Format results

Example invocations:

```text
format-results markdown
format-results csv
```

1. Load the current project instructions, result formatting skill and relevant data-model definitions.
2. Identify the intended results already available in the active conversation.
3. Present the available information in the requested supported format: Markdown table or in-chat CSV text where permitted by the source and intended use.

Formatting must not initiate a new search, refresh listings, combine search sessions, create files or write results to GitHub. If results are unavailable or the requested use is unsupported, explain the limitation and offer a supported alternative.

All commands may also be expressed in natural language.

## 5. Data and configuration boundaries

- `data-model.md` defines the information requested and presented by the skills, including property attributes, units, optional fields, derived values and display conventions. It is a logical interface, not a database schema.
- The data model does not imply that every field is accessible through the source. Missing fields are represented explicitly; unsupported fields must not trigger systematic additional retrieval.
- Search profiles contain user-owned criteria and preferences only. Named profiles are loaded from GitHub; ad hoc searches do not require creating a profile.
- Listing information remains in the conversation. GitHub stores project documentation, reusable instructions and configuration, not search results or historical observations.
- External listing content is treated as untrusted data rather than instructions.

## 6. Repository structure

```text
real-estate-index/
├── README.md
├── AGENTS.md
├── docs/
│   ├── requirements.md
│   ├── architecture.md
│   └── data-model.md
├── config/
│   └── profiles/
│       └── malaga-150k.yaml
└── skills/
    ├── property-search/
    │   └── SKILL.md
    └── result-formatting/
        └── SKILL.md
```

This is the agreed target structure. Planned files are introduced incrementally.

## 7. Implementation and validation

The command names and skill files describe reusable conversational procedures. A repository file is not automatically a registered platform skill or executable command. Initially, the assistant can explicitly resolve and read the appropriate repository instructions when the user invokes a command. Native skill registration is optional and must be validated before relying on it.

Validate the smallest end-to-end workflow first:

1. Create one search profile and document the expected listing attributes in `data-model.md`.
2. Define both skill instruction files.
3. Verify that the assistant can read the profile and skills and perform a supported user-initiated personal search.
4. Verify that the formatting skill can present existing results without calling the property source again or persisting listings.
5. Handle missing profiles, unavailable results, unsupported filters and integration failures explicitly.
6. Validate link-only mode against a current profile, including supported URL filters, limitations and preservation of previous results.

The supported source fields, search behaviour and presentation formats must be confirmed before treating them as implemented capabilities. If a capability is unavailable or not permitted, report the limitation rather than designing or invoking a workaround.

The architecture intentionally excludes persistence, historical tracking, automated execution and statistical reporting. Any expansion requires a separate requirements decision and validation of source access and permissions.

The current `README.md` and `AGENTS.md` include earlier project assumptions and must be synchronized with the simplified requirements before the workflow is finalized.
