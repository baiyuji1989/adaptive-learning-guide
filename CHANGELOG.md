# Changelog

All notable changes to this project are documented here.

## [1.2] - 2026-12-26

### Added

- Automatic selection among full learning, focused follow-up, and brief answer modes.
- Goal inference when the learner gives a level but omits a goal.
- Conversation-local resource deduplication and reason-based reuse.
- Lightweight progress display rules for stage changes, progress questions, and next-stage recommendations.

### Changed

- Clarified that the three-part structure belongs to complete learning mode, not every answer.
- Kept focused follow-ups and simple questions from growing into long structured responses.

## [1.1] - 2026-12-26

### Added

- Question diagnosis for clarity, premises, scope, and mechanism-seeking intent.
- Evidence-based level calibration instead of self-report-only calibration.
- Four-state mastery tracking: not established, initial understanding, basic mastery, deeper mastery.
- Lightweight topic progression based on conversation evidence.
- Stronger language discipline for plain, concise, and technically precise explanations.

### Changed

- Reduced default testing and made observation the primary comprehension check.
- Clarified that question quality is independent of learner level.

## [0.1.2] - 2026-12-26

### Added

- Initial public release of the Agent Skill.
- Level-aware calibration for L1-L5 learners.
- Three-part learning response structure.
- Source, citation, and verification standards.
- Cross-disciplinary teaching guidance.
- Reusable test scenarios and evaluation notes.

[0.1.2]: https://github.com/baiyuji1989/adaptive-learning-guide/releases/tag/v0.1.2
