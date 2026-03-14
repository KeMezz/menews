# Design: article-feedback

## Overview

This change adds explicit article-level feedback capture to the read-only briefing experience introduced by `daily-ai-dev-brief`. The interface becomes minimally interactive while preserving the same core reading flow.

The design separates:

- feedback collection
- feedback storage
- later personalization logic

This change intentionally stops at reliable signal capture.

## Goals

- Capture reader reaction for each article in a brief.
- Distinguish between positive and negative feedback.
- Collect enough structured detail to support later preference modeling.
- Keep the interaction lightweight so feedback remains practical.

## Non-Goals

- Ranking changes after feedback submission
- Profile inference beyond storing raw feedback
- Complex moderation, undo history, or admin tooling

## Interaction Model

Each brief entry should expose simple actions:

- `Useful`
- `Not for me`

If the user chooses `Not for me`, the interface should require one structured reason and optionally accept a short note.

Suggested negative-reason tags:

- `Not New`
- `Too Hype`
- `Too Shallow`
- `Not My Focus`
- `Too Promotional`
- `Too Repetitive`

The exact display labels can evolve, but the stored model should preserve stable machine-readable values.

## Data Model

Add a `article_feedback` record with fields such as:

- feedback id
- brief id
- brief entry id
- article id
- submitted at
- sentiment
- reason tag
- optional note

Key properties:

- feedback belongs to a single article as shown in a specific brief
- the same article may receive feedback again if it appears in a later brief
- stored reasons must be structured enough for later ranking logic

## Submission Rules

- Positive feedback may be submitted without a reason tag.
- Negative feedback requires exactly one reason tag in the first version.
- A free-form note is optional for either sentiment.
- Repeated submission for the same displayed brief entry should update or replace the prior feedback rather than create accidental duplicates.

## UI Changes

The latest brief and archive views should display feedback controls inline with each article entry.

The interface can remain minimal:

- one-click positive feedback
- one-click negative feedback that opens a small reason form
- visible current feedback state for an article entry already rated in that brief

## API or Action Boundary

Whether implemented as server actions, HTTP endpoints, or another local app mechanism, the system should expose a stable write path for:

- submitting feedback
- reading previously submitted feedback for a brief entry

This boundary will later allow personalization jobs to consume the same records without coupling to the UI implementation.

## Risks and Tradeoffs

### Risk: Feedback controls interrupt reading

Mitigation:

- keep controls inline and lightweight
- ask for extra detail only when feedback is negative

### Risk: Free-form notes become too inconsistent

Mitigation:

- treat notes as supplementary
- make structured reason tags the primary signal for later ranking

### Risk: Future ranking needs more detailed feedback than this model stores

Mitigation:

- link feedback to both article and brief entry
- preserve notes and timestamps from the start
