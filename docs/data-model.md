# Data Model — AI Property Indexer

**Status:** Agreed initial logical model; source field availability subject to validation.

## 1. Purpose

This document defines the logical property data model used by the property-search and result-formatting skills.

Its purpose is to ensure:

- Consistent presentation of property listings.
- Meaningful comparison between properties.
- Consistent attribute names, types and units.
- Explicit representation of unavailable information.
- Separation of source-provided and derived values.

The data model is a conversational interface, not a database or persistence schema.

## 2. Property attributes

Attributes are divided into three categories:

- **Required:** Essential information that should always be requested and presented.
- **Standard:** Information included by default when available.
- **Optional:** Additional information presented when relevant or explicitly requested.

Required attributes are not a guarantee of source availability. Missing required information must be explicitly identified.

### 2.1. Required attributes

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | String | Original source listing identifier. |
| `url` | String | Direct link to the original property advertisement. |
| `price` | Decimal | Current asking price in EUR for the initial Spanish market. |
| `area` | Decimal | Advertised floor area in m². |
| `price_per_sqm` | Decimal | Asking price per square metre; derived attribute. |

The URL is the preferred user-facing identifier. When a direct link is available, displaying the ID separately is not necessary.

The identifier represents an advertisement, not necessarily a unique physical property.

### 2.2. Standard attributes

| Attribute | Type | Example |
| --- | --- | --- |
| `property_type` | String | Apartment |
| `location` | String | Málaga, Cruz de Humilladero |
| `bedrooms` | Integer | 3 |
| `bathrooms` | Integer | 2 |
| `floor` | String | 3 |
| `balcony` | Boolean | Yes |
| `terrace` | Boolean | No |
| `elevator` | Boolean | Yes |
| `condition` | String | Good condition |
| `area_type` | Enum | Built |

### 2.3. Optional attributes

| Attribute | Type | Example |
| --- | --- | --- |
| `parking` | Boolean | Yes |
| `air_conditioning` | Boolean | Yes |
| `storage_room` | Boolean | No |
| `pool` | Boolean | No |
| `garden` | Boolean | No |
| `orientation` | String | South |
| `construction_year` | Integer | 1995 |
| `energy_rating` | String | C |
| `community_fee` | Decimal | 75 EUR/month |
| `publication_date` | Date | 2026-12-20 |
| `description` | String | Short summary of relevant characteristics |
| `restrictions` | String | Advertised occupancy or sale restrictions |

Optional attributes may be requested through a search profile or an ad hoc user request.

## 3. Attribute semantics

### 3.1. Property type

Suggested normalized values:

- `apartment`
- `studio`
- `penthouse`
- `duplex`
- `detached_house`
- `semi_detached_house`
- `terraced_house`
- `other`
- `unknown`

Preserve the distinction between the actual property subtype and the broader source search category.

### 3.2. Area

The `area_type` attribute identifies the meaning of the advertised area.

| Value | Meaning |
| --- | --- |
| `built` | Constructed floor area (*superficie construida*). |
| `usable` | Usable floor area (*superficie útil*). |
| `unspecified` | Area definition not provided by the source. |

Do not treat built and usable areas as directly equivalent. A garden or plot area must not be used to calculate the residential price per square metre.

### 3.3. Price per square metre

Calculated as:

`price_per_sqm = price / area`

Example: EUR 150,000 / 85 m² = EUR 1,765/m² (rounded).

Rules:

- Calculate only when price and a positive floor area are available.
- Round the displayed result to the nearest whole euro.
- Identify the applicable area type when known.
- Do not interpret the calculated value as a property valuation.

### 3.4. Floor

Floor must be represented as a string because some values cannot be expressed unambiguously as integers.

Examples:

| Value | Meaning |
| --- | --- |
| `ground` | Ground floor |
| `1` | First floor above ground |
| `3` | Third floor |
| `basement` | Basement |
| `semi_basement` | Semi-basement |
| `unknown` | Information unavailable |

The original floor designation should be preserved if normalization would introduce ambiguity.

### 3.5. Boolean characteristics

Boolean characteristics support three states:

| Value | Meaning |
| --- | --- |
| `true` | Explicitly confirmed by the listing. |
| `false` | Explicitly stated as unavailable. |
| `unknown` | Not specified or cannot be determined. |

For example, the absence of balcony information does not mean that the property has no balcony.

Balcony and terrace are separate characteristics.

## 4. Search context

Each search should present relevant contextual information independently of individual property attributes.

| Attribute | Description |
| --- | --- |
| `profile_id` | Search profile identifier, if applicable. |
| `source` | Property listing source, initially Idealista. |
| `search_date` | Date of search execution. |
| `transaction_type` | Sale or rent. |
| `currency` | EUR for the Spanish market. |
| `criteria` | Applied search criteria. |
| `result_count` | Number of listings returned. |
| `sorting` | Applied sorting, if known. |
| `limitations` | Unsupported criteria, missing information or source limitations. |

The search execution date must not be confused with the publication date of individual advertisements. A configured `criteria.publication_date.max_age_days` denotes the maximum publication age in calendar days relative to that search date (inclusive), not the age since the last listing update. Report the requested window and whether the source filter was verified; if individual publication dates are unavailable, leave them unknown.

## 5. Default presentation

The default comparison table should include the required and standard user-facing attributes.

Illustrative example using fictional properties:

**Search date:** 2026-12-21  
**Location:** Málaga  
**Currency:** EUR

| Type | District | Price | m² | €/m² | Beds | Baths | Floor | Balcony | Terrace | Lift | Condition | Link |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | --- | --- |
| Flat | Bailén-Miraflores | €145,000 | 82 | 1,768 | 3 | 1 | 2 | Yes | No | Yes | Good | View |
| Flat | Cruz de Humilladero | €159,000 | 90 | 1,767 | 3 | 2 | 4 | Yes | — | No | Good | View |
| Duplex | Ciudad Jardín | €170,000 | 95 | 1,789 | 3 | 2 | Ground | No | Yes | — | Renovation | View |

`—` indicates unknown or unavailable information.

When relevant, the assistant may supplement the table with concise remarks about individual properties, missing information, area definitions or material advertised restrictions.

## 6. Data quality rules

- Never invent missing attribute values.
- Preserve original listing URLs without modification.
- Treat advertised characteristics as source claims.
- Distinguish derived values from source-provided values.
- Do not substitute unknown boolean or numeric values with `false` or zero.
- Do not infer property characteristics solely from the search criteria.
- Do not initiate additional property retrieval during result formatting.
- Respect source-specific usage and presentation restrictions.
- Never persist or export property results as part of this workflow.

## 7. Extensibility

The model may be extended with additional attributes when required by search profiles or user requests.

The initial implementation should not introduce complex nested structures, formal serialization schemas, database entities or source-specific DTOs.
