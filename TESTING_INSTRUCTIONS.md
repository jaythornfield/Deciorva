# Deciorva — Installation and Judge Testing Instructions

**Tested release:** production 2.1.0  
**Independent acceptance completed:** 2 December 2026

A separate account, with no Deciorva developer-contributor role, installed the production app on its own Atlassian site through the Sharing link. First-run initialization, the scenario below, saved-version retrieval in Jira, the Deciorva Rovo agent, and all four external MCP reads passed. These results cover that tested installation and workflow; client availability and permissions on your site still apply.

## Install on your own site

[Install Deciorva through the official Forge Sharing link](https://developer.atlassian.com/console/install/ad2f191b-2c9e-4ed7-88f8-9e6ba5a22864?signature=AYABeIohrGIptBLazFPfOPWa%2FKwAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBxLjCBWGB2ykUWizNSNTieQAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDPqh17N8pVVKuIWQfwIBEIA7cxEUxBx5vlozOONrNysc4rPyxs%2BL9YMOfyg5TZQQnYjy6JiEL9%2BNGkToXwThanochqyS6PRmqfvTVzsAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgHQDnGKU8pfwDude%2FNo8a1%2FAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMf5TAfSPU4gVIuTc8AgEQgDt8O3XdpMXJIGLn%2BN5xnGx3Ba1ZjbBhX4cRj5XGFZOU2IlJ%2BCR24Nyjmf2vE9y0YSk%2B4n4g06UhzygILwAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAUDEf%2B6ckd0sO%2F87TB9Xv84AAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAzr4Zb0Jp0d7gdQHZUCARCAO5T6mZk0WhzIum06heY8CvFuALBREC1Olra9GmwyS2wKnDQinmTKKnI13zP6STLYZ%2BD%2FjBTi4LzDJgLqAgAAAAAMAAAQAAAAAAAAAAAAAAAAAEf7wJtJ2mt7oP0Cu36nKd7%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADKUoDkFapNLaUA6VcXTCDckv%2BfVKjSA8Pt3mQQXkT9%2FwVmaQmWOq1eBKfllaNwe06nUW%2F%2BMvaiRkVlcHdTdqILKsGo%3D&product=jira&product=confluence)

1. Sign in with an account authorized to install apps on your Atlassian Cloud test site. The verified installation used a site with **both Jira and Confluence**.
2. Open the link, select your site, include **Jira and Confluence**, and choose **Install**. Confirm **Installation successful** for both products.
3. Open **Deciorva** from Jira's installed apps. In the tested Chinese-language Jira navigation, the path was **应用 → 您的应用 → Deciorva** (Apps → Your apps → Deciorva). Navigation wording can vary by language; the Deciorva controls below were displayed in English.
4. A fresh installation opens the **Demo case** with **10 planning days**, **6 synthetic resource units**, and no saved discussion history. The selected default is **Standard handoff**.

You do not need the author's development account, developer-contributor access, Forge CLI, or a private API token. Use your own site and account. Rovo access and an OAuth-capable external MCP client are needed only for the corresponding continuation checks.

The contest app reads permitted Jira/Confluence business context and can save its own decision versions. It does not write business changes to Jira or Confluence. The default Demo uses synthetic inputs and does not require you to enter confidential site records.

## Review a decision as conditions change

The built-in example compares:

| Option | Estimated duration | Resource demand |
| --- | ---: | ---: |
| Standard handoff | 8 planning days | 3 synthetic units |
| Parallel review | 4 planning days | 5 synthetic units |
| Specialist support | 2 planning days | 8 synthetic units |

1. **Start at 10 days / 6 units.** Standard and Parallel are feasible. The default preference selects Standard after satisfying hard constraints.
2. Select **02 Deadline brought forward · 5 days**. Standard now misses the deadline; Parallel is the only feasible option. Inspect the explanation of the changed deadline. Choose **Save this discussion** and retain its complete saved reference. This is the earlier version you will retrieve.
3. Select **03 Three days · compare recovery choices**. At 3 days / 6 units, none of the three options is feasible. Review the two bounded recovery choices below, then choose **Save this discussion** again to create a later version.
4. Refresh the page and select the **earlier, 5-day version** in history. In the fresh-install test it was labeled **Demo · version 1**. Confirm 5 days / 6 units and Parallel, even though a later 3-day version exists. If your installation already has history, use the actual reference saved in step 2 rather than assuming its number is 1.
5. With that earlier version selected, use **Copy Rovo continuation prompt** or **Copy MCP continuation prompt**. **Technical details** can be used to inspect the complete saved reference and fingerprint.

**Use the complete reference generated in your own installation.** A reference from the author's site is not your test record. Asking for “the latest version” does not test retrieval of the earlier saved version.

### Recovery choices and their costs

| Adjustment from 3 days / 6 available units | Recovered option | Estimated work |
| --- | --- | --- |
| Add 1 planning day: deadline 3 → 4 | Parallel review | 4 days; demand remains 5 units |
| Add 2 available units: capacity 6 → 8 | Specialist support | 2 days; demand is 8 units |

Adding **2 available capacity units** is different from the change in strategy demand. Relative to Parallel, Specialist changes estimated demand **5 → 8** (3 more units) and duration **4 → 2** days.

These are conditional planning suggestions within declared bounds, not actions performed in Jira. Days, resource units and other scenario values are synthetic estimates, not staff counts, money or measured customer outcomes.

### Optional: distinguish unknown evidence from a known violation

After preserving your two saved versions, use the **Capacity evidence withdrawn** preset without saving over the exercise. This preset uses a **5-day deadline** and unknown capacity. Standard still has a proven deadline violation; Parallel and Specialist cannot be confirmed feasible while their capacity condition is unknown. An unknown input is not treated as zero.

You can also click **Withdraw capacity basis** manually at 3 days, as shown in the demo video.

Return to the earlier saved 5-day version before using its continuation prompts. A new unsaved what-if analysis is separate from that saved version.

## Continue the same version in Rovo

1. Open Rovo Chat from your Jira site and select the **Deciorva** agent. The tested Jira launcher was labeled **询问 Rovo** (“Ask Rovo”).
2. Paste the **Copy Rovo continuation prompt** text from the earlier saved version, or explicitly ask the Deciorva agent to read that complete reference.
3. Confirm that the answer corresponds to your saved 5-day / 6-unit version, with **Parallel review**, estimated **4 days** and **5 units**.
4. For a precise check, inspect **Debug response → Deciorva getPlan** where that interface is available. Compare the tool Input and Output with the UI: complete reference, fingerprint, saved revision, saved time and scenario contents.

Select the actual Deciorva integration; a generic assistant is not a substitute. Do not request approval or business execution.

## Continue through external Atlassian MCP

### 1. Enable the app's external tools

An administrator must enable external tools for the app installation. In Atlassian Administration, find the target site's **connected apps**, select **Deciorva**, and open its app details.

The verified controls were:

**TOOLS → Expose tools to MCP-compatible apps → Enable tools → Enable**

Confirm **Enabled**. If it is already enabled, continue; there is no need to toggle it or reinstall. This release exposes the four Deciorva read-only tools listed below.

### 2. Connect and authorize your client

Use this **Deciorva-specific endpoint**:

    https://mcp.atlassian.com/forge/ad2f191b-2c9e-4ed7-88f8-9e6ba5a22864

The independent test used **Codex CLI 0.172.0** with the following explicitly requested OAuth scopes. This is a verified client configuration example; other clients may present configuration differently.

    [mcp_servers.deciorva]
    url = "https://mcp.atlassian.com/forge/ad2f191b-2c9e-4ed7-88f8-9e6ba5a22864"
    scopes = ["read:jira-work", "read:page:confluence", "read:space:confluence", "read:me", "read:account", "offline_access"]

The example uses **deciorva** as a local server name. Add the server entry using your client's supported configuration mechanism, then start its normal OAuth login for that server. Do not replace unrelated client settings or credentials. For the tested Codex CLI, the login command is:

    codex mcp login deciorva

The three product scopes are business reads. The two identity scopes and offline_access support identity/session handling; they do not authorize Jira/Confluence business writes. This six-scope combination was verified together, without testing each scope's individual necessity.

On the official consent page, confirm your account and **your own site**. The tested page said **Codex is requesting access to Deciorva** and displayed **Read and Search**. The client request must match the limited scope set; the page's broad labels alone are not a full scope listing. If your client instead requests business **Write**, cancel and correct its supported scope configuration before continuing.

After consent, the successful test returned **Authentication complete. You may close this window.** The client reported login success and discovered four tools. OAuth/session details may differ in other supported clients; use their normal flow for this same endpoint.

### 3. Run the four read-only tools

Use the names and schema discovered by your client; it may add a prefix. The actual Deciorva tool names in the independent test were:

| Tool | Input | Expected result |
| --- | --- | --- |
| deciorva-get-context | {"mode":"DEMO"} | Your installation's context and visible history. The default unsaved example does not have to equal your selected saved version. |
| deciorva-compare-plans | {"mode":"DEMO","aDeadline":5,"aCapacity":6,"bDeadline":3,"bCapacity":6} | At 5/6, Parallel is the only feasible option; at 3/6, all three are infeasible. This is an unsaved hypothetical comparison. |
| deciorva-get-plan | {"planId":"<YOUR_COMPLETE_EARLIER_SAVED_REFERENCE>"} | The precise earlier version, including 5/6 and Parallel. Replace the placeholder with your own full reference. |
| deciorva-get-audit | {"planId":"<YOUR_COMPLETE_EARLIER_SAVED_REFERENCE>"} | Discussion history associated with that same version; not a business-execution audit. |

For the last two tools, use the same complete reference copied from your earlier saved version. Compare its reference, fingerprint, revision, saved time and content with Jira and Rovo. Tool discovery alone is not a successful read.

## Expected boundaries and troubleshooting

- This exercise saves Deciorva discussion versions only. It does not approve or execute business changes.
- Synthetic estimates remain estimates. Rovo/MCP readability does not turn them into verified organizational facts.
- The verified installation used an administrator account independent of the app's developers. Ordinary non-administrator access was not separately tested.
- Rovo and external MCP availability depend on your site's services, permissions and client configuration.
- If the OAuth site list is empty, check that Deciorva is installed on that site and its external tools are Enabled. If consent fails, inspect the requested scopes through your client's supported mechanism; do not accept business Write as a workaround.
- If the workspace remains unavailable or a tool cannot read your reference, preserve the non-sensitive message and contact support. Do not repeatedly reinstall, use another site's saved record, or send tokens.

[Support](SUPPORT.md) · [Privacy policy](PRIVACY.md)
