---
name: jefa
description: How to use the JEFA connectors (the agency's context layer). Use whenever the user asks about a client, campaigns, traffic, sales, meetings, tasks or documents of the agency, or wants a dashboard or report built from agency data.
---
JEFA is the agency's context layer. Every JEFA server signs in with the person's own JEFA account, so you only ever see the data of their agency.

**Which server answers what**
- `jefa` (todo): everything in one place; use it when the question spans several sources or you are unsure.
- `jefa-clients`: the list of clients, their memory, goals and notes. Start here to resolve a client name to its id.
- `jefa-meta-ads`, `jefa-google-ads`: campaigns, ad sets/groups, ads, spend, results, day by day, 13 months of history.
- `jefa-ga4`: sessions, users, conversions, by day; stored dimensions are fast, free-form breakdowns call GA4 live.
- `jefa-tiendanube`: orders and revenue of the client's store.
- `jefa-meetings`: meeting transcripts, summaries and decisions, linked to clients.
- `jefa-tasks`: tasks and commitments per client; create or close only when the user asks.
- `jefa-warehouse`: SQL over the agency's warehouse for anything the other servers do not expose; read only.
- `jefa-drive`, `jefa-gmail`: the person's documents and mail, through their JEFA-connected Google account.

**Rules**
1. Never sign in to hirejefa.com with the browser and never ask the user for their JEFA password. If a JEFA server is not connected for you, say so and ask the user to connect it in Integrations (or to share it with this bot). Do not try another way in.
2. Say which server each number came from and the date range. Prefer stored daily data over live calls; say when a figure is live and may not match the platform yet.
3. For a dashboard or report, read from JEFA first, then build the Page; keep the page bound to the same JEFA tools so it refreshes for whoever opens it.
4. Reply in the user's language (Spanish and Portuguese are common). Client names as the agency writes them.
