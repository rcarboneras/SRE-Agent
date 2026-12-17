# Entra governance for Azure SRE Agent using Microsoft MCP Server for IT Admins

**MCP overview and documentation:** [Microsoft MCP Server for IT Admins](https://learn.microsoft.com/en-us/graph/mcp-server/overview)

Connect **Microsoft MCP Server for IT Admins** to Azure SRE Agent and install the accompanying **entra-governance-mcp** skill for read-only directory governance and licensing reports.

This repository contains instructions and a skill, **not an MCP server implementation**. Microsoft hosts the server at `https://mcp.svc.cloud.microsoft/admin`; there is no server code, container, or package to deploy. The skill adds 13 reporting workflows using three existing MCP tools. It does not register 13 additional tools.

> **Read-only setup:** enable only the three tools listed below, grant only the read permissions needed, and keep write tools and `request_access` unselected or denied. Skill instructions alone are not an access-control boundary.

## Installation and usage guide

Follow these three parts in order:

1. [Implement Microsoft MCP Server for IT Admins in SRE Agent](#part-1-implement-microsoft-mcp-server-for-it-admins-in-sre-agent): prerequisites, app registration, authentication, connector, and read tools.
2. [Create and add the skill that uses the MCP](#part-2-create-and-add-the-skill-that-uses-the-mcp): skill files, tool bindings, and installation verification.
3. [Useful prompts for the MCP and skill](#part-3-useful-prompts-for-the-mcp-and-skill): copy-ready requests for direct MCP queries and repeatable governance workflows.

## Repository contents

```text
entra-governance-mcp-skill/
|-- README.md                 Installation and verification
|-- SKILL.md                  Skill instructions and metadata
`-- references/
    `-- workflows.md          13 workflow mappings and reporting rules
```

Keep [SKILL.md](./SKILL.md) and [references/workflows.md](./references/workflows.md) together. No restructuring or build step is required.

## Part 1: Implement Microsoft MCP Server for IT Admins in SRE Agent

In this guide, implementation means connecting SRE Agent to Microsoft's hosted MCP server, not deploying a server yourself. Complete this part and verify a real Graph read before adding the skill.

### Prerequisites

| Requirement | Details |
| --- | --- |
| Azure SRE Agent | An existing, running agent in the [SRE Agent portal](https://sre.azure.com). Creating an agent is outside this guide. |
| SRE Agent access | For setup and testing, use **SRE Agent Administrator**, or equivalent approved permissions to manage MCP connectors, author skills, and chat. Azure Owner/Contributor alone does not replace SRE Agent data-plane roles. See [user roles](https://learn.microsoft.com/en-us/azure/sre-agent/user-roles). |
| Microsoft Entra tenant | A work/school tenant in the global commercial cloud. The IT Admins MCP server currently does not support sovereign clouds. |
| App-registration administrator | An account authorized to register applications and grant the selected delegated permissions, such as **Cloud Application Administrator** or **Application Administrator**, subject to tenant policy. |
| Reporting user | A tenant account with the directory roles required by the requested Graph endpoints. App consent does not grant the user additional roles; activate PIM roles where required. |
| Network access | The agent must reach the public HTTPS MCP endpoint and Microsoft Entra sign-in/token endpoints. Review [SRE Agent network requirements](https://learn.microsoft.com/en-us/azure/sre-agent/network-requirements). |
| Licenses | The MCP server has no separate charge, but SRE Agent usage and underlying data licensing still apply. Reading `signInActivity` requires Microsoft Entra ID P1 or P2 and `AuditLog.Read.All`. Other data may have additional requirements. |
| Local files | Download/extract this repository, or clone it with Git after your organization publishes it. Git is not needed to upload the skill through the portal. |

This guide uses a **custom OAuth app registration with a Web redirect URI**, matching the supplied SRE Agent configuration. Do not copy the localhost/public-client configuration for VS Code from the generic MCP quickstart.

### 1.1 Collect the SRE Agent callback URL

1. Open your agent at [sre.azure.com](https://sre.azure.com).
2. Go to **Build + setup > Extensions > Connectors > Add connector**.
3. Choose **MCP Server** (or **Add MCP server**, depending on the portal version).
4. Configure a remote **Streamable-HTTP** connection:

   | Field | Value |
   | --- | --- |
   | Name | `MCP-Server-for-IT-Admins` (or your own unique name) |
   | Server URL | `https://mcp.svc.cloud.microsoft/admin` |
   | Authentication | **OAuth**, using your own/custom OAuth app |

5. Copy the **redirect/callback URL displayed by your SRE Agent configuration**. Keep the setup open, or return to it after registering the app.

The supplied environment used a callback with this shape:

```text
https://<your-agent-host>/static/mcp-oauth-callback.html
```

**Copy the complete value from your own agent. Do not construct it from this example or reuse another customer's host.** The app registration must match it exactly.

Portal labels and OAuth fields can vary. The public [MCP connector tutorial](https://learn.microsoft.com/en-us/azure/sre-agent/mcp-connector) describes the general flow; this guide's custom-app callback configuration was supplied by the repository author. If your portal only offers automatic/dynamic client registration and no custom client ID configuration, stop and check the available connector options: the IT Admins server does **not** support Dynamic Client Registration (DCR).

### 1.2 Register the client application in Microsoft Entra

1. Open [Microsoft Entra admin center](https://entra.microsoft.com) and select the customer's tenant.
2. Go to **App registrations > New registration**.
3. Enter a descriptive name, for example `SRE-Agent-IT-Admins-ReadOnly`.
4. Select **Accounts in this organizational directory only**.
5. Add the callback from step 1 with platform type **Web**, then register the app. You can also add it later under **Authentication > Add a platform > Web**.
6. Record the **Application (client) ID** and **Directory (tenant) ID** for the connector. Do not substitute the Microsoft MCP server's own application ID.
7. For a confidential-client setup that asks for a client secret, create one under **Certificates & secrets > Client secrets**. Enter its **value**, not its secret ID, only in the connector's credential field. Follow your organization's credential-storage and rotation policy; record its expiry securely.

Never save client secrets, access/refresh tokens, or exported authenticated connector configurations in this repository. Do not enable public-client flows or use client-credentials/application-only authentication for this setup: the MCP server supports **delegated access only**, requiring user sign-in.

#### Configure delegated Graph permissions

Under **API permissions > Add a permission > Microsoft Graph > Delegated permissions**, add the required permissions and the scenario permissions approved by your administrator:

| Permission | Purpose |
| --- | --- |
| `MCP.Server.Access` | Required to access Microsoft MCP Server for IT Admins. |
| `User.Read` | Required for sign-in and the signed-in user's profile. |
| `Directory.Read.All` | Broad read baseline for this repository's directory inventory workflows, including users, groups, apps, domains, and subscribed SKUs. Not a least-privilege choice for every individual workflow. |
| `AuditLog.Read.All` | Add for directory audit reports and sign-in activity/inactive-user analysis. Not needed for every inventory report. |
| `offline_access` | Allows refresh-token issuance when requested during OAuth authorization, so the connector can renew access without a new interactive sign-in while the session remains valid. |
| `openid` | OpenID Connect scope for signing users in. |
| `profile` | OpenID Connect scope for reading the signed-in user's basic profile claims. |

These are the seven delegated permissions shown in the working configuration below. The directory and audit permissions are a starting profile for the full workflow catalog, **not a guarantee that every query will be authorized**. Check the exact endpoint's permissions and supported user roles. For a narrower deployment, replace the broad directory permission with the endpoint-specific read permissions your chosen workflows require; see the [Graph permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference). For example, `/subscribedSkus` supports `LicenseAssignment.Read.All` as its least-privileged delegated permission.

![Microsoft Entra app registration showing seven granted Microsoft Graph delegated permissions: AuditLog.Read.All, Directory.Read.All, MCP.Server.Access, offline_access, openid, profile, and User.Read.](./docs/images/delegated-permissions.png)

The screenshot is an example from the supplied environment. Grant consent in your own tenant; its tenant label will differ. Configuring `offline_access` here does not by itself prove a refresh token was issued: the OAuth authorization request must include it. It also does not guarantee uninterrupted access if a session is revoked or policy requires reauthentication.

1. Select **Grant admin consent for your tenant** on the app's **API permissions** page.
2. Confirm the status shows consent granted for permissions requiring administrator consent.
3. If your organization restricts app sign-in, configure the enterprise application's user/group assignments and assign the reporting users.

Grant scenario permissions here, not only on the interactive sign-in consent screen. The MCP client requests the two required MCP scopes; the server uses the additional Graph permissions consented to on this app.

### 1.3 Complete and test the MCP connector

Return to the SRE Agent connector setup and enter the custom OAuth application's client ID and any requested secret. Use OAuth discovery/prepopulated endpoints where available.

If the custom OAuth form requires explicit values:

| Setting | Value |
| --- | --- |
| Client ID | Your app's Application (client) ID |
| Client secret | Secret **value**, only if required by the confidential-client form |
| Authorization URL | `https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/authorize` |
| Token URL | `https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/token` |
| Refresh URL | The same token URL, if the form has a separate field |
| Redirect URI | The exact callback copied from your SRE Agent |
| MCP scopes | The two resource-qualified scopes below |

```text
https://mcp.svc.cloud.microsoft/admin/MCP.Server.Access https://mcp.svc.cloud.microsoft/admin/User.Read
```

Replace `<TENANT_ID>` with your tenant ID. Request `offline_access` as well if the connector requires it for refresh tokens. Scope separators and refresh-token options depend on the form. Do not add scenario permissions such as `Directory.Read.All` to the MCP resource-qualified scope list, and do not use the legacy `/enterprise` or `api://.../.default` scopes.

1. Complete the interactive **Sign in/Authorize** flow using the intended reporting account in the customer's tenant. Allow normal MFA and Conditional Access checks; do not bypass them.
2. Use **Review + test connection** if offered and wait for **Connected**.
3. At **Select tools**, first clear **Select all**. Select only:

   | Tool | Purpose |
   | --- | --- |
   | `microsoft_graph_suggest_queries` | Find supported Graph query patterns |
   | `microsoft_graph_get` | Read Graph data |
   | `microsoft_graph_list_properties` | Discover entity properties |

4. Leave `microsoft_graph_post`, `microsoft_graph_put`, `microsoft_graph_patch`, `microsoft_graph_delete`, and `request_access` unselected. If already exposed, turn them off or set **Deny** through the applicable tool access controls. Do not use a wildcard that enables future tools.
5. Select **Add connector/Save**. Where tool approval policies are shown, choose **Ask** for an initial supervised test, or use your organization's approved policy for these three read tools.

The screenshots show all eight tools enabled with **Allow**. **Do not copy that selection for this read-only skill.** Connector discovery can list eight tools even though only three should be enabled for the agent.

Tool names may be prefixed, for example `MCP-Server-for-IT-Admins_microsoft_graph_get`. Select by connector and actual functionality. Avoid similarly named tools from an old connector.

In a new chat, test the connection before installing the skill:

> Using only the IT Admins MCP connector, read my signed-in profile with Microsoft Graph v1.0 GET /me, selecting id and displayName. Show whether the actual read succeeded. Do not change data or request more permissions.

Confirm a real `microsoft_graph_get` tool call completes and returns data. **Connected status and tool discovery alone do not prove Graph access.** A successful `/me` read only verifies basic access, not all workflow permissions.

## Part 2: Create and add the skill that uses the MCP

The MCP supplies authenticated tools for reading Graph. The skill teaches the agent how to combine those tools into consistent reports, calculations, and recommendations. It reuses the connector from Part 1; it does not create another connection or grant permissions.

### 2.1 Create the skill and add its files and tools

1. Open **Build + setup > Workflows > Agent Canvas**.
2. Select **Create > Skill**.
3. Set the name to `entra-governance-mcp`.
4. Replace the default editor content with the complete contents of [SKILL.md](./SKILL.md), including YAML front matter.
5. In **Files**, create a `references` folder and add `workflows.md` from [references/workflows.md](./references/workflows.md), preserving that relative path. Alternatively, use the skill editor's **Upload folder** capability to import the skill files and preserve their structure. Ensure `SKILL.md` is at the skill root, not inside an extra nested folder.
6. Under **Tools > Choose tools**, select the three read-only tools from the connector created above. Do not select write tools or `request_access`.
7. Confirm the editor contains both skill files and the expected metadata, then select **Create/Save**.

Do not upload only `SKILL.md`: its workflow instructions depend on `references/workflows.md`. Do not upload `.git`, secrets, or the whole repository as a knowledge document; a knowledge upload is not skill installation.

The main agent can use skills without a custom subagent. For a dedicated governance subagent, assign this skill and the same three tools through Agent Canvas, then test in its playground. Actual tool identifiers vary by connection, so tool bindings are selected in the portal rather than hard-coded in this repository's front matter.

See the public [Create a skill tutorial](https://learn.microsoft.com/en-us/azure/sre-agent/create-skill) for the current editor and upload controls.

### 2.2 Verify the installation

Use a **new chat** so the agent can discover the newly saved skill. Explicitly request it on the first test:

> Use the entra-governance-mcp skill to run get_tenant_license_consumption, read-only. Report enabled, consumed, and available units by SKU, the retrieval time, pagination completeness, and permission caveats. Do not change licenses or request access.

Accept the installation only after checking:

- The agent activates the skill and can access its workflow reference.
- A real `microsoft_graph_get` call reads `/subscribedSkus` from Graph v1.0.
- Results come from the connected customer's tenant, not sample data.
- The report includes enabled and consumed units, available units calculated as `max(enabled - consumed, 0)`, and separately flags a negative raw balance.
- Pagination is complete, or the report explicitly says it is incomplete.
- No write tool or `request_access` is invoked.

Then test only the additional scenarios you authorized:

| Prompt | What to verify |
| --- | --- |
| "Run list_tenant_domains using entra-governance-mcp." | Actual domain reads and tenant scope |
| "Run list_applications_without_owners using entra-governance-mcp." | An app is ownerless only after a successful zero-owner check; failed checks are unknown |
| "Run detect_inactive_licensed_users with a 90-day threshold using entra-governance-mcp." | Licensed users only; missing sign-in data stays unknown; licensing/coverage caveats are reported |
| "Run list_recent_directory_audits for the past seven days using entra-governance-mcp." | Requested time window, actual audit reads, pagination and retention caveats |

All 13 workflow labels, Graph approaches, and calculation rules are in [the workflow catalog](./references/workflows.md). These names are reporting commands understood by the skill, not native MCP tool names.

## Part 3: Useful prompts for the MCP and skill

Use the **direct MCP prompts** after Part 1, even if you have not installed the skill. Use the **skill prompts** after Part 2 for the repository's defined reporting procedures.

Replace example values with your own approved targets. Run only queries covered by your consented permissions and directory roles. For all prompts, keep the read-only tool restrictions from Part 1 in place.

### 3.1 Direct MCP prompts

These requests use the native MCP tools, not the skill's workflow labels. For initial testing, run them in a chat before installing the skill.

**Connection check**

> Using only Microsoft MCP Server for IT Admins, read my signed-in profile with Microsoft Graph v1.0 GET /me, selecting id and displayName. Confirm whether the actual read succeeded. Do not change data or request additional access.

**Discover a query before running it**

> Using Microsoft MCP Server for IT Admins, find a supported Graph v1.0 query for counting users in my tenant. Show the proposed query and required headers, but do not execute the data read yet.

**Directory groups**

> Using Microsoft MCP Server for IT Admins, list security groups in my tenant. Return only id, displayName, securityEnabled, and mailEnabled. Use Graph v1.0, follow pagination, and state whether the results are complete. Read-only; do not request additional access.

**Find a user**

> Using Microsoft MCP Server for IT Admins, find the user with exact UPN alex@contoso.com and return only id, displayName, userPrincipalName, and accountEnabled. Report no match or ambiguity explicitly. Read-only; do not request additional access.

**Tenant domains**

> Using Microsoft MCP Server for IT Admins, list my tenant's domains with verification status, default-domain status, and authentication type where available. Use Graph v1.0 and report retrieval time and completeness. Do not change anything.

### 3.2 Skill prompts: all 13 governance workflows

Each prompt explicitly names the skill to help activate it. Workflow names are labels interpreted by the skill, not tools to select in the connector.

| Goal | Copy-ready prompt |
| --- | --- |
| Tenant overview | Use the entra-governance-mcp skill to run get_tenant_directory_summary, read-only. Summarize the organization, verified domains, license SKUs, and user, group, application, and service-principal counts. Include retrieval time and completeness for each section. |
| License consumption | Use the entra-governance-mcp skill to run get_tenant_license_consumption, read-only. Show enabled, consumed, and available units by SKU, the calculation used, and any negative raw balances or non-enabled units. |
| Unused license capacity | Use the entra-governance-mcp skill to run find_unassigned_licenses, read-only. Show positive unused capacity by SKU. Do not present unused capacity as guaranteed cost savings or reclaim any licenses. |
| Licenses by user | Use the entra-governance-mcp skill to run get_assigned_licenses_per_user, read-only. Map SKU IDs to product identifiers, follow pagination, and report assignment counts and completeness. |
| User search | Use the entra-governance-mcp skill to run search_directory_users for the exact UPN alex@contoso.com, read-only. Return only the matching user's basic directory details; report ambiguity rather than choosing an account. |
| One user's license details | Use the entra-governance-mcp skill to run get_user_license_details for alex@contoso.com, read-only. Show assigned products, service plans, and provisioning status. Distinguish assignments from effective provisioning. |
| Inactive licensed users | Use the entra-governance-mcp skill to run detect_inactive_licensed_users with a 90-day threshold, read-only. Separate users with old successful sign-ins from users whose sign-in data is unknown. State the cutoff, data limitations, and completeness. |
| Optimization recommendations | Use the entra-governance-mcp skill to run generate_license_optimization_recommendations, read-only. Separate observations, unknowns, and proposed actions for owner review. Do not reclaim licenses, disable users, or estimate savings without pricing and contract evidence. |
| Group inventory | Use the entra-governance-mcp skill to run list_directory_groups, read-only. Show group names and IDs, classify security and Microsoft 365 groups where possible, and report pagination completeness. |
| Ownerless applications | Use the entra-governance-mcp skill to run list_applications_without_owners, read-only. Report only confirmed zero-owner app registrations as ownerless, and list failed or incomplete owner checks separately as unknown. Respect throttling. |
| Enterprise applications | Use the entra-governance-mcp skill to run list_service_principals, read-only. Show IDs, application IDs, display names, types, and enabled status. Do not confuse service principals with app registrations. |
| Domain inventory | Use the entra-governance-mcp skill to run list_tenant_domains, read-only. Show verified and default status and authentication type where returned. Include retrieval time and completeness. |
| Recent directory audits | Use the entra-governance-mcp skill to run list_recent_directory_audits for the past seven days, read-only. Summarize activity, category, result, and timestamp. Include the queried time window and retention or permission limitations; minimize personal data. |

### 3.3 Combine workflows into a review

> Use the entra-governance-mcp skill for a read-only tenant governance review. Combine get_tenant_directory_summary, find_unassigned_licenses, detect_inactive_licensed_users with a 90-day threshold, and list_applications_without_owners. Present a concise executive summary and an evidence table. Distinguish confirmed findings from unknown or incomplete results, include retrieval times and pagination coverage, and propose actions for human review only. Do not change data, request additional permissions, or claim guaranteed savings.

If a prompt fails, report the actual blocker rather than treating missing data as an empty result. Never broaden permissions automatically to complete a report.

## Troubleshooting

| Symptom | Check or action |
| --- | --- |
| `AADSTS50011` / redirect mismatch | Copy the callback from this SRE Agent and register the exact URI under **Web**. Do not use another agent's callback or localhost. |
| `AADSTS7000218` / secret required | For this Web/confidential-client setup, check the connector's client secret configuration. Use the secret value, not its ID; check expiry. |
| `AADSTS65001` / consent required | Grant admin consent on the correct app registration for `MCP.Server.Access` and the selected scenario permissions. |
| `AADSTS650057` / invalid resource | Check the client ID belongs to your app and its required delegated Graph permissions are configured. |
| Invalid scopes / DCR error | Use `/admin`, the two resource-qualified MCP scopes, and a preregistered custom OAuth client. DCR is unsupported. |
| `401 Unauthorized` | Reauthorize the connector; check tenant, token resource, and credential expiry. Do not substitute an Azure ARM token or managed identity token. |
| Graph `403 Forbidden` | Check app consent, the signed-in user's directory roles/PIM, app assignment, licensing, and the specific endpoint. Report the blocker; do not automatically request elevation. |
| SRE portal `403` before a Graph call | Check the user's SRE Agent data-plane roles; Azure Owner/Contributor alone may not suffice. |
| Connected but no tools in chat | Check the selected tools are saved, available to the main agent/subagent being tested, and within its tool budget. |
| Skill not used / reference missing | Start a new chat, request the skill explicitly, and check its saved name, description, file paths, and tool bindings. |
| Missing sign-in activity | Check Entra ID P1/P2, `AuditLog.Read.All`, supported user roles, and data availability. Missing data does not prove inactivity. |
| `429 Too Many Requests` | Honor `Retry-After`, reduce scope, and report partial results. The MCP server and Graph both impose request limits. |

## Operations, privacy, and updates

- Treat user inventories, sign-in activity, and audit exports as customer data. Follow organizational retention and access policies; do not add them to Git.
- Read-only access can still expose sensitive information. Scope queries and outputs to the task, and review SRE Agent conversation retention.
- Maintain OAuth credentials outside this repository. Rotate secrets before expiry and reauthorize when needed.
- Review connector tool selection after edits or service updates. Do not assume the skill's read-only policy blocks other tools elsewhere in the agent.
- Follow [Microsoft Graph activity logging guidance](https://learn.microsoft.com/en-us/graph/mcp-server/overview#logs) for auditability; enable logging as required by your organization.
- To update the skill, edit it in Agent Canvas, replace both files from your reviewed repository revision, retain the correct connector tool bindings, and repeat the verification steps.
- To remove it, delete the skill and remove the connector if unused. Have an administrator review the client app's credentials, assignments, and consent before deleting a dedicated app; do not remove shared registrations blindly.

The [delegated-permissions screenshot](./docs/images/delegated-permissions.png) is included as a configuration example. Other supplied screenshots are omitted; connection values use placeholders and public documentation.

## Public references

- [Microsoft MCP Server for IT Admins overview](https://learn.microsoft.com/en-us/graph/mcp-server/overview)
- [IT Admins MCP registration, scopes, permissions, and migration](https://learn.microsoft.com/en-us/graph/mcp-server/get-started)
- [Azure SRE Agent MCP connector tutorial](https://learn.microsoft.com/en-us/azure/sre-agent/mcp-connector)
- [Azure SRE Agent MCP transports and authentication](https://learn.microsoft.com/en-us/azure/sre-agent/mcp-connectors)
- [Create and manage an SRE Agent skill](https://learn.microsoft.com/en-us/azure/sre-agent/create-skill)
- [Microsoft Graph delegated permission reference](https://learn.microsoft.com/en-us/graph/permissions-reference)
- [List users and sign-in activity requirements](https://learn.microsoft.com/en-us/graph/api/user-list?view=graph-rest-1.0)
- [List subscribed SKUs and supported roles](https://learn.microsoft.com/en-us/graph/api/subscribedsku-list?view=graph-rest-1.0)

This repository is installation guidance, not an official Microsoft product distribution. Review your organization's redistribution and licensing requirements before publishing it.
