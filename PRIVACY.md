# Deciorva — Privacy Policy

**Production 2.2.0** · Build `judge-a15dc9215375cfad`  
**Developer:** Jason Lin  
**Privacy contact:** jl8940548@gmail.com  
**Service:** Deciorva, an Atlassian Forge application for decision review

## 1. Scope

This notice describes how the Deciorva contest edition handles information when an Atlassian site administrator installs the app and authorized users review decisions through supported interfaces. It covers Deciorva's application functionality; Atlassian's account, service, platform, and infrastructure processing is also governed by the relevant Atlassian notices and agreements. An organization using an external MCP client should review that client's own information-handling practices.

## 2. Information involved

Depending on the features used, the chosen source material, and granted permissions, Deciorva may access, process, or store:

- **Selected Atlassian context:** references and information requested as the current Atlassian user through read-only GET operations from Jira issues or Confluence pages, such as identifiers, titles, summaries, and other source information surfaced for review.
- **Decision inputs and outputs:** a stated delivery goal, proposed options, estimated duration and resource requirements, declared constraints, user-entered notes, comparison results, adjustments, and decision/version summaries.
- **Attribution and access information:** account- or installation-linked identifiers and limited metadata necessary for permissions, continuity, source association, and the app's personal-data reporting and erasure procedures.
- **Technical and lifecycle records:** version identifiers, timestamps, bounded request or processing state, and records used to coordinate reporting, update, or erasure work.
- **Temporary browser state:** the browser uses tab-scoped `sessionStorage` for in-flight save state and eligible unsaved edits, separately from saved versions in Forge.

Jira/Confluence content and user-entered notes **may contain personal information about people other than the person using the app**. Users should avoid adding unnecessary personal or sensitive information, especially in free-text fields. Synthetic demo values are estimates, not verified facts extracted from Atlassian sources.

## 3. Purposes

Deciorva processes this information to:

- Compare stated delivery strategies under declared constraints and explain changed outcomes.
- Save and retrieve an identified decision version for an authorized review workflow.
- Display supporting source references and preserve the distinction between facts, assumptions, estimates, and unknowns.
- Enforce installation and access boundaries and operate limited data-lifecycle procedures.
- Investigate support, security, or privacy issues when information is voluntarily supplied to the developer by email.

The contest edition does **not** automatically authorize actions, write business changes to Jira or Confluence, or treat a what-if result as approval to execute a real-world change. Its declared Forge scopes are `read:jira-work`, `read:page:confluence`, `read:space:confluence`, `storage:app`, and `report:personal-data`. These permit scoped source reading, app storage, and personal-data reporting; they do not grant Jira or Confluence business-record update permissions.

## 4. Who can access information

Application access is subject to Atlassian authentication, relevant product permissions, the app's own authorization checks, and the availability of supported Jira, Rovo, and external MCP interfaces. A saved decision in one installation is **not automatically shared** with unrelated installations or users.

The external MCP client's Atlassian OAuth consent is separate from the five installed Forge permissions. The app exposes four read-only tools where an administrator enables them. Information requested through a connected Rovo or external MCP client may be exposed to that authorized client's processing environment. The organization and client operator are responsible for evaluating the client's configuration and its applicable terms. Deciorva does not claim to control all downstream client copies, model-provider records, or user exports.

## 5. Hosting and security

Deciorva uses the Atlassian Forge platform for its app-hosted functionality and stored decision state. Forge-hosted storage provides platform-level encryption and data partitioning by installation; hosted storage follows the applicable host Atlassian app data-residency location. The app remains responsible for correct authorization and tenant-safe usage. The production manifest declares no external egress or remotes. This is not a promise that external MCP clients or other Atlassian services process data in the same region.

These controls reduce exposure but do not guarantee that all conceivable security failures or content-level privacy risks have been eliminated. Do not submit passwords, API tokens, or unnecessary sensitive personal data in decision notes or support reports.

## 6. Storage, retention, and deletion

Saved decision and configuration records may persist while the application remains installed, subject to app functionality and authorized updates or erasure operations. Draft recovery is limited to eligible Demo data continuation drafts based on an already saved demo version, with no external source binding. It requires the same Atlassian account and workspace, the same browser session and an explicit **Restore draft** choice. Connected-sources drafts and fresh drafts without an eligible saved basis are not covered by this recovery feature. The draft expires 30 minutes from the last eligible edit. Discarding or saving the draft clears the temporary entry. Recovery can be unavailable after closing the tab, a browser failure, clearing browser data or losing the eligible basis. Saved application data has its own lifecycle. There is no claim here that every saved version or every possible item of personal information is automatically removed after a fixed, app-defined number of days.

For **Forge-hosted storage**, Atlassian documents a **28-day retention period after app uninstallation**, with a possible consent-based recovery request within **21 days**; data is not automatically restored merely because the app is reinstalled. Uninstallation is therefore **not** a promise of immediate deletion of all underlying platform-held copies or backups. Atlassian's lifecycle policies also apply to deleted data and backups.

The application provides an in-app self-service path for an authenticated user to initiate erasure of **their own account-associated Deciorva discussion data** within the records the app can reliably identify. It does not delete Jira or Confluence business records, another person's records, or copies retained by external clients. The production release also includes scheduled processing for certain account-linked personal-data reports and pending erasure requests. **Scope limitation:** it does not provide a proven site-wide or cross-installation search for every instance of personal information, and it does not automatically identify all third-party personal information embedded in arbitrary source text. Handling of legacy installations, downstream MCP copies, and data that cannot be reliably attributed may require manual investigation or platform support. The scheduled paths are declared in the production app. An independent Sharing installation did not verify their full operating coverage.

Official hosting references: [Forge storage](https://developer.atlassian.com/platform/forge/storage-reference/) and [hosted storage data lifecycle](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/).

## 7. Privacy questions and requests

For questions or requests to access, correct, or erase personal information within Deciorva's available scope, email **jl8940548@gmail.com** with the subject **“Deciorva privacy request.”** Describe the relevant Atlassian site and request without including credentials or unrelated confidential material. We may need to confirm identity, authorization, or an organization's applicable process before responding to an account-linked request.

If a request concerns another Atlassian service, an external MCP client, or information retained under Atlassian's platform policies, we may need to direct the requester to the relevant provider or administrator. The availability of a particular right, remedy, or response procedure depends on applicable law and the relevant platform's capabilities. This policy does not claim universal GDPR, CCPA, or Marketplace compliance merely because a reporting function exists.

## 8. Changes to this notice

We may update this notice as the application, distribution settings, or verified data-handling behavior changes. Changes will appear in the repository revision history. Material changes should be reflected in this document and in the relevant Atlassian distribution disclosures.
