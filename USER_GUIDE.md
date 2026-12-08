# Deciorva — User Guide

**Production 2.2.0** · Start here if you are new to Deciorva.

Deciorva helps you answer a simple question: **when a deadline, available capacity or piece of evidence changes, which delivery choice still fits, and why?** It compares planning options and helps you discuss the result. It does not approve a decision, execute work or update Jira or Confluence business records.

[Installation and judge testing](TESTING_INSTRUCTIONS.md) · [Privacy](PRIVACY.md) · [Support](SUPPORT.md)

## 1. Get started in three steps

1. **Install.** Follow the [official installation instructions](TESTING_INSTRUCTIONS.md#install-on-your-own-site). A site administrator installs Deciorva on your own Atlassian site. Jira is required; Confluence is optional. If you are not a site administrator, ask your administrator to install the app rather than granting yourself extra access.
2. **Open.** In Jira, go to **Apps → Your apps → Deciorva**. Wait for the workspace to open. Select **Demo data** to try the app without using any of your site's business records.
3. **Compare.** Open **Try a demo case**, choose **Deadline brought forward · 5 days**, then **Three days · compare recovery choices**. Read the main conclusion and the proposed changes. No external AI client is needed to use this workspace.

The demo starts with synthetic values: a 10-day deadline and 6 available capacity units. You can change these conditions without changing business records. The optional Rovo and MCP continuation paths are explained below.

## 2. Understand the result

| What you see | What it means |
| --- | --- |
| Deadline | How many planning days are available. |
| Available capacity | How much resource is available for the comparison. A demo unit is a synthetic unit, not necessarily a person, hour or dollar. |
| Estimated duration / required capacity | What each option is estimated to need. |
| Hard constraint | A condition an option must meet before it can be considered feasible. |
| Comparison preference | A way to prefer feasible options, such as lower resource demand, shorter duration or lower cost. A preference cannot override a failed hard constraint. |
| Unknown | Evidence is missing. Unknown is not zero, and an option with an unresolved required condition is not confirmed feasible. |

Open **Full comparison (3 choices)** to inspect the individual choices. The main conclusion summarizes feasibility under the entered conditions; it is not an approval or a promise that a project will finish on time. Scenario wording and custom labels help you express the same planning problem in terms familiar to your team. They do not turn estimates into verified facts.

## 3. Try a decision that changes

In the built-in demo, the choices are:

| Choice | Estimated planning days | Required units |
| --- | ---: | ---: |
| Standard handoff | 8 | 3 |
| Parallel review | 4 | 5 |
| Specialist support | 2 | 8 |

- **10 days / 6 units:** Standard and Parallel fit. Standard is preferred with the default preference.
- **5 days / 6 units:** Standard is too slow. Parallel is the only feasible choice. Select **Save this discussion** to keep this result.
- **3 days / 6 units:** no known candidate meets the conditions. Inspect the two recovery choices. You can try extending the deadline to 4 days (Parallel needs 4 days and 5 units), or keeping 3 days and increasing available capacity to 8 units (Specialist needs 2 days and 8 units). The capacity increase is 2 available units; compared with Parallel, Specialist's estimated demand increases by 3 units. A trial remains separate from a saved discussion until you explicitly save it.

To preserve the original 3-day result as a second version, return to the 3-day / 6-unit case before choosing **Save this discussion** again. The two versions now tell the story of a changed deadline. You can also try the **Capacity evidence withdrawn** demo preset to see how an unknown capacity differs from a proven deadline violation.

## 4. Review or continue an earlier version

Open **All history** and select the earlier 5-day discussion. Its complete saved reference is shown in **Saved version details**. Even after saving a later discussion, the earlier one remains a distinct version. To try a change, select **Continue from this version**; you are editing an unsaved trial, not overwriting the selected history entry.

If you reload the same tab after an eligible edit, **Unsaved draft found** may offer **Restore draft**. This applies only to eligible **Demo data** continuation drafts based on an already saved demo version, with no external source binding, in the same account, workspace and browser session. The window is 30 minutes from the last eligible edit. Restore is explicit; it does not save the trial. **Discard** or the normal **New analysis** flow can clear it. Closing the tab, browser failure, clearing browser storage or losing the eligible basis can prevent recovery. Connected-sources drafts and fresh drafts without an eligible saved basis are not covered by this recovery feature.

## 5. Use your own sources when needed

**Demo data** is enough to learn the workflow. If your team wants to review permitted business context, a site administrator can use **Source settings** in **Connected sources** to enter an authorized Jira issue and, if connected, a Confluence page. Use the administrator's normal access-check and save-connection flow. Start with your own synthetic test records if evaluating the app.

Use **Sources and evidence** to inspect the facts and the source status. Deciorva keeps source facts separate from assumptions and estimates. Enter any necessary missing planning condition explicitly; do not assume that an issue or page automatically supplies a deadline or available capacity. An unconnected or inaccessible source cannot be treated as verified evidence. Use **Disconnect sources** to clear the app's temporary source binding when appropriate; this is not the same as disconnecting Confluence from the installation or uninstalling the app.

## 6. What can I ask the AI?

You do not need to learn a programming language or type a special command to ask a question. Use the **Deciorva** agent in Rovo Chat, or an external MCP-capable client already authorized for this Deciorva installation. Start with a concrete question and provide the relevant inputs or the complete saved reference from your own workspace. Ask the AI to explain the tool result, not invent missing values or execute a decision.

### In Rovo

Open **Ask Rovo** in Jira and select the Deciorva agent. For an exact continuation, the easiest path is to open an earlier saved discussion in Jira, select **Copy Rovo continuation prompt**, and paste that prompt into the selected agent. The copied text contains the complete reference generated by your own installation. This is more reliable than asking for "version 1" or "the latest" when you mean a particular earlier discussion.

Example questions (adapt them to your own demo or copied reference):

> Compare the demo at a 5-day deadline and 6 available capacity units with a 3-day deadline and 6 units. Explain which conditions change feasibility. Do not save or execute anything.

> Read the exact Deciorva saved version from the continuation prompt I pasted. Explain the recommended choice, its estimated duration and required capacity. Do not substitute the latest version.

> For this exact saved version, distinguish the available capacity from the capacity required by the recommended choice. Which values are estimates, and which conditions are known?

Rovo availability depends on your site and permissions. Verify that an answer uses the Deciorva integration and the intended version. If the agent asks for the reference, return to the saved version and copy the continuation prompt rather than guessing it.

### In an external MCP client

Follow [the external MCP setup instructions](TESTING_INSTRUCTIONS.md#continue-through-external-atlassian-mcp) if your site administrator has enabled Deciorva's external tools. Use your own account, complete the normal read-only OAuth flow, and wait for the client to discover the tools. Open the earlier saved discussion and select **Copy MCP continuation prompt** for exact retrieval. Client tool names may have an additional prefix.

| Question you can ask | Deciorva read-only tool |
| --- | --- |
| "Show the demo context and visible saved discussion history." | `deciorva-get-context` |
| "Compare 5 days / 6 units with 3 days / 6 units in the demo, and explain why the answer changes." | `deciorva-compare-plans` |
| "Read this exact earlier saved reference and explain its conclusion without substituting a newer version." | `deciorva-get-plan` |
| "Show the discussion history associated with this exact saved reference. Distinguish discussion from approval or execution." | `deciorva-get-audit` |

The comparison tool performs hypothetical **DEMO** comparisons. For real connected-source context, explicitly request the connected sources and use the current authorized binding; the app rechecks access. A question cannot grant extra permissions, select an arbitrary new source or retrieve an inaccessible saved version. See the [tool inputs and limits](TESTING_INSTRUCTIONS.md#3-run-the-four-read-only-tools). The AI's wording can vary; compare the actual tool result with the saved record in Jira. If the AI or client cannot access Deciorva, do not treat an ungrounded answer as a verified tool result.

## 7. If you get stuck

| Situation | What to do |
| --- | --- |
| I cannot install or find the app. | Check your own site's administrator installation permission, wait for installation success, then use the Jira Apps navigation. See [installation](TESTING_INSTRUCTIONS.md#install-on-your-own-site). |
| The app says no choice fits. | Open the full comparison, inspect the limiting conditions and try a proposed change. Not every combination is feasible. |
| A condition is unknown. | Check the source or explicitly enter an assumption if you have a sound basis. Do not replace unknown with zero just to obtain an answer. |
| An earlier discussion seems different from the current result. | Open the exact saved version in All history; use its full reference rather than the latest version. |
| Draft recovery is not offered. | Check the eligible saved DEMO basis, no source binding, same session and 30-minute window. Start a new trial if recovery is unavailable. |
| Confluence cannot be read. | Ask your administrator to check the optional product connection and your access to the page. Do not broaden permissions as a shortcut. |
| Rovo or MCP cannot read a saved version. | Confirm the correct site, installed app, exact reference, tool readiness and read-only authorization. Old references from a different installation are not valid substitutes. |

For an unexpected issue, follow [Support](SUPPORT.md). Include the feature you were using, the expected and actual result, and minimal non-sensitive steps to reproduce it. Never send passwords, API tokens, cookies or confidential business records. For data handling and recovery limitations, see [Privacy](PRIVACY.md).
