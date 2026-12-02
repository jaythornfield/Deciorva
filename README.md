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
- **Rovo and external Atlassian MCP:** authorized users can continue reviewing a saved decision version. In an independent production 2.1.0 installation, the Jira UI, Deciorva Rovo agent and external MCP client retrieved the same earlier version while a later version also existed. All four read-only MCP tools—`getContext`, `comparePlans`, `getPlan` and `getAudit`—were called successfully. Availability still depends on site services, permissions and client configuration.
- **Facts versus assumptions:** user-entered estimates and scenario inputs are labeled as such. A title, summary, or an AI-generated explanation cannot prove an unprovided deadline, capacity, legal requirement, or owner.
- **Human authority:** decision review and in-app version saving are not permission to execute changes in a customer's systems.

## Installation and testing

**Production 2.1.0 passed independent installation and core-workflow acceptance on 2 December 2026.** A separate account, with no app developer-contributor role, installed Deciorva on its own Jira and Confluence site through the official Forge Sharing link. First-run initialization, dynamic reassessment, two saved versions, and exact-version continuation through Jira, Rovo and external MCP were verified.

[Install Deciorva](https://developer.atlassian.com/console/install/ad2f191b-2c9e-4ed7-88f8-9e6ba5a22864?signature=AYABeIohrGIptBLazFPfOPWa%2FKwAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBxLjCBWGB2ykUWizNSNTieQAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDPqh17N8pVVKuIWQfwIBEIA7cxEUxBx5vlozOONrNysc4rPyxs%2BL9YMOfyg5TZQQnYjy6JiEL9%2BNGkToXwThanochqyS6PRmqfvTVzsAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgHQDnGKU8pfwDude%2FNo8a1%2FAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMf5TAfSPU4gVIuTc8AgEQgDt8O3XdpMXJIGLn%2BN5xnGx3Ba1ZjbBhX4cRj5XGFZOU2IlJ%2BCR24Nyjmf2vE9y0YSk%2B4n4g06UhzygILwAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAUDEf%2B6ckd0sO%2F87TB9Xv84AAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAzr4Zb0Jp0d7gdQHZUCARCAO5T6mZk0WhzIum06heY8CvFuALBREC1Olra9GmwyS2wKnDQinmTKKnI13zP6STLYZ%2BD%2FjBTi4LzDJgLqAgAAAAAMAAAQAAAAAAAAAAAAAAAAAEf7wJtJ2mt7oP0Cu36nKd7%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADKUoDkFapNLaUA6VcXTCDckv%2BfVKjSA8Pt3mQQXkT9%2FwVmaQmWOq1eBKfllaNwe06nUW%2F%2BMvaiRkVlcHdTdqILKsGo%3D&product=jira&product=confluence) · [Follow the testing instructions](TESTING_INSTRUCTIONS.md)

The guide includes the verified app controls, per-installation external-tool enablement, a tested OAuth client configuration and the four read-only tool calls. Use your own account, site and saved references; no author credentials, private API token or developer-only installation is required. Ordinary non-administrator access was not separately tested.

## Documentation

- [Privacy policy](PRIVACY.md)
- [Support and contact](SUPPORT.md)
- [Testing instructions](TESTING_INSTRUCTIONS.md)

**Developer:** Jason Lin · **Contact:** jl8940548@gmail.com

**Source and licensing:** This public repository currently contains contest documentation; application source code has not been published here. Public visibility alone does not grant an open-source license. No license to reuse, modify, or distribute application source code is granted unless an explicit license is added later.
