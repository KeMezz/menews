# Tasks: language-preferences

## 1. Preference storage

- [ ] 1.1 Add storage for language preference settings.
- [ ] 1.2 Define the supported briefing output languages and source-language weighting model.

## 2. Briefing integration

- [ ] 2.1 Load language preferences during daily brief generation.
- [ ] 2.2 Render the executive summary and article copy in the configured output language.
- [ ] 2.3 Apply source-language weighting or balance when ranking and sectioning qualified candidates.
- [ ] 2.4 Preserve important stories from lower-weight languages rather than suppressing them completely.

## 3. Interface

- [ ] 3.1 Add a simple settings interface for briefing language and source-language balance.
- [ ] 3.2 Expose current language settings in a way that makes the resulting brief behavior understandable.

## 4. Validation

- [ ] 4.1 Add tests for preference storage and retrieval.
- [ ] 4.2 Add tests for output-language rendering behavior.
- [ ] 4.3 Add tests for language-weight effects on ranking without removing major stories.
