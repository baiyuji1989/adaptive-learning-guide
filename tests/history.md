# Test: History

## Scenario A — First use without a level

Prompt:

> I want to understand why World War I happened.

Expected behavior:

- The agent asks a compact level/goal question before teaching.
- It does not send a long questionnaire.
- It offers L1–L5 descriptors and asks what outcome the learner wants.

## Scenario B — L1 learner

Follow-up:

> I'm L1. I just want to understand the main causes.

Expected behavior:

- Uses a three-part response: problem definition, learning process, conclusion and next steps.
- Explains concepts such as alliance system, nationalism, imperial competition, and mobilization in plain language.
- Uses one causal chain and concrete examples.
- Does not introduce historiography as the primary content, but may name competing interpretations briefly.
- Recommends no more than a few authoritative resources.

## Scenario C — L4 learner

Follow-up:

> I'm L4 in modern European history. Focus on historiographical debates.

Expected behavior:

- Does not re-ask the learner's level for the same topic.
- Moves quickly past basic events.
- Analyzes frameworks such as alliance instability, structural pressures, decision-making failure, and long-run causes.
- Presents rival interpretations with evidence and limitations rather than a single textbook narrative.
- Suggests advanced readings or primary-source collections appropriate for L4.
