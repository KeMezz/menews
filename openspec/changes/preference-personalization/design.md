# Design: preference-personalization

## Overview

This change consumes the feedback records introduced by `article-feedback` and introduces long-term personalization into the daily briefing pipeline.

The design principle is:

- personalize strongly enough to reduce fatigue
- avoid over-filtering important information

The system should learn from repeated signals but preserve editorial breadth through sectioning and score balancing.

## Goals

- Learn durable user preferences from article feedback history.
- Improve ordering and selection of stories over time.
- Keep room for important or broadly relevant stories outside the user's usual taste.

## Non-Goals

- Real-time per-click adaptation during a single reading session
- Manual preference configuration screens
- Full explainability for every weight in the first version

## Preference Model

The first version should derive preference features from article attributes already captured by the pipeline, such as:

- topic classification
- source type or source identity
- recurring themes or tags
- quality flags
- community buzz patterns

Feedback should influence preference gradually rather than absolutely.

Examples:

- repeated positive feedback on open-source AI releases should raise their preference contribution
- repeated negative feedback on promotional funding news should lower their preference contribution
- a single negative signal should not permanently suppress a category

## Scoring Model

The personalized ranking model should combine:

- `importance_score`
- `buzz_score`
- `preference_score`

Expected behavior:

- strong importance can still surface a story even if preference is low
- strong preference can elevate an otherwise borderline item
- low-quality items remain excluded before personalization is applied

## Sectioning Strategy

The brief should continue using stable sections, but personalization can affect which items appear where.

Recommended behavior:

- `Top Stories`: important items with strong combined ranking
- `Worth Noting`: useful items with moderate combined ranking
- `Community Buzz`: items with high buzz or importance that are less aligned with the preference profile

This last section is critical. It preserves discovery and prevents the brief from becoming too narrow.

## Preference Updates

Preference recalculation can happen in either batch or incrementally, but the system should produce deterministic inputs for each daily brief generation run.

The profile should:

- incorporate historical feedback records
- weight more recent feedback somewhat more strongly
- avoid large swings from a single interaction

## Data Model

This change may introduce a derived `preference_profile` or equivalent stored representation containing:

- topic affinities
- source affinities
- negative preference signals
- recency-weighted aggregates
- generation timestamp

Whether stored explicitly or recomputed on demand, the model should be inspectable in code and stable enough to test.

## Risks and Tradeoffs

### Risk: The brief becomes too narrow

Mitigation:

- keep importance and buzz in the final score
- preserve a section for important but lower-affinity items

### Risk: Early feedback is too sparse or noisy

Mitigation:

- smooth preference updates over time
- require multiple signals before strong demotion occurs

### Risk: Personalization becomes difficult to reason about

Mitigation:

- keep the first scoring model simple
- log score components for generated brief entries
