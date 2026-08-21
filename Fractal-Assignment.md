# Part 1: Technical Translation & Metric Governance

## Understanding Marketing Lead Counts: Raw Contacts vs. Attributed Leads
You may notice that Total Converted Leads in the Tableau marketing dashboard is lower than the number of contacts in Snowflake. This is expected because the two sources represent different stages of the marketing data lifecycle.

The raw **stg_hubspot_contacts** table contains HubSpot contact records before reporting rules are applied. It can include test accounts, invalid email addresses, spam records, and duplicate contacts.

For executive reporting, Tableau uses **fct_mktg_leads_deduped**, which applies validation, filtering, deduplication, and attribution rules before a lead is counted.

### How a Raw Contact Becomes an Attributed Lead

<p align="center">
<img width="500" height="600" alt="Flow diagram" src="https://github.com/user-attachments/assets/5c0271c6-785d-4770-80ca-bf98256595c8" />
</p>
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

## 3.2 Practical Rewrite

### Marketing Attribution Touchpoints

**Table**: mart_attribution_touchpoints_v1
**Asset type**: Data mart
**Status**: Production
**Refresh frequency**: Hourly

### Business Purpose

The mart_attribution_touchpoints_v1 table contains marketing touchpoint data from Facebook and Google. It associates advertising clicks with users to support marketing attribution analysis.

### Matching Logic

The table uses the following logic to associate a click with a user:

1. Retrieve click data from Facebook and Google.
1. Match each click to a user by using user_id.
1. If user_id is NULL, use the IP address as a fallback matching method.

> Warning: IP address matching can produce inaccurate user associations. Consider this limitation when analyzing records where user_id is NULL.

### Attribution Models

The attribution_model field supports the following values:

| Value | Description | Status |
| --- | --- | --- |
| `first_touch` | Identifies the first-touch attribution model. | Supported |
| `last_touch` | Identifies the last-touch attribution model. | Supported |
| `linear` | Identifies the linear attribution model. | Beta |

> Beta: The linear attribution model is currently in beta testing. Contact the Operations team before using this model.


***
# Part 4: Systems Thinking & Framework Design

## AI Customer Support Bot – Decision & Escalation Guide

### Purpose
This guide defines the operational rules for an AI Customer Support Bot handling post-order support requests. It separates decisions the bot can execute autonomously from conditions requiring Tier-2 human review.

The thresholds below are proposed operational guardrails for this case study and should be validated against the organization's production refund, safety, fraud, and customer support policies before implementation.

### Autonomous Resolution Logic

| Intent | Required Data Inputs | Autonomous Action | Hard Guardrails / Limits |
| --- | --- | --- | --- |
| **A. Late Delivery Inquiry** | Order status, promised ETA, current timestamp, driver GPS/location delta, driver status, previous delay notifications | Provide current status; calculate updated ETA; trigger automated driver ping when supported; notify customer of delay; issue approved low-value service credit | Escalate if driver cannot be located, delay exceeds configured maximum, repeated driver contact fails, customer reports a safety issue, or compensation exceeds autonomous limit |
| **B. Missing / Incomplete Order** | Order ID, itemized receipt, delivered status, missing item(s), item value, previous refund history | Confirm affected items and issue refund/credit for eligible missing items within configured limit | Escalate when claim value exceeds limit, refund frequency exceeds policy, entire high-value order is reported missing, or fraud/risk rules trigger |
| **C. Damaged / Quality Issue** | Order details, affected items, item value, complaint category, optional image evidence, refund history | Record quality complaint and issue refund/credit for eligible low-risk quality issues within configured limit | Immediately escalate allergy, illness, contamination, foreign-object, tampering, or other safety-related reports; escalate compensation above autonomous limit |
| **D. Address / Delivery Instructions Change** | Order status, driver assignment, current driver location, original address, requested address/instructions, delivery-zone eligibility | Update delivery instructions or address when the order state and delivery policy permit it; notify driver through supported workflow | Do not autonomously change address when delivery is completed, new address is outside the eligible area, pricing materially changes, or the change creates a safety/security concern |

### Example Autonomous Compensation Rule

### Example Autonomous Compensation Rule

```
IF request is eligible
AND compensation <= $15
AND lifetime refund frequency <= 3
AND no safety or fraud trigger exists
THEN
    resolve autonomously
ELSE
    escalate to Tier-2
```

## Deterministic Escalation Engine (AI to Human Hand-off)

The escalation engine defines the conditions under which the AI Customer Support Bot must stop autonomous handling and transfer the conversation to a live Tier-2 agent.

The objective is to ensure that high-risk, ambiguous, sensitive, or unresolved customer issues are handled by a human agent without requiring the customer to repeat information already provided to the bot.

### Escalation Flow

<p align="center">
<img width="504" height="600" alt="Escalation Flowchart" src="https://github.com/user-attachments/assets/3030bd04-163a-4d79-a7ad-0a06f0ae4bde" />
</p>

### Category 1: Intent & Data Triggers
The bot must immediately stop autonomous resolution and escalate the conversation when the request involves a high-risk issue, requires human judgment, or cannot be resolved safely with available data.

