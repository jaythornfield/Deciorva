# Deciorva

**Revisit a decision when the conditions change. Keep the delivery goal in view.**

Deciorva is an Atlassian Forge decision-review workspace for project leads coordinating work across design, legal, operations, and other business functions. When a deadline moves, capacity becomes uncertain, or supporting evidence changes, Deciorva helps a team answer three practical questions:

1. Does our previous decision still hold, and which condition changed the answer?
2. What options remain feasible, uncertain, or infeasible?
3. What would we need to adjust to preserve the same goal, and what would that adjustment cost?

It focuses on **one decision and one delivery goal** rather than becoming another general-purpose project-management system.

## The workflow

**Select the goal and context → confirm inputs → compare options → change a condition → review the recalculation → consider bounded recovery paths → save and revisit a decision version.**

| Capability | Why it matters |
| --- | --- |
| Feasibility checks | Hard constraints are evaluated before comparing preferences; known violations are distinct from missing evidence. |
| Explainable changes | A condition-by-condition comparison shows why an option changed status or why a change made no difference. |
| Bounded recovery paths | Suggested adjustments respect declared ranges and non-negotiable constraints, rather than silently relaxing the goal. |
| Explicit trade-offs | Available capacity, estimated resource demand, timeline changes, and supported work impacts are distinguished. |
| Versioned continuity | A saved decision and its provenance can be referenced across the supported Jira UI, Rovo, and external Atlassian MCP interfaces, subject to installation, authorization, and actual integration availability. |

The business rules use deterministic calculation. Deciorva does not ask an AI model to fabricate resource numbers, override hard requirements, or declare an unknown fact to be zero.

## Example: a launch deadline moves

Imagine a cross-functional team preparing a campaign launch. The delivery objective is unchanged, but the deadline moves forward. The team compares three illustrative approaches:

| Illustrative strategy | Estimated duration | Estimated resource requirement |
| --- | ---: | ---: |
| Standard handoff | 8 planning days | 3 resource units |
| Parallel review | 4 planning days | 5 resource units |
| Specialist support | 2 planning days | 8 resource units |

At a deadline of **10 planning days** and capacity of **6 units**, the standard approach is feasible and has the smallest resource requirement. When the deadline changes to **5 days**, standard handoff becomes infeasible while parallel review remains feasible under the stated inputs. If the deadline falls to **3 days** with capacity unchanged, no listed strategy is feasible. Two *permitted, illustrative* recovery routes are: **extend the deadline from 3 → 4 planning days** so parallel review can fit at 5 resource units, or **increase available capacity from 6 → 8 units** so the 2-day specialist option becomes feasible. The second change is an increase in **available capacity**, not a claim that switching strategies consumes only 2 more units. Each route remains conditional on the stated limits and estimates.

These figures are **editable synthetic estimates**. They are not real staffing levels, actual Jira scheduling data, money, measured customer outcomes, or a scripted single-response demonstration.

## Atlassian context and responsible use

- **Jira and Confluence:** use permitted, selected source context for review. In the contest edition, business-source operations are read-only: the app does not automatically approve work or write business changes back to Jira or Confluence.
- **Rovo and external Atlassian MCP:** designed to help authorized users continue review of an identified saved decision version instead of transcribing a separate answer. The current read-only MCP contract exposes `getContext`, `comparePlans`, `getPlan`, and `getAudit`. Actual external discovery and cross-entry continuation must still be verified through the independent Sharing installation; availability depends on the release, permissions, and client.
- **Facts versus assumptions:** user-entered estimates and scenario inputs are labeled as such. A title, summary, or an AI-generated explanation cannot prove an unprovided deadline, capacity, legal requirement, or owner.
- **Human authority:** decision review and in-app version saving are not permission to execute changes in a customer's systems.

## Installation and testing

A Forge production build has been deployed, but a **public installation link and independent new-site installation have not yet been verified**. The tested Sharing link and exact installation instructions will be supplied after the independent check. Judges will not be asked to use the developer CLI, development account, or private API tokens.

See [Testing instructions](TESTING_INSTRUCTIONS.md) for the example scenario; final click-by-click instructions depend on the independent installation check.

## Documentation

- [Privacy policy](PRIVACY.md)
- [Support and contact](SUPPORT.md)
- [Testing instructions](TESTING_INSTRUCTIONS.md)

**Developer:** Jason Lin · **Contact:** jl8940548@gmail.com

**Source and licensing:** This repository may be made publicly readable for the competition. Public visibility alone does not grant an open-source license. No license to reuse, modify, or distribute source code is granted unless an explicit license is added later.
