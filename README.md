# AI Property Indexer

**Status:** Simplified MVP — interactive personal property search; workflow implementation and validation pending.

## Overview

AI Property Indexer is a GPT-first harness that helps the user find suitable residential properties for a potential personal purchase in Spain, without repeating search criteria or workflow instructions.

It combines ChatGPT, the Idealista integration, reusable search profiles and conversational workflows. GitHub is the authoritative source of project documentation, instructions and user-defined profiles. Listing results are presented in the active conversation only.

Despite the project name, the current MVP is a personal property search assistant, not a persistent listing indexer. The earlier indexing, monitoring and historical-tracking design is superseded by the simplified [requirements](docs/requirements.md).

## Scope

| Area | MVP scope |
| --- | --- |
| Market | Spain |
| Source | Idealista via the ChatGPT integration, subject to source capabilities and permissions |
| Transaction | Purchase / sale listings |
| Property type | Residential apartments |
| Search input | Reusable profiles or ad hoc natural-language criteria |
| Execution | Explicitly initiated by the user |
| Output | In-chat listings, profile search links and supported comparisons or reformatted results |
| Storage | GitHub for project documentation, instructions and configuration only |
| Infrastructure | No custom backend, database, scheduler or separate agent processes |

### Goals

- Define search criteria once and reuse them across project conversations.
- Support ad hoc searches without requiring a profile.
- Minimize manual effort through a small, consistent command vocabulary.
- Present relevant listing attributes, original links, missing information and source limitations.
- Reformat existing conversational results without repeating the search.

### Out of scope

- Automated or scheduled searches, background monitoring and systematic listing collection.
- Persistent listing records, historical observations, price tracking, statistical aggregation and listing exports.
- Scraping, systematic enumeration or bypassing source restrictions.
- Automated purchases, negotiations or seller contact.

Expanding the scope requires a separate requirements decision and validation of suitable source access and permissions.

## Quick start

In a ChatGPT conversation with access to this repository and the supported Idealista integration, use a command or an equivalent natural-language request:

```text
help
profiles
show malaga-150k
search
search malaga-150k
search-link malaga-150k
search apartments in Malaga, 80–100 m², up to 170000 EUR
format-results markdown
```

The example profile is planned and must exist before a named search can use it. The assistant reads the latest project instructions and relevant configuration from GitHub.

| Command | Purpose |
| --- | --- |
| `help` | List available commands and examples. |
| `profiles` | List existing search profiles. |
| `show <profile-id>` | Display a named profile without searching. |
| `search` | Select a profile or supply ad hoc criteria. |
| `search <profile-id>` | Run an interactive personal search with the selected profile. |
| `search <criteria>` | Run an interactive personal search using natural-language criteria. |
| `search-link <profile-id>` | Return a profile-based source search URL for manual browsing, with filter limitations. |
| `format-results markdown` | Present existing results as an in-chat comparison table. |
| `format-results csv` | Present existing results as in-chat CSV text only where the source permits the format and intended use; otherwise offer a supported comparison. |

The full command contract is in [AGENTS.md](AGENTS.md). These are conversational conventions, not shell commands or automatically registered platform skills. All commands are read-only: none modifies repository files, saves or exports listings, schedules searches or alters external records. Project maintenance requires a separate explicit request.

## How it works

```mermaid
flowchart TD
    U[User command] --> A[ChatGPT assistant]
    I[Project instructions] --> A
    P[Search profile or ad hoc criteria] --> S[Property search skill]
    A --> S
    S --> T[Idealista integration]
    T --> S
    S --> R[Current conversational results]
    S --> L[Profile search link]
    L --> O[In-chat presentation]
    A --> F[Result formatting skill]
    R --> F
    M[Logical data model] --> S
    M --> F
    R --> O[In-chat presentation]
    F --> O
```

1. Load current project instructions and relevant skill definitions.
2. Resolve a search profile or interpret the user's search criteria.
3. Execute an explicitly requested personal search using supported source parameters.
4. Present the returned listings with their original links and relevant limitations, or the search URL alone when `search-link` is requested.
5. Optionally reformat or compare the intended results already available in the active conversation, without additional retrieval for formatting or persistent writes.

Each search is an independent personal property discovery request. The latest retrieval is not a guarantee of listings published today. Asking prices are not completed transaction prices, and returned listings are not a comprehensive market sample.

## Target repository structure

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

This is the agreed target structure. Planned files are added incrementally; their presence in this tree does not imply they already exist.

| Document or location | Responsibility |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Global instructions, read-only commands and routing |
| [docs/requirements.md](docs/requirements.md) | Active functional and non-functional requirements |
| [docs/architecture.md](docs/architecture.md) | Logical components and execution flow |
| `docs/data-model.md` | Logical property attributes, units, missing-value semantics and presentation conventions |
| `config/profiles/` | User-defined search criteria and preferences |
| `skills/` | Reusable search and result-formatting instructions |

The data model defines the conversational interface, not a storage schema. The skills are repository-based procedures used by the same assistant; native skill registration is optional and is not assumed.

## Implementation and validation

1. Define the logical data model and one pilot search profile.
2. Create the property-search and result-formatting skill instructions.
3. Validate a manual named-profile search and an ad hoc search.
4. Validate profile listing and inspection, and in-chat reformatting without another source call.
5. Verify handling of missing profiles, unavailable result sets, unsupported filters, formats and source errors.
6. Validate link-only mode and its source-specific URL filters.

The documentation and command vocabulary are defined; end-to-end execution, source fields and supported presentation formats still require validation. Unsupported operations must be reported rather than worked around.

## Design principles

- **GPT-first:** Prefer supported integrations and reusable instructions over custom software.
- **Simple and repeatable:** Keep workflows small, version-controlled and easy to invoke.
- **Configurable:** Separate user-owned search criteria from workflow instructions.
- **Evidence-based:** Preserve source links; distinguish advertised facts, derived values and unknowns.
- **Read-only by default:** Commands do not change configuration, repository files or external records.
- **Compliant:** Respect source permissions and keep listing results in the intended personal-search conversation.
