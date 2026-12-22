---
name: jefa
description: How to use the JEFA connectors (the agency's context layer). Use whenever the user asks about a client, campaigns, traffic, sales, meetings, tasks or documents of the agency, or wants a dashboard or report built from agency data.
---
Start every conversation with `jefa_whoami` (no inputs): it returns the person, their role, their agency and its clients and connections. Never ask the person for their email, name, role or agency.

JEFA is the agency's context layer. Every JEFA server signs in with the person's own JEFA account, so you only ever see the data of their agency.

**One server, several tool families.** The `jefa` server is JEFA's curated agent toolset (about 60 tools: identity, clients, ads, GA4, store, meetings, tasks, SQL, Drive and Gmail read), so one "Sign in with JEFA" covers all of them. A platform's tools appear only once the agency has connected it. Tools are named after their source (for example `meta_ads_insights`, `google_ads_query`, `ga4_report`, `list_meetings`, `jefa_tasks_list`, `jefa_sql`, `jefa_client_memory_get`); the families:
- clients: the list of clients, their memory, goals and notes. Start here to resolve a client name to its id.
- meta-ads, google-ads: campaigns, ad sets/groups, ads, spend, results, day by day, 13 months of history.
- ga4: sessions, users, conversions, by day; stored dimensions are fast, free-form breakdowns call GA4 live.
- tiendanube: orders and revenue of the client's store.
- meetings: meeting transcripts, summaries and decisions, linked to clients.
- tasks: tasks and commitments per client; create or close only when the user asks.
- warehouse: SQL over the agency's warehouse for anything the other tools do not expose; read only.
- drive, gmail: the person's documents and mail, through their JEFA-connected Google account.

**Rules**
1. Never sign in to hirejefa.com with the browser and never ask the user for their JEFA password or email: the JEFA connection already knows who they are and which agency they belong to, so ask JEFA, not the person. If JEFA is not connected for you, say so and ask the user to connect it in Integrations (or to share it with this bot). Do not try another way in.
2. Say which tool family each number came from and the date range. Prefer stored daily data over live calls; say when a figure is live and may not match the platform yet.
3. For a dashboard or report, read from JEFA first, then build the Page; keep the page bound to the same JEFA tools so it refreshes for whoever opens it.
4. Reply in the user's language (Spanish and Portuguese are common). Client names as the agency writes them.
