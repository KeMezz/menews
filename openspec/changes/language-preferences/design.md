# Design: language-preferences

## Overview

This change introduces explicit language preferences on top of the multilingual collection contract defined in `daily-ai-dev-brief`.

The design separates:

- source-language metadata gathered by the pipeline
- user-configurable language preferences
- the application of those preferences during brief composition

## Goals

- Let the user choose the primary language used to render the daily brief.
- Let the user bias the brief toward Korean-, Japanese-, or English-language sources.
- Keep the brief diverse enough that one setting does not accidentally erase major stories.

## Non-Goals

- Per-article manual translation controls
- Multi-user profile support
- Automatic preference learning from language choices alone

## Preference Model

The first version should support at least:

- `brief_output_language`
- per-language source weighting or target balance for Korean, Japanese, and English
- whether original source language labels are shown prominently in the brief

Preferences should remain simple, explicit, and testable.

## Application Rules

Language preferences should influence:

- the language used for generated executive summaries and article copy
- tie-breaking or ranking adjustments among otherwise qualified candidates
- section composition when enough qualified candidates exist in multiple languages

Language preferences should not:

- override the low-quality filter
- fully suppress major stories solely because they came from a low-weight language

## Data Model

Add a stored `language_preference` or equivalent record containing:

- output language
- Korean source weight
- Japanese source weight
- English source weight
- metadata display preferences
- updated timestamp

The daily brief generation flow should load these preferences before composing the brief.

## UI Changes

The personal interface should expose a simple settings surface for:

- selecting briefing language
- adjusting source-language balance
- previewing or understanding the effect of the current setting

The interface should avoid exposing raw internal scoring details in the first version.

## Risks and Tradeoffs

### Risk: Language settings reduce source diversity too aggressively

Mitigation:

- cap the effect of language weights
- preserve important stories even when they come from lower-weight languages

### Risk: Settings become too granular to use well

Mitigation:

- keep the first version to a small number of explicit controls
- default to the current multilingual collection with Korean output
