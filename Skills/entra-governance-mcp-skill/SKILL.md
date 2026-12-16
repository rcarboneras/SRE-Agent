---
name: entra-governance-mcp
description: reproduce legacy microsoft mcp server for enterprise tenant inventory, licensing, user search, inactive account, application ownership, domain, group and audit reporting workflows through the microsoft mcp server for it admins connector in azure sre agent. use for directory governance, license optimization, and read-only microsoft entra tenant assessments.
---
# Entra governance through IT Admins MCP

## Objective
Recreate the 13 legacy scenario-specific read-only tools as repeatable procedures using the connected **Microsoft MCP Server for IT Admins**. These are *skill workflows*, not newly registered MCP tools. Keep the existing MCP connector enabled and select `microsoft_graph_suggest_queries`, `microsoft_graph_get`, and `microsoft_graph_list_properties` for this skill.

## Execution contract
1. Identify the requested legacy workflow in `references/workflows.md`; infer the closest workflow from natural language. Ask for a target user or time window only if essential and not given; default inactivity threshold to 90 days and report the choice.
2. Use **the existing IT Admins MCP connector**, not the old `/enterprise` endpoint. Start with `microsoft_graph_suggest_queries` when uncertain about supported v1.0 paths, query syntax, permissions, or returned properties. Use `microsoft_graph_list_properties` when field selection is unclear. Invoke `microsoft_graph_get` for all actual data retrieval.
3. Use Microsoft Graph v1.0 only. Scope queries to the signed-in tenant; never assume another tenant, impersonate a user, or invent a Graph response. Use `$select` to minimize data, OData filters where supported, and necessary headers (e.g. `ConsistencyLevel: eventual` for advanced queries). Follow `@odata.nextLink` until the relevant result set is complete or explicitly report incomplete pagination.
4. Treat `403` as missing delegated Graph permissions, signed-in user's directory role, or consent. Treat `401` as connection/authentication failure. Do not silently substitute the Azure ARM token. Do not claim success from MCP tool discovery alone.
5. Read-only policy: do not invoke `microsoft_graph_post`, `microsoft_graph_put`, `microsoft_graph_patch`, or `microsoft_graph_delete`. Do not call `request_access` to expand permissions without explicit approval. Never assign/reclaim licenses, disable accounts, change app owners, or alter roles based on a recommendation.
6. For numerical results, derive only from returned values, name the denominator and timestamp, distinguish enabled/consumed/available units, avoid double-counting users or SKUs, and state incomplete/unknown fields. For sign-in inactivity, distinguish no sign-in data from confirmed inactivity; account for retention, licensing and signInActivity availability.
7. Report a concise table or summary with: scope and as-of time, result, calculation/selection method, completeness, and any permissions/coverage caveat. For recommendations, separate observations from proposed actions; provide no guaranteed savings without unit price and contract information.
8. If connector tool names differ in the UI, map by actual read-only functionality and test a single read operation first. If the required tool is unavailable, state the blocker rather than pretend it ran.

## Workflow catalog
Read `references/workflows.md` for the exact mapping of all 13 legacy names, recommended endpoints, computation rules, permissions considerations, and example prompts. Use the named workflow as a reporting command when the user mentions it, even though it is not an actual MCP tool.

## Example
User: "Run get_tenant_license_consumption for my tenant."
Actions: call `microsoft_graph_get` for `/subscribedSkus`, follow pagination, and report each SKU's `skuPartNumber`, `prepaidUnits.enabled`, `consumedUnits`, and computed `max(enabled - consumed, 0)` (flag negative raw balances separately). Never imply that an available license is a reclaimable cost saving.
Output: table by SKU plus scope, retrieval timestamp, formula, and caveats.
