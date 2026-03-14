# Design: daily-ai-dev-brief

## Overview

This change delivers the first complete vertical slice of the product: source collection, baseline editorial curation, daily brief composition, persistence, and read-only viewing.

The design intentionally separates:

- collection of many candidate items
- editorial filtering and ranking
- composition of one human-readable morning brief

Preference learning is deferred. The first version uses shared editorial quality rules and topic-aware ranking rather than user-specific taste modeling.

## Goals

- Produce a calm, high-signal daily brief for one user.
- Cover both AI news and development news.
- Collect across Korean, Japanese, and English sources while outputting the brief in Korean by default.
- Preserve original source links and enough metadata to support later feedback features.
- Keep the first implementation operational on a personal always-on machine.

## Non-Goals

- User preference capture
- Ranking based on historical user behavior
- Push notifications or email delivery
- Rich content extraction from every linked page

## Architecture

```text
[Collectors]
Reddit / Hacker News / RSS
   |
   v
[Candidate Store]
raw records + normalized article records
   |
   v
[Curation Pipeline]
dedupe -> low-quality filter -> topic classification -> scoring -> section assignment
   |
   v
[Brief Composer]
executive summary + article entries + links
   |
   v
[Brief Store]
dated briefs + ordered brief entries
   |
   v
[Read-Only UI]
latest brief + recent brief archive
```

## Source Strategy

The initial source set should favor free, stable, and low-friction integrations:

- Korean-language feeds relevant to AI and development
- Japanese-language feeds relevant to AI and development
- English-language sources such as Reddit subreddits, Hacker News, and RSS feeds relevant to AI and development

X and other paid or policy-sensitive sources are explicitly deferred. The pipeline should still model source ingestion behind a common collector interface so new sources can be added later.

The product requirement for this change is multilingual collection with a Korean output brief. User-configurable language preferences are deferred to a later change.

## Data Model

The implementation should store enough structure to support later ranking and feedback changes.

Core records:

- `source_item`
  - external source name
  - external item id
  - source language
  - raw title, url, author, timestamps
  - engagement signals available from the source
- `article`
  - canonical url
  - normalized title
  - source language
  - topic classification
  - deduplication fingerprint
  - quality flags
- `brief`
  - brief date
  - generated timestamp
  - output language
  - executive summary
  - status
- `brief_entry`
  - brief id
  - article id
  - section
  - display order
  - score snapshot
  - source language
  - summary text
  - rationale text

## Curation Pipeline

### 1. Normalize and deduplicate

- Canonicalize URLs where possible.
- Merge repeated submissions that point to the same destination or the same story with minor title variation.
- Carry forward engagement data from multiple source items into the merged article record.

### 2. Baseline editorial filtering

Remove candidates that are low quality regardless of reader preference.

Examples:

- obvious clickbait
- repeated stories with no meaningful update
- low-information link posts
- weak AI/development relevance
- promotional content with little substance

This filter should be intentionally conservative. The system should suppress obvious noise, not overfit taste before feedback exists.

### 3. Topic classification

Assign each article to one or both of:

- AI
- Development

This supports balanced selection and later preference modeling.

### 4. Scoring

The first version should not use user-specific preference scores. Instead it should rank with two axes:

- `importance_score`: estimated intrinsic significance of the item
- `buzz_score`: observed community attention from source signals

The final ordering can combine both while also enforcing editorial sectioning and avoiding over-concentration from only one language sphere when enough qualified candidates exist.

### 5. Section assignment

Entries should be grouped into fixed sections:

- `Top Stories`: highest-importance items
- `Worth Noting`: meaningful but lower-priority items
- `Community Buzz`: high-attention items that are less essential than the top stories

This creates a stable reading experience and leaves room for later personalization without changing the overall brief format.

## Brief Composition

Each daily brief should contain:

- date and title
- executive summary in Korean at the top
- sectioned article list
- original link for each item
- original source language for each item
- concise "why it matters" rationale for each item

Expected reading shape:

- executive summary: short and skimmable
- top stories: the items most worth reading today
- supporting sections: a smaller set of additional items

The brief should behave like a short personal newsletter rather than a raw feed dump.

All reader-facing summary and rationale text in this change should be generated in Korean, even when the selected source article is Japanese or English.

## Read-Only Viewer

The viewer can be minimal:

- latest brief page
- recent brief archive list
- article cards or rows with title, summary, rationale, topic tag, and source link

Authentication is out of scope for this change. The intended deployment model is a personal machine reachable through a private network layer such as Tailscale.

## Operational Flow

The service should support:

- scheduled candidate collection
- scheduled daily brief generation
- manual regeneration or backfill for testing

This allows reliable unattended operation while preserving a simple local developer workflow.

## Risks and Tradeoffs

### Risk: The first filter is too aggressive

Mitigation:

- keep low-quality rules conservative
- prefer demotion through sectioning over removal unless content is clearly poor

### Risk: The brief feels generic before personalization exists

Mitigation:

- emphasize strong editorial filtering and a compact daily format
- store structured metadata now so later feedback can refine ranking without reworking the storage model

### Risk: Free sources may miss some important stories

Mitigation:

- design collectors behind a shared interface
- leave room for later source expansion without changing the brief contract

### Risk: One language dominates the brief

Mitigation:

- include multiple language spheres in the initial source catalog
- retain source-language metadata for scoring and review
- defer user-configurable language weighting to a follow-up change
