## Why
Intake assumes that record number and service date uniquely identify a record. Synthetic tests show this assumption can return ambiguous or missing results. Staff need a safe lookup outcome so they do not guess, select the wrong record, or proceed from an unresolved match.

## What Changes
- Define zero-, one-, and multiple-candidate lookup outcomes.
- Prevent staff from selecting a record unless the approved rule permits it.
- Specify the minimum details staff may see for each outcome.
- Define ambiguity resolution responsibilities and timing.
- Use only synthetic Northwind records.

## Non-goals
- Guessing or automatically selecting an ambiguous record.
- Staff seeing customer or record details unrelated to resolving the match.
- Implementing searches against real records or customer data.

## Open questions
- Exact matching fields beyond record number and service date.
- Record-number normalization.
- Service-date normalization and invalid-date handling.
- Minimum fields visible for zero, one, and several matches.
- What each actor may do for each outcome.
- Named role responsible for ambiguity resolution.
- Resolution time target.
- Who confirms the actual searched fields and how.

## Status
- **Confirmed:** Synthetic Northwind scope, staff guidance for zero/one/multiple matches, and no guessed or automatic selection.
- **Unconfirmed:** Matching fields beyond record number and service date, normalization rules, result details, ambiguity resolver, and resolution timing.
- **Not approved:** No implementation or unique identifier has been approved.