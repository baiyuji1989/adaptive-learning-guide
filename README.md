# Adaptive Learning Guide

`adaptive-learning-guide` is a cross-disciplinary learning skill for AI agents. It turns a topic request into an evidence-aware learning conversation: it diagnoses the question, treats learner self-report as a starting reference, infers understanding from conversation evidence, tracks mastery within the topic, then recommends evidence-based next steps.

## Why this exists

General Q&A often gives either an oversimplified summary or a pile of technical terms. This skill is designed to do something different:

- Ask about the learner's current familiarity and goal before substantive teaching; infer a missing goal when reasonable.
- Diagnose question clarity, premises, scope, and surface-versus-mechanism intent.
- Choose full, focused-follow-up, or brief response modes automatically.
- Treat self-assessment as an initial reference and recalibrate from evidence.
- Track four mastery states within the conversation: no understanding, initial understanding, basic mastery, and deeper mastery.
- Keep language simple and separate depth from length.
- Preserve the logic behind a conclusion instead of merely naming the result.
- Build on concepts established earlier in the conversation.
- Present controversies, limits, and competing explanations rather than treating one framework as unquestionably correct.
- Recommend real, authoritative resources and label their learning value.
- Avoid unnecessary repetition of resources within a conversation.

## Repository layout

```text
adaptive-learning-guide/
├── README.md
├── LICENSE
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── learning-levels.md
│   ├── teaching-methodology.md
│   └── source-standards.md
└── tests/
    ├── history.md
    ├── economics.md
    ├── science.md
    └── evaluation.md
```

The files under `references/` are progressive-disclosure resources. The `tests/` folder contains reusable behavioral test scenarios and the current validation report.

Current behavior version: `1.2`.

## Installation

### Codex / Agent Skills-compatible environments

1. Copy or clone the `adaptive-learning-guide/` directory into the environment's skill directory. On a typical Codex installation this is:

   ```text
   ~/.codex/skills/adaptive-learning-guide/
   ```

2. Restart or refresh the skill registry if your environment caches installed skills.
3. Invoke it explicitly with:

   ```text
   $adaptive-learning-guide
   ```

The skill can also be selected implicitly when a request is clearly about structured, personalized learning across a subject.

### Other agent runtimes

Load `SKILL.md` as the agent's instruction entrypoint. Read the referenced files when the task requires calibration, deeper teaching guidance, or source/link verification. An Agent Skills-compatible harness should read the frontmatter and route by the description.

## Intended scope

The skill supports structured learning in history, philosophy, economics, political science, sociology, education, mathematics, natural science, AI and computing, and the arts or humanities. It is not intended as a quick-answer tool for unrelated tasks, a homework-completion assistant, or a substitute for personalized medical, legal, or financial advice.

## Language behavior

The instructions are written in English for portability. Agents using the skill should reply in the learner's language by default unless the learner asks for another language.

## Testing

See [`tests/evaluation.md`](tests/evaluation.md) for the current validation matrix, passed checks, known limitations, and the first-use calibration test cases.

## Changelog

See [`CHANGELOG.md`](CHANGELOG.md) for notable changes by version.

## Maintenance

When changing behavior, update `SKILL.md` first, then only the reference files that materially affect the change. Run the scenarios in `tests/` after substantial edits.

## License

MIT. See [`LICENSE`](LICENSE).
