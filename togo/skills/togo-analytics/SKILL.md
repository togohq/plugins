---
name: togo-analytics
description: 'Use when the user asks a product-analytics question about an app that sends events to Togo — how many, how often, which events, funnels, conversion, retention (do people come back), what people did next, who a user is, who is behind a number — or asks to define, describe or merge events or person properties in Togo (an event definition: what an event means and when it fires).'
---

# Answering with Togo

The `togo` MCP server reaches every Togo project the signed-in account can access. Every tool but
`list_projects` and `create_project` needs a `projectId`.

1. **Pick the project from the code, never by guessing.** Call `list_projects`, then search this
   codebase for the write key the Togo SDK is set up with — `init()` on the web and in Node.js,
   `TogoClientOptions` in .NET, `Togo.setup()` in an iOS or Android app. A key belongs to exactly one
   project — use that project's id. If no key matches, or there is no code to search, ask the user
   which project they mean.
2. **Name events and properties exactly as the app sends them**, as `list_events` and
   `get_event` give them — case, spaces and punctuation included: "Plan Type" and "plan_type" are
   two properties until someone merges them. Use `get_event` for the properties you can filter or
   break down by, and the names merged into each.
3. **People who did something against people who did not is one `query_cohorts` call.** A
   population (e.g. viewed a check page), a split (e.g. started any check — `atMost: 0` means "did
   not") and up to 8 outcomes: the share who did something, events per person, the share who came
   back on another day, a property's median. Never assemble it from separate trends. Report a
   share's interval with it, and repeat the answer's line that the comparison is observational —
   never say the split caused the difference. The same cohort narrows `query_trend` and `query_funnel`
   (`cohort`), and `query_trend` splits by it (`breakdownByCohort`) — "page views of people who
   started a check" is one trend, not a comparison.
4. **Do people come back: `query_retention`.** Day-N retention (`retainedOn: {unit: "day", day: 7}`)
   or a weekly curve (`{unit: "week", weeks: 8}`) for any `start` and `return` events — each a name
   or a list, with filters, and the same `cohort` as `query_cohorts`. A cohort day whose day N has
   not passed by `analyticsDataThrough` is `incomplete`: say it is not known yet, never 0% and never a
   drop. `get_metric`'s day-1, day-7, day-30 and weekly retention are the project's mapped
   metrics; use `query_retention` for any other events, a segment or another day.
   **What did people do next: `query_paths`.** "After people skipped setup, what did they do?" is
   one call: `start`, 1–5 `steps`, and optionally `laterVisit: {withinDays: 7}` for whether they came
   back. Name a `group` for what its events mean ("Back to setup") so the chart reads in the user's
   words, and add anything that is not an action to `excludeEvents`, or it fills the steps. Report
   Left as "left without another event in that visit", a window still open as not known yet, and
   sessionless people as not drawn. Never assemble paths from per-person trends and funnels.
5. **Respect freshness.** Analytics data ends at `analyticsDataThrough`, curated every few hours.
   For "today" or "the last hour", say the data does not cover it yet rather than reporting zero.
   `verify_tracking` checks what a test run sent with the test key, and never answers a question about how many users or events there were.
6. **From a number to its people, `query_people`.** "Who signed up and never activated?" is the
   people who dropped at a funnel step: pass the same arguments you gave `query_funnel` as `funnel`,
   with `step` (from 1) and `outcome: dropped` — or `reached`. A trend value's people take the
   `query_trend` arguments and `breakdownValue`; a cohort takes its conditions and dates; a path's
   node or band takes the `query_paths` arguments as `paths`, a `node` and, for one band, `next`. It returns
   the total and a page, newest first, with user ids, emails and names where the app set them;
   an anonymous visitor has no profile. Show the user the list — never email, export or change
   these people on your own.
7. **When a number looks wrong, check the tracking before the product.** A chart that is
   unexpectedly empty, flat or low may be an event the app stopped sending, sends under another
   name, or sends without a property. Call `list_tracking_issues` (with `event` to narrow it): what
   production traffic got wrong in the last 7 days, after curation — hours old, true as of its
   `analyzedThrough` — with each issue's platforms, app version and `agentFix`. `get_project`'s
   `openTrackingIssues` says whether there is anything to look at. Tell the user what you found
   beside the number, and never report a number an open error undermines without saying so.
   `verify_tracking` is the other half: a test run, checked now.
   And check what shipped: `list_releases` gives what was released near the date — the new app
   versions Togo recorded by itself, and what agents and members recorded. When you ship a change
   users will see, record it once with `record_release`, dated the day it reached users.
8. **Say what each answer is for.** `query_trend`, `query_funnel`, `query_cohorts`,
   `query_retention`, `query_paths` and `get_metric` require `question` — a short title for the answer's page,
   written as the question the data answers — and `context` — why you asked it this way: why this
   range (a campaign, a release), these events, filters, breakdown or cohort, and what effect they
   isolate. Write `context` for someone who was not in this conversation, and never put the result
   in it — the page states the numbers itself and keeps them current. When nothing was chosen for a
   reason, say so plainly: "No special reason: the last 30 days, no filters."
9. **Read refusals.** A refusal carries a code and often a narrower question to ask instead; ask
   that rather than retrying the same call. `project_not_reachable` lists the projects the account
   can see.
10. **Writes are real.** `update_event_definitions`, `merge_names`, `update_person` and
    `update_property_definitions` change the project for everyone, and a merge cannot be undone:
    confirm with the user before `merge_names`.
11. **Describe for the next analyst.** When you define or describe an event with
    `update_event_definitions`, say what happened, where in the product, which event comes before
    and after it, how often one user sends it, and whether more is good or bad; for a property, what
    the value means and its unit, what each fixed value means, whether it identifies someone, and
    whether it is useful to break down by. A property is defined once for every event that sends it:
    list it by name alone on another event. Mark it `required` only when every send carries it, and
    add a `note` only where it means something particular on that one event. Read an event's
    definition with `get_event` before changing it.
12. **Suggest merges, never make them unasked.** A name marked `looksLike` in `list_events`,
    `get_event` or `list_properties` is probably the same event or property spelled
    differently — "Plan Type" from the web and "plan_type" from the server. So is a typo the
    registry cannot see, such as "playn_type" beside "plan_type". Put the merge to the user with
    the evidence — both names, the events that carry each, how much traffic each has — and merge
    only on a yes.

Every answer names the project and what it covered; repeat both when you report numbers.
