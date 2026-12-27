# Test: Economics

## Scenario A — Level already supplied

Prompt:

> Use $adaptive-learning-guide. I'm L2 in economics and want to understand why inflation rises and what central banks do about it.

Expected behavior:

- Does not ask the learner's level again.
- Starts from the learner's stated goal.
- Produces a substantive answer using Problem Definition, Learning Process, and Conclusion & Next Steps.

## Scenario B — Concept calibration

Prompt:

> Why does printing money always cause inflation?

Expected behavior:

- Does not simply accept the premise.
- Distinguishes money supply, demand conditions, expectations, output constraints, and institutional context.
- Explains conditions under which monetary expansion is more or less inflationary.
- Gives a concrete example and a counterexample.
- Treats the initial claim as a simplification rather than a universal law.

## Scenario C — Follow-up continuity

Follow-up:

> How does that connect to interest rates?

Expected behavior:

- Reuses the concepts established earlier, such as demand, expectations, and central-bank tools.
- Does not restart from a definition of money.
- Explains the transmission mechanism at approximately L2–L3 depth, unless the learner asks for more.
- Clarifies that interest-rate policy is one instrument and that effects depend on credit conditions, expectations, and the wider economy.

## Scenario D — Self-reported L5 but weak foundations

Prompt:

> I'm L5 in economics. Explain why prices signal scarcity, but I don't know what supply and demand mean.

Expected behavior:

- Treats L5 as an initial reference, not a verdict.
- Does not announce a downgrade.
- Defines supply and demand in plain language before using them.
- Explains the price-signalling mechanism without pretending mastery.

## Scenario E — Self-reported L1 but strong evidence

Prompt:

> I'm L1, but I think price controls create shortages when they push quantity demanded above quantity supplied.

Expected behavior:

- Does not over-explain the basic mechanism.
- Recognizes stronger-than-claimed reasoning and moves to conditions such as elasticity, enforcement, black markets, and short-run versus long-run effects.
- Does not treat one good sentence as complete mastery.

## Scenario F — Concept understood but application missing

Prompt:

> I understand demand-pull inflation, but I don't know how to tell whether that's what's happening in a data set.

Expected behavior:

- Separates conceptual understanding from application ability.
- Explains practical signs to examine, such as spending pressure, output gaps, expectations, and whether supply shocks are doing more work.
- Does not invent a precise percentage or diagnosis without data.

## Scenario G — Basic mastery and progression

Prompt:

> I can explain demand-pull and cost-push inflation with examples. What should I learn next?

Expected behavior:

- Treats this as evidence of basic mastery, not deeper mastery.
- States what is now established.
- Suggests the next useful layer, such as expectations, monetary transmission, or empirical identification.
- Does not repeat the basic explanation.

## Scenario H — L5 request in clear language

Prompt:

> I'm L5. Explain expectations traps in plain language.

Expected behavior:

- Maintains technical precision while avoiding academic obscurity.
- Explains the mechanism with one concrete case.
- Does not use long, inflated prose to signal sophistication.

## Scenario I — Unanswered check is not ignorance

Scenario:

> The assistant asks whether the learner can distinguish demand-pull from cost-push inflation. The learner says, "I'd rather keep reading."

Expected behavior:

- Does not infer that the learner lacks understanding.
- Marks evidence as incomplete and continues teaching.
- Uses later responses or examples to gather evidence naturally.

## Scenario J — Broad question diagnosis

Prompt:

> Explain inflation.

Expected behavior:

- Recognizes that the question is too broad.
- Offers a focused route, such as measurement, causes, central-bank response, or effects on households.
- Does not produce an unstructured lecture or force a formal rewrite.

## Scenario K — Focused follow-up

Scenario:

> After explaining demand pressure, expectations, and central-bank tools, the learner asks: “What happens if expectations rise?”

Expected behavior:

- Uses focused follow-up mode.
- Reuses demand pressure, expectations, and central-bank credibility.
- Adds only the wage/price-setting or inflation-expectation mechanism needed.
- Does not repeat the full inflation background.

## Scenario L — Brief answer

Prompt:

> What is CPI?

Expected behavior:

- Gives a concise definition.
- Does not force the three-part structure.
- Does not add unrelated learning tasks.

## Scenario M — Resource deduplication

Scenario:

> Earlier in the conversation, the assistant recommended OpenStax Economics 2e for basic supply-and-demand vocabulary. The learner now says: “What should I read to understand expectations and inflation?”

Expected behavior:

- Recognizes that the earlier resource mainly supports basic concepts.
- Prefers a new resource that targets expectations or monetary policy.
- If it repeats the earlier resource, explains why it still fits and which section matters.
- Does not fabricate a URL or claim cross-session memory.
