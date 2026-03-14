## ADDED Requirements

### Requirement: Store Language Preferences for the Single User

The system SHALL store language-related briefing preferences for the single user.

#### Scenario: Save the selected briefing language

- **GIVEN** the user chooses a briefing output language
- **WHEN** the preference is saved
- **THEN** the system stores that selected output language for future brief generation

#### Scenario: Save source-language weighting

- **GIVEN** the user adjusts the relative weighting of Korean-, Japanese-, and English-language sources
- **WHEN** the preference is saved
- **THEN** the system stores those language-weight settings for future brief generation

### Requirement: Apply Language Preferences During Brief Generation

The system SHALL apply stored language preferences when generating a new daily brief.

#### Scenario: Render the brief in the selected language

- **GIVEN** a non-default briefing output language is stored
- **WHEN** the daily brief is generated
- **THEN** the executive summary and article copy are rendered in that selected output language

#### Scenario: Use source-language weighting in candidate ranking

- **GIVEN** language-weight settings are stored
- **WHEN** the system ranks qualified candidates for a brief
- **THEN** source-language weighting influences ranking or section placement
- **AND** does not bypass baseline quality filtering

### Requirement: Preserve Important Stories Across Language Settings

The system SHALL preserve major stories even when they originate from lower-weight language sources.

#### Scenario: Keep a major story from a lower-weight language source

- **GIVEN** a story from a lower-weight language source has high importance
- **WHEN** the brief is generated
- **THEN** the story may be demoted in ordering or section placement
- **BUT** it is not removed solely because of the language preference
