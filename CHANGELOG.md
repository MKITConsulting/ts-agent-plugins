# Changelog

## 0.2.0 — 2026-12-21

- Name the write switches where Desktop 0.17.0 shows them, under **Settings → AI tools → MCP access**. Older Desktop versions have only the switch for creating events, under **Settings → Network → MCP access**.
- Correct and delete manual activities with `update_source_events` and `delete_source_events`. This needs Desktop 0.17.0 or newer and its own switch. Imported and automatically tracked events stay untouched, as do activities a time entry was already made from. The instructions read an activity before touching it, keep an existing description when text is added, and ask when the request could mean more than one.
- State that an edited activity keeps its retry reference from Desktop 0.17.0 on and that a deleted one frees it.
- State that a time that occurs twice when the clocks go back is stored as its first occurrence, so the assistant asks which one is meant.
- Point to the server path the app shows since Desktop 0.17.0, explain the purchase-order budget that `budget_source` reports, and say that only the desktop app asks for Touch ID.
- Four more real-binary integration tests, and a check that the guides name the switches where the server does. The suite now needs the MCP binary of Desktop 0.17.0 or newer.

## 0.1.1 — 2026-11-02

- Distinguish local source events from booked time, project budgets, purchase orders and billing in README, recording/reporting instructions and every activity confirmation.
- Require clarification before substituting an activity for a requested booking; explain why activity writes leave time-entry totals unchanged.
- Recommend Desktop 0.16.2 or newer on macOS, retain the complete notarized app bundle and document safe troubleshooting for immediate exits.
- Link the public website installation guide.

## 0.1.0 — 2026-11-02

- Initial Claude Code plugin with local stdio MCP integration and configurable binary path.
- Commands for recording completed activities, listing projects, today's status, weekly reports and setup.
- Stable retry references, partial-error reporting and timezone-aware workflow instructions.
- Five real-binary integration tests and native Claude package validation.
- Public repository marketplace and a standalone plugin ZIP for transfer to another device.

Recording creates local manual activities for later aggregation. Timer control and direct time-entry writes are not available in the current MCP contract.
