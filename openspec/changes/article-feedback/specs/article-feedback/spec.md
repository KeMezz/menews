## ADDED Requirements

### Requirement: Accept Article-Level Feedback

The system SHALL allow the user to submit feedback on an individual article entry shown in a generated brief.

#### Scenario: Submit positive feedback for a brief entry

- **GIVEN** a generated brief is displayed
- **WHEN** the user marks an article entry as useful
- **THEN** the system stores positive feedback linked to that brief entry and article

#### Scenario: Submit negative feedback for a brief entry

- **GIVEN** a generated brief is displayed
- **WHEN** the user marks an article entry as not useful
- **THEN** the system requires a structured negative-reason tag
- **AND** stores negative feedback linked to that brief entry and article

### Requirement: Preserve Structured Feedback Metadata

The system SHALL persist feedback records with enough structure for later preference modeling.

#### Scenario: Store an optional note with feedback

- **GIVEN** the user submits feedback for an article entry
- **WHEN** the user provides a free-form note
- **THEN** the system stores that note with the feedback record

#### Scenario: Link feedback to both brief entry and canonical article

- **GIVEN** feedback is submitted for an article entry
- **WHEN** the feedback record is stored
- **THEN** the record references the displayed brief entry
- **AND** references the underlying canonical article

### Requirement: Prevent Accidental Duplicate Feedback for the Same Displayed Entry

The system SHALL maintain at most one current feedback record per displayed brief entry for the single user.

#### Scenario: Update prior feedback for the same brief entry

- **GIVEN** the user has already submitted feedback for a brief entry
- **WHEN** the user changes the feedback on that same displayed entry
- **THEN** the system updates or replaces the existing feedback state for that entry
- **AND** does not create multiple current feedback records for the same displayed entry
