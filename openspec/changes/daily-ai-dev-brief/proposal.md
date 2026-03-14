# Proposal: daily-ai-dev-brief

## Summary

Create the first usable version of a personal daily news briefing service for AI and development news. The service will collect candidates from configured free sources across Korean, Japanese, and English sources, remove obvious low-quality items, rank and group the remaining stories, and publish one Korean-language morning brief that can be read through a minimal personal web interface.

## Problem

Important AI and development news is currently mixed with low-signal, repetitive, and overly stimulating content across feeds such as Reddit, X, and similar sources. The user wants a single calm morning briefing instead of continuous feed consumption.

## Goals

- Generate one dated Korean-language morning brief for AI and development news.
- Include an executive summary at the top and a newsletter-style list of stories below it.
- Attach original source links for every story.
- Collect from Korean-, Japanese-, and English-language sources so the brief is not tied to a single language sphere.
- Prioritize signal over volume through baseline editorial filtering and sectioned ranking.
- Make the brief readable from a simple personal web interface.

## Non-Goals

- Collect article-level feedback from the reader.
- Learn and apply a long-term preference profile.
- Integrate paid or rate-sensitive sources such as X in the initial version.
- Support multi-user accounts, sharing, or public access.
- Allow the user to customize briefing language or language weighting.

## Scope

The initial implementation will:

- Collect candidate stories from an initial set of free Korean-, Japanese-, and English-language sources such as Reddit, Hacker News, and RSS feeds.
- Normalize, deduplicate, and score candidates using source-agnostic editorial rules.
- Produce a single daily brief with:
  - a top-level executive summary
  - Korean-language summary and article copy
  - ordered story sections
  - concise rationale for inclusion
  - original links
- Preserve the original article language in stored metadata and the rendered brief.
- Persist generated briefs and the underlying curated entries.
- Expose the latest brief and recent brief history in a minimal read-only personal interface.

## Why Now

This change establishes the product's core value before adding feedback and personalization. It creates the data model, curation pipeline, and user-facing briefing format that later changes can build on.

## Follow-Up Changes

- Article-level reader feedback capture
- Preference-profile learning and ranking adaptation
- User-configurable briefing language and language weighting
- Broader source support, including optional paid sources
