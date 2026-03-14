# Tasks: article-feedback

## 1. Storage and contracts

- [ ] 1.1 Add storage for article-level feedback linked to briefs, brief entries, and canonical articles.
- [ ] 1.2 Define the allowed sentiment values and stable negative-reason tags.
- [ ] 1.3 Add a write path for submitting and updating feedback.

## 2. Interface

- [ ] 2.1 Add per-article `Useful` and `Not for me` controls to the briefing interface.
- [ ] 2.2 Require a structured reason tag when the user submits negative feedback.
- [ ] 2.3 Support an optional free-form note on feedback submission.
- [ ] 2.4 Show the current feedback state for an article already rated in the displayed brief.

## 3. Validation

- [ ] 3.1 Add tests for feedback submission, update behavior, and validation rules.
- [ ] 3.2 Add tests for reason-tag requirements on negative feedback.
- [ ] 3.3 Verify that feedback records remain available for later personalization jobs.
