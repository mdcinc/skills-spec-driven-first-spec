## ADDED Requirements

### Requirement: Require complete lookup inputs
The system MUST NOT run as a partial search when a required input is missing.

#### Scenario: A required input is missing
- **GIVEN** the record number or service date is missing
- **WHEN** staff submit the lookup
- **THEN** the lookup does not run
- **AND** staff are asked to complete or correct inputs [OPEN DECISION: exact prompt]
- **AND** staff may retry after doing so

#### Scenario: The service date is invalid or needs normalization
- **GIVEN** staff provide a service date that is invalid or needs normalization
- **WHEN** staff submit the lookup
- **THEN** validation, normalization, and lookup behavior are [OPEN DECISION]


### Requirement: Evaluate candidates across source systems
The lookup MUST count matching candidates across source systems. More than one candidate MUST be treated as ambiguous unless a separately approved discriminator narrows the candidates.

#### Scenario: The same record number and service date match candidates in different systems
- **GIVEN** a record number and service date match one candidate in Source A
- **AND** they match a different candidate in Source B
- **AND** no separately approved discriminator is supplied
- **WHEN** the lookup evaluates candidates across source systems
- **THEN** the outcome is multiple candidates


### Requirement: Limit staff actions based on lookup outcome
Staff MUST NOT proceed as if a record were found when there are zero candidates. A single candidate requires staff confirmation before proceeding. Multiple candidates MUST NOT be selectable by staff.

#### Scenario: No candidates match
- **GIVEN** all required inputs are present
- **AND** no candidate matches
- **WHEN** the lookup completes
- **THEN** staff see a no-match outcome
- **AND** staff may correct the inputs and retry
- **AND** staff cannot proceed as if a record were found

#### Scenario: Exactly one candidate matches
- **GIVEN** all required inputs are present
- **AND** exactly one candidate matches across the searched sources
- **WHEN** the lookup completes
- **THEN** staff see only the minimum approved identifying details [OPEN DECISION: fields]
- **AND** staff must confirm the candidate before proceeding
- **AND** the service does not select the candidate automatically

#### Scenario: Multiple candidates match
- **GIVEN** all required inputs are present
- **AND** multiple candidates match
- **WHEN** the lookup completes
- **THEN** staff are informed that the result is ambiguous
- **AND** staff cannot select a candidate or proceed until the ambiguity is resolved
- **AND** staff see only approved resolution details [OPEN DECISION: fields]


### Requirement: Resolve ambiguity before proceeding
An ambiguous match MUST be resolved before staff proceed. The responsible role, routing process, and response-time target are [OPEN DECISION].

#### Scenario: Staff encounter an unresolved ambiguous result
- **GIVEN** multiple candidates match
- **AND** the ambiguity has not been resolved
- **WHEN** staff attempt to proceed
- **THEN** they cannot proceed with a candidate
- **AND** the case is handled by the designated resolver [OPEN DECISION: role and routing]

