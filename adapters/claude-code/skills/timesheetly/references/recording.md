# Record completed work

Read [semantics.md](semantics.md). The result of this workflow is a local source event, never booked time or a budget transaction.

Use `get_active_projects` to resolve the requested project to its numeric ID. If no project was specified, `get_current_project` can supply the user's selected desktop project; validate that it is in the active list and name it in the result. Ask when there is no selected project or the name is ambiguous. Do not select a similarly named project in another organization.

Collect a title, date, start and end time. `create_source_events` takes local wall-clock values in the **time zone configured in Timesheetly**, not necessarily the host or conversation time zone. There is no dedicated timezone-read tool in this server version. For relative dates, offset-bearing times, travel/timezone ambiguities, or "now", ask for the Timesheetly zone and resolve to an explicit calendar date before writing unless that zone is already reliably known. For explicit dates and wall-clock times, state that they are Timesheetly-local. A duration without an anchor needs a start or end time. Ask for missing details instead of fabricating them. Session elapsed time is not evidence of work performed.

Only completed intervals within a single day are supported. End must be later than start; accepted times are `HH:MM`, 00:00–23:59. An overnight interval cannot be represented losslessly using 24:00 or 23:59 as a fabricated boundary. Explain the limitation and direct the user to the app. Do not truncate or round an interval silently. The server skips a time that does not exist because of daylight saving. A time that occurs twice when the clocks go back is stored as its first occurrence without a notice, so ask which one is meant. Relay skipped reasons rather than guessing a different time.

For a clear request to record an activity, call `create_source_events`. If the request specifically requires a final time entry or billable booking, first explain that this tool saves an activity and ask whether that meets the request.

Each event contains:

| Field | Contract |
|---|---|
| `summary` | Required title, 1–500 characters |
| `description` | Optional details, at most 5,000 characters |
| `date` | `YYYY-MM-DD` |
| `start_time_local`, `end_time_local` | `HH:MM`, same day, Timesheetly zone |
| `project_id` | Numeric active-project ID from the server |
| `client_ref` | A fresh opaque reference per intended activity, at most 200 characters; retain it for retries |

Send 1–200 events per call. For larger requests, split into batches and retain every event's reference. Use a UUID-shaped opaque value for each new activity; never derive identity only from its title or time range, as separate intended activities may share those values.

Read the MCP error flag and the JSON payload carried in its text content. Inspect all three result lists:

- `created`: saved activities, with IDs, project, date and times.
- `already_present`: an existing activity was returned for that reference. Confirm it as already present, not newly saved. Compare its project and UTC interval with the intended activity before reporting success; references are identities, not update instructions. With Desktop 0.17.0 or newer a difference can mean that the activity was edited after it was recorded: report its current values, and neither record the work again under a new reference nor write the old values back unless the user asks.
- `skipped`: not saved; report each reason and request only the necessary correction.

A transport timeout leaves the outcome uncertain. Retry at most once with exactly the same arguments and references. If still uncertain, stop and report it. Never generate new references merely to make a retry succeed. A changed payload with an already-used reference will not update an event. From Desktop 0.17.0 on, an edited activity keeps its reference; on older versions an edit in the app frees it, and the same reference then creates a second activity. After a deletion the same reference creates a new activity. Do not re-create an intentionally removed activity automatically.

When writes are disabled, show the app's **Settings → AI tools → MCP access → Allow MCP clients to create events** switch and wait for the user to enable it. Before Desktop 0.17.0 it is under **Settings → Network → MCP access**; follow the path the server's own message names. [setup.md](setup.md) lists the German labels. Do not change preferences, retrieve database encryption keys, or bypass profile/organization checks. A profile-change or schema-compatibility error requires reconnecting the server or updating the app/binary as the error says, not changing the database path.

Confirm the saved project, explicit date, interval, duration and server-returned timezone, with the activity ID. For created items say "activity recorded" (German: "Aktivität erfasst"); for an already-present result say "activity already present" ("Aktivität bereits vorhanden"). Always add "No time entry was created and this action consumed no budget" ("Dabei wurde kein Zeiteintrag erstellt und kein Budget verbraucht"). Do not imply an existing event has never been aggregated. Explain briefly that the user can review it in the Manual timeline lane, aggregate the relevant events, review the proposed entries and save them in Timesheetly. Source activities stay local; do not claim sync, billing, approval, or submission. For a mixed result, state the counts of saved, already-present and skipped items. A successful event write does not increase `/timesheetly:status` or `/timesheetly:week` totals by itself; do not retry to make those totals change.

## Correct or delete a recorded activity

Desktop 0.17.0 or newer offers `update_source_events` and `delete_source_events`. Both need their own switch, **Settings → AI tools → MCP access → Allow MCP clients to edit and delete manual events**; the permission to create events does not cover them. When it is off, show the switch and wait for the user to enable it. When `create_source_events` is there but these two are missing, the running server is older than 0.17.0: if Desktop is already up to date, have the user reconnect the server in `/mcp`, otherwise point them to the app or to an update. Do not create a corrected copy beside the original.

Call them only when the user asks to change or delete an activity. The server saves and deletes at once, without a confirmation of its own, and a deletion cannot be undone. Both tools reach every manual activity of the active organization, including the ones the user entered in the app, saved from the timer or had the in-app assistant create.

1. Read the activity before you change or delete it, even when you know its ID from the recording: `get_source_events_by_date_range` with `source_type: "manual"` and `fields: "id,summary,description,start_time,end_time,project_id,metadata"`. Check that title, project and time are the ones the user means. IDs belong to one profile; after a profile switch, an earlier ID can name a different activity.
2. Use `metadata` to tell the origin: `origin: "mcp"` with a client name marks an activity recorded over MCP, the others were made in the app. When the user means only what you recorded, leave the others out.
3. When more than one activity could be meant, or the request does not clearly name what to delete, list the candidates with their origin and ask.
4. For an update, send the `id` and only the fields that change: `summary`, `description` (an empty string removes it), `project_id`, or `date`, `start_time_local` and `end_time_local` together. A value you send replaces the old one completely, and the server does not return the old one. To add to a description, send the existing text together with the addition. The limits and time rules above apply.
5. For a deletion, send the `ids`. Both tools take 1–200 items per call.

Inspect `updated` or `deleted`, and `skipped`, before reporting success. The reasons are:

- `not_found`: unknown ID, or an activity of another organization.
- `not_manual`: imported or automatically tracked.
- `aggregated`: a time entry was already made from it. Booked time is corrected on that time entry in the app.
- `project_not_found` (update only): the target project is unknown, archived or outside the active organization.
- `invalid_range` (update only): the date or a time cannot be read, the time does not exist on that day, or the end is not after the start.

Report each reason. For `project_not_found` and `invalid_range`, ask for a valid project or time and send that item again. Leave the others alone; the user can continue in the app.

Confirm what changed with the activity ID, and give times in the `timezone` the response returns. For a deletion, repeat the returned title, description, project and times, so the user can have it recorded again; the app keeps no copy of the description. Say "activity updated" or "activity deleted" (German: "Aktivität geändert", "Aktivität gelöscht") and add that time entries and budgets stay unchanged ("Zeiteinträge und Budgets bleiben unverändert").
