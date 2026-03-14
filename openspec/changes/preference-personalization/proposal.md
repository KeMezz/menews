# Proposal: preference-personalization

## Summary

Use stored article feedback to build a long-term reader preference profile and adapt daily brief ranking and section placement without collapsing the brief into a narrow filter bubble.

## Problem

The initial briefing engine and feedback capture can produce and observe useful editorial output, but they still treat all readers the same. The product goal is a briefing that becomes more enjoyable over time while still surfacing important stories that may fall outside the reader's usual taste.

## Goals

- Build a persistent preference profile from article-level feedback history.
- Adjust article ranking and section placement using that profile.
- Demote likely mismatches instead of aggressively removing them.
- Preserve a section for important or highly discussed stories that may not match the user's taste.

## Non-Goals

- Fully automate hard blocking of all disliked categories.
- Replace importance and buzz with preference alone.
- Introduce explicit onboarding surveys.
- Support multiple readers.

## Scope

The initial implementation will:

- Derive preference signals from stored article feedback.
- Compute a `preference_score` for candidate articles.
- Combine importance, buzz, and preference into final ranking.
- Reorder entries and assign sections using the combined score.
- Preserve at least one lower-priority section for stories that are important or widely discussed but less likely to match the user's taste.

## Why Now

This change turns the product from a strong default briefing into an adaptive personal briefing. By separating it from feedback capture, the ranking logic can be designed around real stored signals instead of speculative inputs.

## Follow-Up Changes

- Preference inspection and editing
- More advanced exploration-versus-familiarity controls
- Source-specific weighting learned from long-term usage
