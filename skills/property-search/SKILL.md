---
name: property-search
description: Perform an explicitly initiated interactive personal residential property search using an existing profile or ad hoc criteria, and present supported results or a source search link in the current conversation.
---

# Property search

## Invocation

- `search`: list actual available profiles or ask for ad hoc criteria; wait for the user's selection.
- `search <profile-id>`: load the profile from `config/profiles/<profile-id>.yaml`.
- `search <criteria>`: interpret the supplied natural-language search criteria without creating a profile.
- `search-link <profile-id>`: load the named profile and return the source search URL for the user's own manual browsing, instead of a listing table.
- Equivalent natural-language requests are supported.

Read the latest `AGENTS.md`, the applicable profile, and `docs/data-model.md` before searching. Follow the active requirements and source-specific rules.

## Resolve input

- Interpret `criteria` as mandatory constraints and `exclusions` as unacceptable advertised conditions. Treat the entire `preferences` section, including `preferences.additional`, as informational context only for the current MVP. Do not apply it to retrieval, eligibility, ranking, or scoring.
- Support location (country, province, city, optionally district), transaction type, property type, price in EUR, area in m², bedroom and bathroom counts, and other supported criteria. Range bounds are inclusive; omit unprovided bounds.
- `criteria.publication_date.max_age_days` is an optional positive integer defining a rolling maximum publication age in calendar days relative to the search date (inclusive). If omitted, do not apply a publication-date filter. Publication date is distinct from listing update date and search date.
- `property_type: any` means any residential home type, not an apartment-only filter or non-residential properties.
- Treat `search.max_results` and `search.sort_by` as preferred source-dependent execution parameters, and `presentation.format` as a preferred in-chat format.
- For ad hoc input, infer clear values from natural language and disclose material defaults (Spain, sale, Idealista, EUR, m², up to 10 results, source ordering unless otherwise requested). Do not arbitrarily impose a property subtype or other missing hard constraint.
- Ask a concise question when geography, profile identity, units or other material criteria are ambiguous. Do not silently relax constraints or invent profiles.

## Execute

- Use the supported Idealista integration only for the user's own interactive property search. Do not use it to test extraction, enumerate listings, build datasets, generate exports or conduct automated collection.
- Translate resolved criteria into the supported search parameters and a concise natural-language query in the user's language. For Spain use country `es`; for an English conversation use locale `en-GB`. For an unrestricted residential type, use the broad residential category or its default.
- Respect source limits. The current Idealista connector accepts at most 20 results per search call. If the profile requests a higher maximum, apply the effective cap and disclose it; the profile remains unchanged. Do not issue follow-up batches, partition searches, paginate or use another mechanism to circumvent source limits. Provide the original search URL when supplied so the user can continue on Idealista.
- For Idealista, use the plain name of the most specific requested geographic entity in the query. For Málaga city, use exactly `Malaga` (e.g. `Homes for sale in Malaga, ...`), not `Málaga capital`, `Malaga city`, or municipality qualifiers: the plain name resolved to the named city search, whereas the qualified query produced a custom search area. Do not repeat a parent province or region when it could be interpreted as the requested search area. Retain the full location and geographic level in the profile for validation, and use parent geography only where necessary to disambiguate. Check the returned location, search summary and search URL against the intended geography; flag custom or ambiguous areas and never silently broaden the geographic scope.
- Include supported affirmative mandatory constraints in the source query. Do not include negated exclusion terms (such as occupied properties, auctions or bare ownership) in Idealista query text; the connector may interpret them as inclusion filters. Apply all exclusions during post-search validation instead. Do not include profile preferences (including free-text `preferences.additional`) in source query text or structured filters.
- When `criteria.publication_date.max_age_days` is set, request the publication filter explicitly in the source query (e.g. `published within the last 30 days`). Check the returned search summary and search URL for evidence that the requested filter was applied. A newest-first sort is not a publication-date filter. If the source uses an unverified or different time window or only an update-date filter, disclose the mismatch; do not silently substitute or claim the requested window was applied. Use available publication dates to identify out-of-window listings and mark unverifiable matches as uncertain when the source filter cannot be confirmed. Do not fetch listing details in bulk or run follow-up date ranges.
- Request the preferred sorting when supported; if newest-first sorting or publication dates cannot be verified, do not claim chronological ordering or that listings were published today.
- Do not retrieve listing details in bulk to fill missing attributes. Specific details may be requested separately by the user for selected properties, subject to source rules.

## Link-only mode (`search-link <profile-id>`)

- Resolve the current profile using the same mandatory criteria, exclusions, preferences and sorting semantics as `search`. The publication-age criterion applies here too when configured.
- Prefer a matching source-provided search URL already available in the active conversation or construct a URL only from verified source-specific location and filter mappings that reflect the current criteria. Do not invent URL parameters or reuse a stale or mismatched URL. Preserve a source-returned URL exactly, including its query parameters.
- When a reliable URL cannot be obtained this way, use the permitted integration for a single user-initiated personal property search to resolve its original search URL, if supported and permitted. Do not make additional calls, browse or scrape listings to extend coverage, or open the link on the user's behalf. If no suitable URL is available, explain the limitation without fabricating a link.
- Return the clickable search URL, profile ID, encoded or verified criteria and sorting, and any missing, unsupported or unverified filters. Exclusions requiring listing-level inspection remain unverified; preferences remain informational only. Do not imply that a link-only response validates individual properties, confirms availability or proves full profile compliance.
- Do not display a listing table or establish a new result set for `format-results` from a link-only request. Preserve any previous result set unchanged. No repository changes, persisted results, scheduling or data export.

## Present and evaluate

- Use `docs/data-model.md` for field semantics and presentation. Show the actual returned listings relevant to the personal search, original links exactly as returned, individual asking price per m² when calculable, and available standard attributes.
- Check the returned search summary and search URL, where available, for geographic and other filter mismatches. Validate each returned listing against the full mandatory criteria, especially municipality, and check its available description and features for excluded sale or occupancy conditions. Exclude clearly non-qualifying properties and those with confirmed excluded conditions; identify uncertain matches separately. Absence of an exclusion in the listing text does not prove that the corresponding condition is absent. Post-search validation can only reduce or classify the existing results, never increase the source result limit or trigger additional retrieval. Disclose mismatches even if some usable results remain. Do not filter, prioritize, reorder, rank or score results based on preferences; preserve the supported search ordering. Preferences may be discussed separately only if the user requests qualitative commentary, without changing the result set or order. Do not invent scores or infer neighbourhood quality from adverts alone.
- Distinguish built, usable and unspecified area. Mark missing values explicitly, never as zero or false. Do not infer unreported attributes from the query itself.
- Present a concise search context: profile or ad hoc criteria, source, search date, actual count, requested versus supported result limit, sorting and limitations.
- Honour the preferred in-chat format when allowed. If a format is unavailable or not permitted, explain and use a supported personal comparison.
- If no results or the source fails, explain the actual outcome. Do not retry by changing criteria or source without the user's direction.

## Boundaries

Read-only, user-initiated operation. Do not modify the repository, contact sellers, schedule searches, create files, persist results, combine search sessions, or bypass source restrictions.