| Trigger | Example | Required Bot Behavior |
| --- | --- | --- |
| **Food safety issue** | Foreign object, contamination, spoiled food | Stop standard refund flow and escalate immediately |
| **Severe allergy report** | Customer reports an allergic reaction or allergen exposure | Escalate immediately |
| **Driver altercation** | Customer reports an argument, threat, harassment, or physical confrontation involving the driver | Escalate immediately |
| **Customer safety concern** | Customer reports feeling unsafe during delivery | Escalate immediately |
| **Suspected fraud** | Repeated abnormal refund requests or suspicious account activity | Escalate for investigation |
| **High-value compensation** | Refund or credit exceeds the bot's approved autonomous threshold | Escalate for agent approval |
| **Conflicting order data** | Order status, payment information, or delivery data is inconsistent across systems | Do not infer the correct value; escalate |
| **Missing required data** | Required API data cannot be retrieved | Escalate |
| **Unsupported request** | Requested action is outside the bot's authorized capabilities | Escalate |
| **Customer requests a human** | Customer explicitly asks to speak with an agent | Escalate without further autonomous troubleshooting |

> Important: Safety-related issues take priority over all other resolution rules. The bot must not continue routine troubleshooting or compensation processing after a safety trigger is detected.

### Category 2: AI Performance & Sentiment Triggers

The bot must also escalate when its confidence or interaction quality falls below defined operational thresholds.

| Trigger | Threshold / Condition | Required Action |
| --- | --- | --- |
| **Low intent confidence** | Intent confidence score < 0.65 | Escalate |
| **Repeated customer intent** | Customer repeats or restates the same issue 3 times | Escalate |
| **Strong negative sentiment** | Sentiment polarity score < -0.6 | Escalate |
| **Repeated bot failure** | Bot provides unsuccessful resolution attempts multiple times | Escalate |
| **Ambiguous intent** | Multiple possible intents remain after clarification | Escalate |
| **Conflicting intents** | Customer request maps to multiple resolution paths with conflicting actions | Escalate |
| **API or system failure** | Bot cannot complete an approved action because a required service is unavailable | Escalate |
| **Missing confidence** | Intent or sentiment scoring service fails to return a valid result | Escalate |
| **Customer frustration** | Customer indicates that the bot is not understanding or resolving the issue | Escalate |

### Handoff Protocol

When an escalation condition is met, the bot must complete the following actions:

1. Stop further autonomous decision-making for the affected issue.
1. Do not execute additional refunds, credits, order changes, or other account-changing actions unless already approved.
1. Preserve the complete conversation history.
1. Generate a concise summary of the customer's issue.
1. Record the escalation condition that triggered the transfer.
1. Include relevant customer, order, and operational data.
1. Record actions already performed by the bot.
1. Route the conversation to the appropriate Tier-2 queue.
1. Inform the customer that the conversation is being transferred to a live support agent.
1. Pass the complete handoff payload to the human agent console.

The Tier-2 agent should receive the conversation context before joining so the customer does not need to explain the issue again.

### Handoff Payload Specification

The bot must generate a structured metadata payload during escalation.


```json
{
  "conversation_id": "<conversation_id>",
  "customer_id": "<customer_id>",
  "order_id": "<order_id>",
  "detected_intent": "<intent_name>",
  "intent_confidence": 0.62,
  "sentiment_score": -0.72,
  "issue_summary": "<concise summary of the customer issue>",
  "customer_request": "<requested resolution>",
  "order_context": {
    "order_status": "<status>",
    "order_value": "<amount>",
    "delivery_status": "<status>",
    "driver_status": "<status>"
  },
  "affected_items": [
    "<item_name>"
  ],
  "actions_already_taken": [
    "<bot action>"
  ],
  "refund_or_credit": {
    "amount": 0,
    "currency": "USD"
  },
  "escalation_category": "<Intent & Data | AI Performance & Sentiment>",
  "escalation_trigger": "<specific trigger>",
  "recommended_next_action": "<recommended Tier-2 action>",
  "conversation_summary": "<chronological summary of the interaction>"
}
```

### Required Handoff Fields

| Field | Description |
| --- | --- |
| `conversation_id` | Unique identifier for the current support conversation |
| `customer_id` | Unique customer identifier |
| `order_id` | Order associated with the issue |
| `detected_intent` | Intent identified by the bot |
| `intent_confidence` | Confidence score for the detected intent |
| `sentiment_score` | Current customer sentiment score |
| `issue_summary` | Concise summary of the reported issue |
| `customer_request` | Resolution requested by the customer |
| `order_context` | Relevant order, delivery, and driver information |
| `actions_already_taken` | Actions completed by the bot before escalation |
| `refund_or_credit` | Any compensation already issued |
| `escalation_category` | Category responsible for the escalation |
| `escalation_trigger` | Exact condition that caused the escalation |
| `recommended_next_action` | Suggested next step for the Tier-2 agent |
| `conversation_summary` | Brief chronological summary of the interaction |

### Handoff Quality Requirements

Before completing the transfer, the bot must verify that:

* The escalation reason is clearly identified.
* Required customer and order context is included.
* Previous bot actions are recorded.
* Any refunds or credits already issued are visible.
* The customer request is summarized accurately.
* The complete conversation history is available to the Tier-2 agent.
* No unsupported conclusions are added to the handoff summary.

> **Note**: The example thresholds for repeated intent, sentiment score, and intent confidence are based on the case-study requirements. Production thresholds should be configurable and governed by the organization's customer support policies.