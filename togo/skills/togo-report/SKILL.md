---
name: togo-report
description: Use when the user asks for a report from their Togo analytics — a weekly report, how the product did, a summary of metrics, a write-up of usage — for an app that sends events to Togo.
---

# Reporting from Togo

1. **Establish the project and the period.** Pick the project as you would to answer a question:
   the write key in this codebase, or ask. Default the period to the last complete week in the
   project's reporting time zone, from `get_project`.
2. **Gather.** `get_metric` for the platform metrics the project has mapped; `query_trend` for its
   top events from `list_events`, this period against the previous one; `query_funnel` when the
   user names steps or the registry has an obvious signup-to-activation pair; `query_cohorts` when
   the user asks how one group's behaviour differs from the rest's (people who did something
   against people who did not), reported with its intervals and its observational line;
   `query_retention` when the user asks whether people come back after an event, with any
   `incomplete` cohort reported as not known yet, never as zero; `query_paths` when the user asks
   what people did after an event, its groups named for what their events mean. Each of these calls takes the
   report's question for that number as `question` and, as `context`, why it is measured that way —
   "this week against last, to see whether Tuesday's release moved signups" — so a colleague who
   opens its link reads what it is for.
3. **Write it as Markdown:** a three-line summary, then a table per section, and under every number
   the project, the date range, `analyticsDataThrough` and its answer link when the tool returned
   one (`answer.url`) — a number with no `answer` on its result has no link, and you never make one
   up. When a question is refused
   (`range_too_long`, `query_too_large`, `lake_read_failed`), the report shows the gap and the narrower question —
   never a silent omission, and never a number the tools did not return.
4. **Save it where the user says** — a file in this repository, or the chat. Never send it to
   anyone or anywhere else: no email, no message, no other service. A link back into Togo is not
   sending it anywhere and is plainly allowed — the report cites its answers by their links, and
   whoever opens one signs in to Togo first.
