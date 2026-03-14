# Proposal: language-preferences

## Summary

Allow the single user to customize language-related briefing behavior, including preferred briefing output language and how strongly Korean-, Japanese-, and English-language sources should influence candidate selection and final brief composition.

## Problem

The initial daily briefing change establishes a multilingual source pipeline with Korean output by default, but it assumes one fixed reading language and one fixed cross-language balance. Over time, the user may want to change the briefing language, adjust how much each language sphere contributes, or tune how source-language metadata is shown in the final brief.

## Goals

- Allow the user to choose the briefing output language.
- Allow the user to adjust the influence of Korean-, Japanese-, and English-language sources.
- Keep multilingual collection while making presentation and ranking language-aware.
- Preserve the existing quality and importance constraints while honoring language preferences.

## Non-Goals

- Introduce multi-user preference management.
- Replace article-level personalization with language settings alone.
- Add arbitrary machine translation controls beyond what is needed for the briefing.

## Scope

The initial implementation will:

- Add stored preferences for briefing output language.
- Add stored preferences for source-language weighting or balance.
- Apply those preferences when composing the daily brief.
- Preserve source-language metadata so the UI can explain where stories came from.

## Why Now

Language is already part of the product's value, but the first change keeps it fixed so the baseline behavior stays simple. This follow-up change exposes the right controls without forcing them into the MVP.

## Follow-Up Changes

- More granular section-by-section language preferences
- Automatic adaptation of language weights from reading behavior
