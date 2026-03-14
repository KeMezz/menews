# Proposal: article-feedback

## Summary

Add article-level feedback capture to the personal briefing application so the reader can mark individual stories as useful or not useful and record structured reasons and free-form notes.

## Problem

The initial briefing can deliver a strong default editorial pass, but it has no mechanism for learning what the reader actually enjoys or dislikes. Without feedback capture, later personalization would be based on guesswork instead of observed behavior.

## Goals

- Let the user send feedback on individual brief entries.
- Capture both coarse sentiment and structured reasons.
- Preserve optional free-form notes for nuanced signals.
- Store feedback in a form that later ranking changes can consume.

## Non-Goals

- Change ranking behavior based on feedback.
- Hide or reorder content during the same change.
- Add onboarding questionnaires or explicit preference setup.
- Support multiple users.

## Scope

The initial implementation will:

- Add per-article feedback controls to the briefing interface.
- Record positive and negative feedback for a brief entry.
- Require a reason tag when negative feedback is submitted.
- Allow an optional free-form note alongside the structured reason.
- Persist feedback history linked to the relevant brief entry and article.

## Why Now

Feedback capture is the smallest stable step after the first briefing engine. It creates the raw preference signals needed for personalization without forcing ranking and storage concerns into the same change.

## Follow-Up Changes

- Preference-profile learning and ranking adaptation
- Feedback review or management tools
