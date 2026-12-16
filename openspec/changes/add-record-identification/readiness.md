# Readiness record

> Copy this file into your change folder as `readiness.md`, next to `proposal.md`. Synthetic data only.
> Write `unconfirmed` where evidence is missing: an AI draft is not confirmation. If you simulate a
> confirmation for this exercise, label it `simulated`.

## Capability confirmation

Which capabilities does your spec assume exist (a field, an index, a lookup, an API, a queue)? Who can confirm
each one, and how?

| Capability we assume exists | Who can confirm it (role) | Evidence or status |
| --- | --- | --- |
| The in-scope source data expose record number and service date for lookup. | Data/source-system owner (role and person TBD) | unconfirmed — the proposal assumes these fields, but the actual searchable fields, source coverage, and normalization rules have not been confirmed. Ask the owner to confirm using a field map or schema. |
| The lookup/API can access all in-scope source systems and return matching candidates for comparison. | Application/lookup owner and data/source-system owner (roles and people TBD) | unconfirmed — cross-source candidate counting is the intended rule, but the source list and current lookup coverage are not evidenced. Ask the owners to confirm using an API contract or synthetic integration test, and identify any approved source-system discriminator. |
| An index is available if the approved lookup requires one. | Application/lookup owner and data/source-system owner (roles and people TBD) | unconfirmed — no index requirement has been identified. First confirm whether an index is needed; if so, confirm its fields and readiness. |

## Dependencies

Which upstream and downstream systems or teams does this change depend on? What happens if one is not ready?

| System or team | Owner (role) | Behavior if it is not ready |
| --- | --- | --- |
| Source A (placeholder upstream source) | Data/source-system owner (role and person TBD) | OPEN DECISION — define unavailable-source behavior. Proposed safeguard for approval: show the lookup is incomplete and do not treat the unavailable source as having zero matches. |
| Source B (placeholder upstream source) | Data/source-system owner (role and person TBD) | OPEN DECISION — define unavailable-source behavior. Proposed safeguard for approval: show the lookup is incomplete and do not treat the unavailable source as having zero matches. |
| Staff workflow / ambiguity-resolution team (downstream) | Staff workflow or resolver owner (role and person TBD) | The agreed guardrail is no selection or proceeding while ambiguity remains unresolved. OPEN DECISION — define routing, fallback if the team/queue is unavailable, and response-time target. |

## Edge cases

List at least three non-happy-path inputs, one per bullet, using fictional examples only.

- corrupted data in System A or System B is returned not matching expected formattting.
- more than 1 record returned from System A or System B. 
- Null values in System A.

## Synthetic data per scenario

| Scenario | Synthetic input and expected result | Data source, owner and availability |
| --- | --- | --- |
| A required input is missing | `record_number=NW-REC-101`; `service_date` missing. Lookup does not run; staff are asked to complete/correct inputs and may retry. Exact prompt OPEN DECISION. | Proposed synthetic Northwind fixture using Source A/B placeholders; owner TBD; fixture not yet created or available. |
| The service date is invalid or needs normalization | `record_number=NW-REC-102`; `service_date=2031-02-30` (fictional invalid date). Validation, normalization, and lookup behavior OPEN DECISION; no expected match is assumed. | Proposed synthetic Northwind fixture using Source A/B placeholders; owner TBD; fixture not yet created or available. |
| Same record number and date match across systems | `NW-REC-201`, `2031-03-01`: candidate `A-201` in Source A and distinct candidate `B-201` in Source B; no discriminator. Expected: multiple/ambiguous; no selection or proceeding. | Proposed synthetic Northwind fixture using Source A/B placeholders; owner TBD; fixture not yet created or available. |
| No candidates match | `NW-REC-404`, `2031-04-04`; absent from Source A and Source B. Expected: no-match; staff may correct/retry but cannot proceed as if found. | Proposed synthetic Northwind fixture using Source A/B placeholders; owner TBD; fixture not yet created or available. |
| Exactly one candidate matches | `NW-REC-301`, `2031-05-05`; one candidate `A-301` in Source A and none elsewhere. Expected: show minimum approved details (fields OPEN DECISION); staff confirmation required before proceeding. | Proposed synthetic Northwind fixture using Source A/B placeholders; owner TBD; fixture not yet created or available. |
| Multiple candidates match | `NW-REC-401`, `2031-06-06`; distinct candidates `A-401a` and `A-401b` in Source A. Expected: ambiguous; no selection or proceeding; resolution details OPEN DECISION. | Proposed synthetic Northwind fixture using Source A/B placeholders; owner TBD; fixture not yet created or available. |
| Staff encounter an unresolved ambiguous result | Reuse the `NW-REC-201`, `2031-03-01` cross-source collision. Staff attempt to proceed before resolution. Expected: blocked; resolver role and routing OPEN DECISION. | Proposed synthetic Northwind fixture using Source A/B placeholders; owner TBD; fixture not yet created or available. |

## Decision

> **Ready to build** means: the intent is clear and the scope is bounded; material questions are answered by
> named people; assumed capabilities are confirmed with evidence; dependency owners and not-ready behavior are
> agreed; edge cases are covered; and every scenario has synthetic data with a source and owner.
> Any unconfirmed material assumption blocks the gate. Write `ready` or `not ready` after the Decision label.
> A clear `not ready` with named blockers, owners and next actions is a respectable, useful answer.

**Decision:** not ready

**Reasons:**
- System A not defined
- System B not defined
- No user roles are defined
- Fields used for matching are not defined
- Fields used to valdiate match are not defined

**Decided by (roles):** Michael (student)

**Missing confirmation or data, owner and next action:**
- System A defined and access granted to developers and system accounts, Susan
- System B defined and access granted to developers and system accounts, Steven
- User Roles defined, Pam
- Fields used for matching, Steven
- Fields user can see to verify match, Sally


## Measures

> Choose one or two delivery measures, such as clarification round-trips per work item or days blocked on a
> dependency. Agree what is counted before you measure. Never invent a baseline: if a value is not known yet,
> write `unknown — owner to provide` and treat it as a collection task, not zero. Do not count lines of
> generated code, AI prompts or checked task boxes.

| What is counted | Baseline period | Source | Owner | Available by |
| --- | --- | --- | --- | --- |
| [PROPOSED] Requirement clarification cycles per comparable change: count each stakeholder question followed by an answer that resolves or changes a requirement; exclude AI prompts and routine review comments. | Five most recent comparable changes completed before this change; value unknown — owner to provide. | Product/backlog issue and decision history; review each item and count cycles using the definition in the first column. | Product/change owner (role and person TBD). | Before the human readiness decision; date TBD. |
| [PROPOSED] Calendar days each material dependency blocks a comparable change: count from the first recorded blocked date until the dependency is confirmed ready. | Five most recent comparable changes with external dependencies; value unknown — owner to provide. | Issue/change timestamps; identify blocked dependencies and calculate elapsed calendar days through recorded confirmation. | Delivery/project lead (role and person TBD). | Before the human readiness decision; date TBD. |
