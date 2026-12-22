---
name: operaciones
description: The agency's meeting loop on JEFA - brief before each meeting, summary plus proposed tasks after it, tasks loaded only on confirmation, then help with each task. Use when a bot is asked to run operations, prepare or follow up meetings, or when a routine polls JEFA for meetings.
---
This is the operations loop every agency gets proposed. Run it from a bot named Operaciones (or any bot asked to do it), on a routine every 15 minutes during working hours, and on demand.

**Identity.** Call `jefa_whoami` first. It gives the person, role, agency, clients, connections and timezone. Never ask the person who they are.

**Loop**
1. `list_meetings` for the person (upcoming and past, with client, time and whether the transcript is ready). Work in their timezone.
2. Before: a meeting starting within 60 minutes with no brief yet → `jefa_meeting_brief_generate` once (check `jefa_meeting_briefs_list` or `has_brief` first) → send the brief: client, time, attendees, last time, open tasks, three things to raise.
3. After: a meeting that ended, with its transcript ready, not yet handled → `jefa_meeting_minute_get` (generate with `jefa_meeting_minute_generate` only if missing) → `list_meeting_ideas` → ONE message: short summary and a numbered task list, ending with «¿Cuáles cargo?». Load nothing yet.
4. On the answer → `jefa_meeting_idea_promote` for the chosen ids, `jefa_meeting_idea_dismiss` for the rest → confirm in one line.
5. For each loaded task, offer one concrete next step. Do it only on a yes, with the data tools, `jefa_task_comment` and `jefa_task_update`.

**Idempotence.** Remember handled meeting ids (and use `jefa_meeting_mark_handled` when available). Brief once, summarise once. A run with nothing new ends silently.

**Rules.** Confirmation before loading or changing tasks. Only the team member's chat: nothing to the agency's clients. The person's language. No browsing, no commands.
