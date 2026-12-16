# Legacy MCP Server for Enterprise workflow mappings

All commands below are **skill workflow labels**, not native tools in the new IT Admins MCP. The three read-only native tools are `microsoft_graph_suggest_queries`, `microsoft_graph_get`, and `microsoft_graph_list_properties`. Check Graph permissions and role requirements for each call. Use v1.0 and pagination. URLs below are *relative Graph paths*, not URLs to send to the MCP server directly. Validate actual endpoint and request format with suggest_queries as needed.

| Legacy workflow | Graph read approach | Required processing / result |
|---|---|---|
| `get_tenant_directory_summary` | `/organization`, `/domains`, `/subscribedSkus`, `/users/$count`, `/groups/$count`, `/applications`, `/servicePrincipals` | Organization, verified domains, SKUs, counts; paginate applications and service principals and count unique IDs. Mark unavailable subsections. |
| `get_tenant_license_consumption` | `/subscribedSkus` | Per SKU: enabled prepaid units, consumed units, available = enabled minus consumed; report warning/locked/suspended separately if returned. |
| `find_unassigned_licenses` | `/subscribedSkus` | Compute positive enabled minus consumed by SKU; this is unused capacity, not necessarily unassigned purchased cost or a reclaim recommendation. |
| `get_assigned_licenses_per_user` | `/users?$select=id,displayName,userPrincipalName,assignedLicenses` | List users and SKU IDs; map skuId to skuPartNumber from `/subscribedSkus`. Paginate; avoid returning sensitive identities beyond requested scope. |
| `search_directory_users` | `/users?$select=id,displayName,userPrincipalName,accountEnabled` with supported `$filter=startswith(displayName,'...')` or `startswith(userPrincipalName,'...')` | Escape OData quotes; match exact UPN where provided; disambiguate multiple matches. |
| `get_user_license_details` | `/users/{id}/licenseDetails`, optionally `/users/{id}?$select=displayName,userPrincipalName,assignedLicenses` | Per-user SKU, service plans, provisioning status; handle no access or absent data. URL-encode identifier. |
| `detect_inactive_licensed_users` | `/users?$select=id,displayName,userPrincipalName,assignedLicenses,signInActivity` | Only licensed users; compare `lastSuccessfulSignInDateTime` where available to cutoff (default 90 days). Older/absent timestamps are unknown, not proven unused. Consider interactive/noninteractive semantics, data availability and account state. |
| `generate_license_optimization_recommendations` | `/subscribedSkus`, `/users?$select=id,displayName,userPrincipalName,assignedLicenses,signInActivity`, optional `/users/{id}/licenseDetails` | Classify unused SKU capacity, possible inactive licensed accounts, and duplicate/overlapping assignments only when proven. Recommendations require owner review; do not claim financial savings without pricing and contract evidence. |
| `list_directory_groups` | `/groups?$select=id,displayName,groupTypes,securityEnabled,mailEnabled` | Paginated group inventory, optional type classification and counts. |
| `list_applications_without_owners` | `/applications?$select=id,appId,displayName`, then `/applications/{id}/owners` for each app | Report zero-owner registrations only after successful owner checks; handle partial owner lookup failures as unknown, not ownerless. Avoid confusing applications with service principals. |
| `list_service_principals` | `/servicePrincipals?$select=id,appId,displayName,servicePrincipalType,accountEnabled` | Paginated enterprise application inventory. |
| `list_tenant_domains` | `/domains` | Domain name, isVerified, isDefault, authenticationType if returned. |
| `list_recent_directory_audits` | `/auditLogs/directoryAudits?$filter=activityDateTime ge ...` | Default past 7 days if unspecified; sort newest first if supported, paginate, report timestamp, activity, category, result and initiator where permitted. Avoid exposing unnecessary PII. |

## Reliability notes
- `/users/$count` and `/groups/$count` may need `ConsistencyLevel: eventual` and permissions; if unavailable, paginate and count only if complete.
- The exact `$filter`, `$select`, and `signInActivity` behavior varies by resource and permission; use `microsoft_graph_suggest_queries` or official Graph reference when uncertain. Do not assume nested `signInActivity` filters work.
- For large tenants, repeated per-application owner requests can be expensive and throttled; respect 429 Retry-After and report partial completion. Do not call 1000 owners endpoints without considering limits.
- `licenseDetails` and `assignedLicenses` answer different questions; don't conflate assignment with effective service plan provisioning.
- Never perform mutations, automatic license reclamation, account disabling, or permission elevation.

## Suggested prompts
- "Run get_tenant_directory_summary and show counts with completeness notes."
- "Run find_unassigned_licenses, showing enabled, consumed, and available per SKU."
- "Run detect_inactive_licensed_users with a 90-day threshold, separating unknown sign-in data."
- "Run list_applications_without_owners, and show only confirmed zero-owner registrations."
- "Run list_recent_directory_audits for the past seven days, read-only."

## References
- https://learn.microsoft.com/en-us/graph/mcp-server/overview
- https://learn.microsoft.com/en-us/graph/mcp-server/get-started
- https://learn.microsoft.com/en-us/graph/api/overview?view=graph-rest-1.0
- https://learn.microsoft.com/en-us/azure/sre-agent/create-skill
