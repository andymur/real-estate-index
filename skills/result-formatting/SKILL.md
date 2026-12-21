---
name: result-formatting
description: Reformat an existing personal property search result set in the active conversation into a supported in-chat comparison, without another search or persistent write.
---

# Result formatting

## Invocation

- `format-results markdown`: present the existing results as a Markdown comparison table.
- `format-results csv`: present in-chat CSV text only if the source permits the format and intended use.
- Equivalent natural-language requests are supported.

Read the latest `AGENTS.md` and `docs/data-model.md` before formatting.

## Resolve results

- Use only the selected result set already available in the active conversation. Default to the most recent search in that conversation if unambiguous.
- If the intended result set is ambiguous or unavailable, ask the user to identify it. Do not run a search or retrieve details to reconstruct it.
- Do not combine independent search sessions, accumulate listings or create a dataset.

## Present

- Preserve the available listing facts, original URLs exactly as returned, meaning of area, and relevant search context. Follow the required, standard and optional fields in the data model.
- Calculate individual asking price per m² only when price and a positive floor area are available. Mark it as derived and preserve original area semantics.
- Represent unknown fields explicitly; do not convert them to false or zero. Preserve warnings and uncertain matches. Do not invent new details or unsupported ordering.
- Markdown is the default human-readable, in-chat comparison: use the default table described in the data model, with any requested supported columns.
- CSV is conditional on source permissions and the intended use; it is not a file export. For Idealista connector results, do not provide CSV as a data export or dataset. If the requested format is not permitted, explain the limitation and offer the supported Markdown comparison.
- Reformatting does not refresh prices or confirm listing availability; retain the original search date.

## Boundaries

No new property-source calls, file creation, repository changes, external exports, persistent listing records, automated collection or workarounds for source restrictions.
