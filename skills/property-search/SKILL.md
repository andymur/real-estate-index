---
name: property-search
description: Perform an explicitly initiated interactive personal residential property search using an existing profile or ad hoc criteria, and present supported results in the current conversation.
---

# Property search

## Invocation

- `search`: list actual available profiles or ask for ad hoc criteria; wait for the user's selection.
- `search <profile-id>`: load the profile from `config/profiles/<profile-id>.yaml`.
- `search <criteria>`: interpret the supplied natural-language search criteria without creating a profile.
- Equivalent natural-language requests are supported.

Read the latest `AGENTS.md`, the applicable profile, and `docs/data-model.md` before searching. Follow the active requirements and source-specific rules.

## Resolve input

- Interpret `criteria` as mandatory constraints and `exclusions` as unacceptable advertised conditions. Treat the entire `preferences` section, including `preferences.additional`, as informational context only for the current MVP. Do not apply it to retrieval, eligibility, ranking, or scoring.
- Support location (country, province, city, optionally district), transaction type, property type, price in EUR, area in m², bedroom and bathroom counts, and other supported criteria. Range bounds are inclusive; omit unprovided bounds.
- `property_type: any` means any residential home type, not an apartment-only filter or non-residential properties.
- Treat `search.max_results` and `search.sort_by` as preferred source-dependent execution parameters, and `presentation.format` as a preferred in-chat format.
- For ad hoc input, infer clear values from natural language and disclose material defaults (Spain, sale, Idealista, EUR, m², up to 10 results, source ordering unless otherwise requested). Do not arbitrarily impose a property subtype or other missing hard constraint.
- Ask a concise question when geography, profile identity, units or other material criteria are ambiguous. Do not silently relax constraints or invent profiles.

## Execute

- Use the supported Idealista integration only for the user's own interactive property search. Do not use it to test extraction, enumerate listings, build datasets, generate exports or conduct automated collection.
- Translate resolved criteria into the supported search parameters and a concise natural-language query in the user's language. For Spain use country `es`; for an English conversation use locale `en-GB`. For an unrestricted residential type, use the broad residential category or its default.
- Respect source limits. The current Idealista connector accepts at most 20 results per search call. If the profile requests a higher maximum, apply the effective cap and disclose it; the profile remains unchanged. Do not issue follow-up batches, partition searches, paginate or use another mechanism to circumvent source limits. Provide the original search URL when supplied so the user can continue on Idealista.
- Include supported mandatory constraints and exclusions in the search as appropriate. Do not include any profile preferences (including free-text `preferences.additional`) in source query text or structured filters.
- Request the preferred sorting when supported; if newest-first sorting or publication dates cannot be verified, do not claim chronological ordering or that listings were published today.
- Do not retrieve listing details in bulk to fill missing attributes. Specific details may be requested separately by the user for selected properties, subject to source rules.

## Present and evaluate

- Use `docs/data-model.md` for field semantics and presentation. Show the actual returned listings relevant to the personal search, original links exactly as returned, individual asking price per m² when calculable, and available standard attributes.
- Check mandatory criteria against returned information. Exclude clearly non-qualifying properties and those with confirmed excluded conditions; identify uncertain matches separately. Do not filter, prioritize, reorder, rank or score results based on preferences; preserve the supported search ordering. Preferences may be discussed separately only if the user requests qualitative commentary, without changing the result set or order. Do not invent scores or infer neighbourhood quality from adverts alone.
- Distinguish built, usable and unspecified area. Mark missing values explicitly, never as zero or false. Do not infer unreported attributes from the query itself.
- Present a concise search context: profile or ad hoc criteria, source, search date, actual count, requested versus supported result limit, sorting and limitations.
- Honour the preferred in-chat format when allowed. If a format is unavailable or not permitted, explain and use a supported personal comparison.
- If no results or the source fails, explain the actual outcome. Do not retry by changing criteria or source without the user's direction.

## Boundaries

Read-only, user-initiated operation. Do not modify the repository, contact sellers, schedule searches, create files, persist results, combine search sessions, or bypass source restrictions.
