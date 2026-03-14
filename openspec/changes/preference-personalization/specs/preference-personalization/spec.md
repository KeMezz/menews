## ADDED Requirements

### Requirement: Build a Long-Term Preference Profile from Feedback

The system SHALL derive a persistent preference profile from stored article-level feedback history.

#### Scenario: Aggregate repeated feedback into profile signals

- **GIVEN** the system has stored article feedback across multiple briefs
- **WHEN** the personalization pipeline updates the preference profile
- **THEN** it derives durable preference signals from that feedback history
- **AND** does not rely on explicit onboarding preferences

### Requirement: Use Preference Signals in Daily Brief Ranking

The system SHALL incorporate a derived preference score into daily brief ranking while preserving existing importance and buzz signals.

#### Scenario: Rank candidates with combined scores

- **GIVEN** curated article candidates have importance and buzz scores
- **AND** a preference profile exists
- **WHEN** the system ranks candidates for a new daily brief
- **THEN** it computes a preference score for each candidate
- **AND** combines preference with importance and buzz for final ordering

### Requirement: Preserve Important Stories Outside the Reader's Usual Taste

The system SHALL continue surfacing some important or highly discussed stories even when they are a weaker match for the preference profile.

#### Scenario: Keep an important low-affinity story visible

- **GIVEN** a candidate has low preference alignment
- **AND** has high importance or high buzz
- **WHEN** the daily brief is generated
- **THEN** the system may place the story in a lower-priority section instead of removing it entirely

### Requirement: Personalization Must Be Gradual

The system SHALL avoid extreme ranking changes from sparse or isolated feedback.

#### Scenario: Avoid overreacting to one negative rating

- **GIVEN** an article category has only a small amount of negative feedback
- **WHEN** the preference profile is updated
- **THEN** the resulting preference effect is limited
- **AND** the category is not fully suppressed by a single interaction
