# Deciorva — Installation and Judge Testing Instructions

**Pre-publication review copy.** An independent test installation through the final Sharing link has **not yet been completed**. These instructions describe the intended user journey and must be matched to the final live UI and permissions before submission.

## Three-minute quick start (provisional until independent installation)

1. A site administrator opens the official Deciorva Sharing link and installs it on a judge-owned Atlassian site. The URL and exact consent screens will be added after the independent install test.
2. Open Deciorva through the installed Jira application entry point (exact menu label to be confirmed on the judge-like site). Use the example below with **10 planning days and 6 synthetic resource units**.
3. Move the deadline to **5 days** and inspect why standard handoff becomes infeasible while parallel review can remain feasible. Save the decision and note the resulting version identifier.
4. If your site/client supports it, retrieve that exact version through the read-only Rovo/MCP entry points. Do not use developer credentials or modify Jira/Confluence business records.

**Before final publication:** replace provisional link/menu references using the actual Sharing-link installation and screenshots; no new-site test outcome is claimed here.

## Requirements

- An Atlassian Cloud test site with an eligible Jira installation and an account authorized to install Forge apps.
- A Forge Sharing installation link supplied with the submitted application. **No link is published in this draft.**
- Rovo and an authorized external Atlassian MCP client are optional for the corresponding cross-entry checks, depending on the capabilities available in the judge's Atlassian environment.

No developer-only Forge CLI installation, access to the author's development site, or author-supplied private API token should be required for the judge to install the app.

## Intended setup

1. As a site/app administrator, open the **final Sharing installation link** provided in the Codegeist submission.
2. Select the judge-owned Atlassian site, review the requested scopes, and complete the Atlassian installation/consent flow.
3. Open Deciorva through its installed Jira entry point. Confirm that the workspace loads and can initialize without pre-populated decision data.
4. Follow any on-screen instructions to choose permitted read-only source context or enter the explicitly illustrative scenario. Do **not** paste credentials or sensitive business records.
5. Confirm that the app can save and retrieve its own decision version. Atlassian issues and Confluence pages should not be modified by this exercise.

**Validation gate:** The exact menu entry labels, route to the decision screen, consent behavior, optional setup, and first-run state must be verified in the new independent Demo site before this draft is used as a final judge guide.

## Core what-if scenario

Use a single illustrative delivery goal with these estimated alternatives:

| Option | Duration | Resource demand |
| --- | ---: | ---: |
| Standard handoff | 8 planning days | 3 synthetic units |
| Parallel review | 4 planning days | 5 synthetic units |
| Specialist support | 2 planning days | 8 synthetic units |

1. With a **10-day deadline** and **6 units of available capacity**, inspect the comparison. Standard handoff should be feasible and preferable under the default rule of minimizing resource demand after meeting hard constraints.
2. Change only the deadline to **5 days**. Standard handoff should fail the deadline constraint; parallel review should be feasible, with an explanation of the changed condition.
3. Change the deadline to **3 days** at the same capacity. No listed approach should be feasible; inspect any bounded recovery suggestions and their stated assumptions.
4. Withdraw capacity evidence, where the UI supports it. Options depending on an unknown capacity must be distinguished from options that are demonstrably infeasible.
5. Save the decision, note its exact version/identifier, and retrieve it in the same installed environment. Confirm that the retrieved input and explanation match the saved version rather than an older or unrelated scenario.

**Important:** Planning days and synthetic resource units are illustrative numbers, not real staff counts, dollars, calendar dates, verified Jira facts, or measured business benefits.

## Optional cross-entry continuation

Where the installed release exposes Deciorva through Rovo or an Atlassian MCP client, use the app's documented read-only retrieval tools to request the **exact saved decision version**. Compare the returned identifier, declared inputs, and reasoning with the UI. Do not ask an assistant to approve or write changes. Do not assume a generic Rovo assistant can access Deciorva without the actual app integration and appropriate authorization.

The read-only MCP contract includes `getContext`, `comparePlans`, `getPlan`, and `getAudit`. Tool discovery, authorization, exact invocation syntax, and expected results still require live validation on the independent installation; those steps will be supplied from the actual run, not inferred from local tests.

## Expected limits

- User-entered synthetic values remain estimates; they do not become verified Atlassian facts.
- Jira/Confluence business-source access is read-only in this contest edition; there is no automated business execution or Jira write-back test.
- Decisions must remain scoped to their authorized installation and users; do not use the developer's site or credentials to make a judge scenario appear to work.
- If installation, Rovo continuation, or MCP discovery fails, record the actual observed behavior; do not claim the corresponding acceptance step passed.

**Before publication:** replace all provisional navigation and link references with the verified live steps and supported Rovo/MCP instructions. No install-link test result is claimed by this document.
