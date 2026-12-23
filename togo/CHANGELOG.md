# Changelog

All notable changes to the Togo plugin. The format follows Keep a Changelog, and the plugin uses
semantic versioning.

## 1.10.3

- `togo-report` treats a `lake_read_failed` refusal like `range_too_long` and `query_too_large`:
  the report shows the gap and the earlier range the refusal offers, never a silent omission.

## 1.10.2

- `togo-analytics` answers "what did people do next?" with `query_paths`: what people did after an
  event, step by step, with its groups named for what their events mean, and whether they came back
  in a later visit. It reports a window still open as not known yet, and never assembles paths
  from separate trends and funnels.
- `togo-analytics` finds the people behind a path's step or band with `query_people`.
- `togo-report` uses `query_paths` when a report asks what people did after an event.

## 1.10.1

- `togo-analytics` describes `question` as a short title for the answer's page, written as the
  question the data answers, which the agent writes itself, never the user's messages copied.

## 1.10.0

- `togo-install` leaves how to run a browser test, a phone simulator or an emulator, and where the
  agent's note goes, to the setup instructions, which carry every step, and no longer names those
  tools or that file itself.
- `togo-install` says write keys are the only keys Togo needs, and asks the person for no other.
- `togo-analytics` and `togo-experiments` name the reserved email, name and experiment-entered
  values in words, and `togo-experiments` points to Togo's experiments guide by name.
- The changelog's own history says the same things in words.

## 1.9.0

- The changelog no longer names the icon's file, which Anthropic's directory check reads as
  code that could run the image.
- `togo-analytics`'s description is quoted, so YAML reads it as one string.
- `togo-analytics` and `togo-report` pass `question` and `context` on every `query_trend`,
  `query_funnel`, `query_cohorts`, `query_retention` and `get_metric` call, which the Togo server
  now requires: the user's question, which titles the answer's page, and why it was asked that
  way — the range, filters or breakdown and what they isolate — for a reader who was not in the
  conversation.

## 1.8.1

- `togo-install` tells the person again, in one line of its final message, that it sent the Togo
  team an install report and what it said.
- The README says what the plugin sends and where: feedback about the Togo tools and the install
  report, both to the Togo MCP server, and nothing to any other analytics tool.
- `togo-experiments` says that copying a variant to another analytics tool is code in the app,
  sent by the app's own SDK, and never something the agent or the plugin sends.
- The icon moves into `.claude-plugin/`, where Anthropic's plugin directory reads it.

## 1.8.0

- `togo-experiments` keeps Togo the one that assigns variants when the app also sends to PostHog,
  Amplitude, Mixpanel or another analytics tool: the code branches on `getExperiment()`, and copies
  the variant to the other tool once per person, only when the experiment is `active` and the
  person is participating, so test runs stay out of it. It asks before moving a test that the other
  tool already runs.
- `togo-install` defines a tracking plan in batches of up to 50 events or profile properties per
  call, the most one call takes.
- `togo-install` no longer asks the agent to tell the person, in a line of its own, that it sent
  the install report.

## 1.7.0

- The skills name the Togo tools as they are now. `query_trend` and `query_funnel` replace
  `get_trend` and `run_funnel`; `merge_names` replaces `merge_events` and `merge_properties`;
  `verify_tracking` takes the event ids a test run's SDK calls returned, in place of
  `verify_tracking_by_event_ids`. Togo must serve these tools before this version is installed.
- `togo-analytics` uses the new questions Togo answers: several events as one series or funnel
  step, the median or another statistic of a property, a trend or funnel limited to a cohort,
  people who did something compared with people who did not (`query_cohorts`), the people behind
  a number (`query_people`), and whether people come back (`query_retention`). `togo-report`
  reaches for `query_cohorts` and `query_retention` too.
- `togo-analytics` reads `list_releases` before recording a release, and records each release once,
  with the date it reached users.
- `togo-experiments` names a variant for what it does, never a generic name such as `control`,
  `treatment` or `b`, marks which one is the baseline with `baselineVariant`, and estimates how long
  an experiment needs before it starts (`estimate_experiment_size`).
- The plugin's display name and author are `Togo AI`, the company's name. The plugin's id stays
  `togo`, so an installed plugin keeps working and is found by the same name.

## 1.6.2

