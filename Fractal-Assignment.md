# Part 1: Technical Translation & Metric Governance

## Understanding Marketing Lead Counts: Raw Contacts vs. Attributed Leads
You may notice that Total Converted Leads in the Tableau marketing dashboard is lower than the number of contacts in Snowflake. This is expected because the two sources represent different stages of the marketing data lifecycle.

The raw **stg_hubspot_contacts** table contains HubSpot contact records before reporting rules are applied. It can include test accounts, invalid email addresses, spam records, and duplicate contacts.

For executive reporting, Tableau uses **fct_mktg_leads_deduped**, which applies validation, filtering, deduplication, and attribution rules before a lead is counted.

### How a Raw Contact Becomes an Attributed Lead

<img width="500" height="600" alt="Flow diagram" src="https://github.com/user-attachments/assets/5c0271c6-785d-4770-80ca-bf98256595c8" />

### Which Data Source Should I Use?

| Use case | Data source |
| --- | --- |
| Executive reporting and official marketing KPIs | `fct_mktg_leads_deduped` |
| Raw-data exploration and troubleshooting | `stg_hubspot_contacts` |

**Important:** Do not compare unfiltered contact counts from `stg_hubspot_contacts` directly with Total Converted Leads in Tableau. The raw table does not apply the production metric rules.

### Data Lineage

**Upstream source**: stg_hubspot_contacts

**Production reporting view**: fct_mktg_leads_deduped

**Downstream consumer**: Tableau Marketing Dashboard

**Metric**: Total Converted Leads

**Metric owners**: Marketing Operations / Data Engineering


***
# Part 2: Information Architecture & Asset Standardization

## 2.1 Proposed Information Architecture
The knowledge base should organize information according to user intent, rather than teams, meetings, or individual contributors. This allows business users to find definitions quickly while giving technical users access to implementation details.


<img width="1536" height="1024" alt="Data and Analytics Knowledge Base" src="https://github.com/user-attachments/assets/e6473e2a-c8c4-43f0-9580-b01a9f222b7f" />

## IA Principles

The proposed structure follows four principles:

1. **One canonical definition**: Each production metric or asset has one authoritative page.
1. **Business-first navigation**: Users can navigate by metric or business domain without knowing the underlying table name.
1. **Progressive disclosure**: Business definitions appear before implementation details.
1. **Explicit ownership and lineage**: Production documentation identifies owners and upstream/downstream dependencies.

Meeting notes and temporary SQL snippets should not serve as canonical documentation. Where they contain useful information, that information should be incorporated into the relevant canonical page.

## 2.2 Standard Data Asset Template

# <Asset Name>

## Overview

**Asset type:** Table | View | Data Model | KPI  
**Status:** Draft | Production | Deprecated  
**Business domain:** <Marketing / Growth / Finance / Other>  
**Owner:** <Team or role>  
**Technical owner:** <Team or role>  
**Last reviewed:** <YYYY-MM-DD>

## Business Purpose

Explain what this asset represents, why it exists, and which business questions it supports.

## Business Definition

Provide a plain-language definition of the dataset, model, or KPI.

## Technical Metadata

| Property | Value |
|---|---|
| Database | `<database>` |
| Schema | `<schema>` |
| Object | `<object_name>` |
| Grain | <one row per...> |
| Primary key | `<field_name>` |
| Refresh frequency | <hourly/daily/etc.> |
| Data latency | <expected latency> |

## Key Fields

| Field | Type | Description |
|---|---|---|
| `<field_name>` | `<type>` | <description> |

## Business Logic

Describe the transformations, calculations, filters, and deduplication rules applied to this asset.

## Filters and Exclusions

- `<Filter or exclusion>`
- `<Filter or exclusion>`

## Data Lineage

### Upstream

- `<source_table>`
- `<source_model>`

### Downstream

- `<downstream_model>`
- `<Dashboard/report>`
- `<KPI>`

## Caveats and Edge Cases

> **Note:** `<Important contextual information.>`

> **Warning:** `<Risk that could cause incorrect analysis or reporting.>`

## Validation

Describe how users can validate the asset and identify expected data quality checks.

## Related Resources

- [Related metric](link)
- [Related dashboard](link)
- [Upstream asset](link)

## Change History

| Date | Change | Owner |
|---|---|---|
| YYYY-MM-DD | <Description> | <Owner> |


***

# Part 3: Contributor Style Guide & Practical Application

## 3.1 Data Documentation Quick Style Guide

### Purpose

Use these standards when creating or updating content in the Data & Analytics Knowledge Base. Documentation should help both business and technical users understand an asset without relying on Slack conversations or tribal knowledge.

### Terminology and Syntax

Use the official name of a metric, system, or data asset consistently.

Format technical objects as inline code:

* Tables: mart_attribution_touchpoints_v1
* Fields: attribution_model
* Values: first_touch
* SQL functions and expressions: COUNT(DISTINCT user_id)

Use fenced code blocks for multi-line SQL or code examples.

Define technical terminology the first time it appears when business readers may not recognize it.

### Tone and Voice

* Use clear, concise, professional language.
* Address the reader directly when providing instructions.
* Prefer active voice.
* Avoid conversational phrases such as "basically," "just," or "talk to Sarah."
* Explain why a restriction matters where useful.
* Use specific team or role ownership instead of relying on individual names whenever possible.

### Callouts

Use standardized callouts consistently.

> Note: Provides supplementary information.

> Tip: Provides an optional recommendation or efficiency improvement.

> Warning: Identifies a condition that can result in incorrect data, reporting, or decisions.

> Beta: Identifies functionality that is not approved for unrestricted production use.

Do not use repeated exclamation marks or capitalization to indicate risk.

### Links and Cross-References

Use descriptive link text. Write **See **[Marketing Attribution Model](https://github.com/Narasimmanloganathan/Fractal-Assignment/wiki/link) instead of click here.

Link to canonical documentation rather than duplicating definitions.

For production assets, include both upstream and downstream dependencies.

### Content Structure

Start with business purpose before technical implementation. Use headings, lists, tables, and code blocks to make content scannable.

Every production asset should identify:

* Business and technical ownership
* Grain and primary key
* Refresh frequency
* Business logic
* Upstream and downstream lineage
* Filters and exclusions
* Caveats and known edge cases
* Related resources

Review documentation when business logic or dependencies change.