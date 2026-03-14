# Tasks: daily-ai-dev-brief

## 1. Foundations

- [ ] 1.1 Define the initial Korean-, Japanese-, and English-language source catalog for AI and development news and document the inclusion criteria for each source.
- [ ] 1.2 Implement storage for source items, canonical articles, briefs, and brief entries.
- [ ] 1.3 Add configuration for scheduled collection and daily brief generation.

## 2. Collection and curation

- [ ] 2.1 Implement initial collectors for free sources such as Reddit, Hacker News, and RSS feeds.
- [ ] 2.2 Normalize and deduplicate source items into canonical article records.
- [ ] 2.3 Implement baseline editorial filtering for low-quality or weakly relevant items.
- [ ] 2.4 Implement topic classification and scoring for importance and buzz.
- [ ] 2.5 Preserve source-language metadata and prevent qualified candidates from collapsing into a single-language brief by default.
- [ ] 2.6 Implement section assignment for Top Stories, Worth Noting, and Community Buzz.

## 3. Brief generation

- [ ] 3.1 Generate one dated Korean-language daily brief with an executive summary and newsletter-style article entries.
- [ ] 3.2 Ensure every brief entry includes source attribution, the original news link, and the original source language.
- [ ] 3.3 Persist generated briefs and the ordered set of entries used to compose them.

## 4. Read-only consumption

- [ ] 4.1 Expose the latest brief in a minimal personal web interface.
- [ ] 4.2 Expose a recent brief archive view for browsing past briefs.

## 5. Validation

- [ ] 5.1 Add tests for normalization, deduplication, filtering, scoring, language-metadata handling, and section assignment.
- [ ] 5.2 Add tests or fixtures for brief composition and rendering.
- [ ] 5.3 Run an end-to-end sample generation flow and verify that the output matches the spec.