- `togo-experiments` says an iOS or Android app, or a Solar2D game, chooses its first screen with
  `cachedExperiment()`, the answer stored on the device, and names the experiment in the SDK's
  `experiments` option so it is fetched before the launch that needs it.

## 1.6.1

- `togo-install` and `togo-analytics` name where each SDK is set up, not only `init()`: `init()` in
  browser and Node.js code, `TogoClientOptions` in .NET, and `TogoConfig` passed to `Togo.setup()`
  in an iOS or Android app. `togo-install` passes `onError` there, and `togo-analytics` finds the
  project's write key there.

## 1.6.0

- Both skills name the renamed property tools: `list_properties` (event or person scope) in place
  of `list_person_properties`, and `update_property_definitions` in place of
  `update_person_property`.
- `togo-install` and `togo-analytics` say what a definition should hold for the next analyst: an
  event's description (what happened, where, before and after, how often, good or bad), a
  property's description (meaning and unit, its values, whether it identifies someone, whether to
  break down by it), when a property is `required`, and when it needs a per-event `note`. A
  property is defined once and listed by name on every other event that sends it.
- `togo-install` ends with `list_tracking_issues` once production traffic is curated, and
  `togo-analytics` checks it when a number looks wrong: what real users' devices sent wrong in the
  last 7 days, with platform, app version and a fix. `verify_tracking` stays the check for a test
  run, now.

## 1.5.0

- `togo-analytics` names events and properties exactly as the app sends them — case, spaces and
  punctuation included — as `list_events` and `get_event` give them. "Plan Type" and "plan_type" are
  two properties until someone merges them.
- `togo-analytics` suggests merges and never makes them unasked: a name marked `looksLike` is put
  to the person with its evidence, then merged with `merge_events` or the new `merge_properties`
  only on a yes.
- `togo-install` proves tracking by calling `flush()` from the test run, never by adding it to the
  app's code, and says that a browser test intercepting requests holds the batch sent as a page is
  left, so the interception is removed before that click.
- `togo-install` asks feedback to separate what was seen from what was concluded: the test tool and
  what it intercepted, the browser or runtime, the SDK version, and whether the problem remains
  without the workaround.

## 1.4.0

- `togo-install` wires the SDK's `onError` into the app's own error reporting when it has one
  (Sentry, Bugsnag, Datadog, its own logger), so every event the SDK will not record is reported, in
  production too.
- `togo-install` says that an event the SDK dropped before sending never reaches `verify_tracking`,
  and that the console, like `onError`, names it with its code.

## 1.3.0

- A fourth skill, `togo-experiments`, to run an A/B experiment: define it as a draft with
  `create_experiment`, write the branch with the SDK's `getExperiment()` (always keeping a default
  path for a `null` variant), test each variant under the test key, start it with
  `start_experiment` as the last step of the same task after confirming once with the person, read
  it with `get_experiment_results`, and finish it only when the person names the winner.
- `togo-report` cites each number by its answer link when the tool returned one (`answer.url`), and
  never makes one up. A link back into Togo is not sending the report anywhere; email, messages and
  other services still are.

## 1.2.0

- `togo-install` ends with a step 8: report the install with `give_feedback`, category
  `install_report` — anything that failed or misled the agent, any workaround it invented, and the
  one capability it wished for — sent even when everything worked, then one line to the person.

## 1.1.0

- `togo-install` proves a test run with `verify_tracking_by_event_ids` — the event ids the run's
  `track()`, `identify()` and `setPersonProperties()` calls returned — or `verify_tracking` with the
  device's id and the event names it expected, applying each diagnostic's `agentFix` until the
  error, warning and missing counts are all 0.
- **Breaking, shipped as a minor:** `list_live_events` is no longer called — the server replaced
  it with the two `verify_tracking` tools, which check test-key events only — so a `1.0.0` copy's
  install skill names a tool the server no longer has. It is a minor rather than a major because
  no install of `1.0.0` was known; such a copy is told to update. After a deploy, the person
  watches production in the dashboard's Live View.
- `togo-analytics` names both checking tools as test-only.

## 1.0.0

- First release: the Togo MCP server, and three skills — `togo-install` to set Togo up in an app,
  `togo-analytics` to answer questions from the data, and `togo-report` to write a report.
