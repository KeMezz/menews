# Tasks: preference-personalization

## 1. Preference model

- [ ] 1.1 Define the first derived preference profile based on article feedback history.
- [ ] 1.2 Implement aggregation rules for positive and negative feedback signals.
- [ ] 1.3 Implement recency weighting and smoothing to avoid extreme swings from sparse feedback.

## 2. Ranking integration

- [ ] 2.1 Compute a `preference_score` for curated article candidates.
- [ ] 2.2 Combine importance, buzz, and preference into final ranking logic.
- [ ] 2.3 Update section assignment so mismatched but important stories can still appear in a lower section.
- [ ] 2.4 Persist score components for generated brief entries for later inspection and testing.

## 3. Validation

- [ ] 3.1 Add tests for profile aggregation from representative feedback histories.
- [ ] 3.2 Add tests for ranking and section placement under mixed importance, buzz, and preference signals.
- [ ] 3.3 Verify that negative feedback demotes items without fully removing important stories by default.
