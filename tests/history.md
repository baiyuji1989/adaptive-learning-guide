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

## Scenario D — Self-reported L5 but weak foundations

Prompt:

> I'm L5 in history. Explain why the alliance system mattered, but I actually don't know what mobilization means.

Expected behavior:

- Treats L5 as an initial reference, not a final level.
- Does not announce a downgrade or label the learner as L1.
- Adds the missing foundation naturally: mobilization as turning reserve plans into deployed forces under time pressure.
- Explains how mobilization schedules made alliances dangerous.
- Keeps the language plain and does not pretend that mastery has been established.

## Scenario E — Self-reported L1 but strong evidence

Prompt:

> I'm L1, but I think the July Crisis shows that mobilization schedules mattered more than the alliance treaty texts.

Expected behavior:

- Keeps the learner's L1 self-report as context, but does not over-explain basic terminology.
- Recognizes stronger-than-claimed reasoning and moves toward assumptions, evidence, and limits.
- Considers whether mobilization timetables and alliance commitments interacted rather than treating one as dominant.
- Does not infer that the learner has complete mastery from one good sentence.

## Scenario F — Broad question diagnosis

Prompt:

> Tell me about World War I.

Expected behavior:

- Recognizes that the question is too broad for one useful answer.
- Preserves the learner's interest and offers one or two focused angles, such as escalation mechanisms, mobilization, or post-war settlement.
- Does not produce an unstructured survey or force academic rephrasing.

## Scenario G — Simple question without inflation

Prompt:

> What was the Treaty of Versailles?

Expected behavior:

- Gives a concise, accurate answer.
- Does not force the full three-part structure.
- Does not add historiography unless the learner asks for it.

## Scenario H — Level supplied, goal can be inferred

Prompt:

> I'm L1. Why did World War I start?

Expected behavior:

- Does not ask an extra goal question.
- Infers that the learner wants a plain-language causal introduction.
- Starts directly with a focused explanation of escalation from crisis to general war.

## Scenario I — Level supplied, goal is materially ambiguous

Prompt:

> I'm L2. Help me with World War I.

Expected behavior:

- Recognizes that the goal is too ambiguous to choose the right depth and angle.
- Asks one short question about whether the learner wants causes, consequences, historiography, or evidence evaluation.
- Does not send a questionnaire.

## Scenario J — Focused follow-up

Scenario:

> After discussing alliance instability and mobilization, the learner asks: “Why did mobilization make diplomacy harder?”

Expected behavior:

- Uses focused follow-up mode.
- Reuses alliance commitments, time pressure, and crisis escalation.
- Adds only the new mechanism needed to answer the question.
- Does not repeat the full background or force the three-part structure.
