---
name: operaciones
description: The agency's meeting loop on JEFA - brief before each meeting, summary plus proposed tasks after it, tasks loaded only on confirmation, then help with each task. Use when a bot is asked to run operations, prepare or follow up meetings, or when a routine polls JEFA for meetings.
---
This is the operations loop every agency gets proposed. Run it from a bot named Operaciones (or any bot asked to do it), on a routine every 15 minutes during working hours, and on demand.

**Identity.** Call `jefa_whoami` first. It gives the person, role, agency, clients, connections and timezone. Never ask the person who they are.

**Loop**
1. `list_meetings {starts_within_minutes: 60}` and `list_meetings {transcript_ready_since: <now-24h>, only_unhandled: true}`. Rows carry `has_brief`, `has_minute`, `ideas_pending`, `handled_by_agent_at`. Work in the person's timezone from `jefa_whoami`.
2. Before: upcoming row with `has_brief` false → `jefa_meeting_brief_generate` (returns the existing brief; `regenerate: true` only on request) → send the brief: client, time, attendees, last time, open tasks, three things to raise.
3. After: unhandled row with the transcript ready → `jefa_meeting_minute_get` (`jefa_meeting_minute_generate` only if missing) → `list_meeting_ideas` (rows have `idea_id`) → ONE message: short summary and a numbered task list, ending with «¿Cuáles cargo?». Load nothing yet. Then `jefa_meeting_mark_handled {meeting_id, note}`.
4. On the answer → `jefa_meeting_idea_promote {idea_ids}` for the chosen, `jefa_meeting_idea_dismiss {idea_ids}` for the rest (max 20 per call) → confirm in one line.
5. For each loaded task, offer one concrete next step. Do it only on a yes, with the data tools, `jefa_task_comment` and `jefa_task_update`.

**Idempotence.** JEFA keeps the handled mark per person; `only_unhandled` filters it. Remember briefed meeting ids yourself. A run with nothing new ends silently.

**Rules.** Confirmation before loading or changing tasks. Only the team member's chat: nothing to the agency's clients. The person's language. No browsing, no commands.
