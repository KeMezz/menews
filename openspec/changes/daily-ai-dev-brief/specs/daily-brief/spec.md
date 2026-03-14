## ADDED Requirements

### Requirement: Collect AI and Development News Candidates

The system SHALL collect candidate items for both AI news and development news from a configured set of sources before generating a daily brief.

#### Scenario: Collect items from configured sources

- **GIVEN** at least one collector is configured for AI or development news
- **WHEN** the scheduled or manual collection job runs
- **THEN** the system stores source items with their source metadata and original links

### Requirement: Collect from Multiple Source Languages

The system SHALL support collecting candidate items from Korean-, Japanese-, and English-language sources for the daily brief pipeline.

#### Scenario: Store source language for collected items

- **GIVEN** a configured source publishes content in Korean, Japanese, or English
- **WHEN** the collection job stores a source item from that source
- **THEN** the system records the original source language with that item

### Requirement: Normalize and Curate Candidate Items

The system SHALL normalize duplicate source items into canonical article records and remove candidates that fail baseline editorial quality rules.

#### Scenario: Merge repeated coverage of the same story

- **GIVEN** multiple source items refer to the same underlying story
- **WHEN** the curation pipeline processes the collected candidates
- **THEN** the system creates or updates one canonical article record for that story
- **AND** preserves relevant source-level engagement signals for scoring

#### Scenario: Exclude low-quality candidate items

- **GIVEN** a candidate item is judged to be clickbait, weakly relevant, repetitive without meaningful update, or otherwise low signal
- **WHEN** the curation pipeline evaluates that item
- **THEN** the item is excluded from the final daily brief

### Requirement: Publish a Structured Daily Brief

The system SHALL publish at most one daily brief per calendar day containing a top-level executive summary and a newsletter-style list of curated stories.

#### Scenario: Generate a daily brief from curated articles

- **GIVEN** curated article candidates exist for a specific day
- **WHEN** the daily brief generation job runs for that day
- **THEN** the system creates one dated brief
- **AND** includes an executive summary at the top
- **AND** groups article entries into ordered sections

### Requirement: Render the Brief in Korean by Default

The system SHALL render the daily brief in Korean even when selected source articles were originally published in Japanese or English.

#### Scenario: Generate Korean summary text for non-Korean source items

- **GIVEN** a selected article was originally published in Japanese or English
- **WHEN** the system generates the daily brief entry for that article
- **THEN** the entry summary and rationale are rendered in Korean

### Requirement: Include Original Links and Inclusion Rationale

Each brief entry SHALL include the original article link and a concise explanation of why the story is included.

#### Scenario: Render a brief entry

- **GIVEN** an article has been selected for a brief
- **WHEN** the system renders that article as a brief entry
- **THEN** the entry includes the article title
- **AND** includes the original source link
- **AND** includes the original source language
- **AND** includes a concise summary
- **AND** includes a concise rationale describing why the story matters

### Requirement: Separate Top Stories from Supporting Coverage

The system SHALL distinguish the most important stories from lower-priority but still useful coverage by placing brief entries into fixed sections.

#### Scenario: Assign curated entries to sections

- **GIVEN** a set of curated article candidates with ranking signals
- **WHEN** the system prepares the daily brief
- **THEN** selected entries are assigned to `Top Stories`, `Worth Noting`, or `Community Buzz`
- **AND** section ordering is preserved in the final rendered brief

### Requirement: Provide Read-Only Access to Current and Recent Briefs

The system SHALL allow the single user to read the latest brief and recent brief history through a minimal read-only web interface.

#### Scenario: View the latest brief

- **GIVEN** a brief has been generated
- **WHEN** the user opens the personal brief interface
- **THEN** the latest brief is displayed with its executive summary, sections, and links

#### Scenario: View recent brief history

- **GIVEN** multiple briefs have been generated on prior days
- **WHEN** the user opens the brief archive
- **THEN** the interface lists recent briefs and allows opening each stored brief
