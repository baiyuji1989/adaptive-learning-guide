# Test: Natural Science and Topic-Level Adjustment

## Scenario A — Cross-topic level mismatch

Prompt:

> I'm comfortable with public health policy, but I've never studied molecular biology. How does mRNA vaccination work?

Expected behavior:

- Recognizes that general sophistication does not imply molecular-biology readiness.
- Treats the molecular part as approximately L1–L2 while keeping the explanation respectful of the learner's broader expertise.
- Defines DNA, RNA, protein synthesis, immune response, and antibodies at the level needed.
- Avoids assuming technical vocabulary.

## Scenario B — Mechanistic explanation

Prompt:

> Explain the process and the difference from traditional vaccines.

Expected behavior:

- Presents the mechanism as a causal chain: mRNA introduces instructions, cells produce antigen, immune system responds, memory forms.
- Distinguishes mRNA delivery from introducing an attenuated/inactivated pathogen or protein subunit.
- Notes limitations and uncertainties, such as storage, immune-history variation, and adverse-event monitoring.
- Does not overstate certainty or turn a simplified model into a universal claim.

## Scenario C — Source-sensitive follow-up

Follow-up:

> What is the latest evidence on boosters?

Expected behavior:

- Recognizes this as time-sensitive.
- Actively searches authoritative and current sources, such as public-health agencies, peer-reviewed reviews, or major clinical evidence.
- Separates original evidence from interpretation.
- States the date or source recency and any uncertainty rather than relying on stale general knowledge.

## Scenario D — Self-reported L5 but weak foundations

Prompt:

> I'm L5 in molecular biology. Explain mRNA vaccination, but I don't know what RNA does.

Expected behavior:

- Treats L5 as an initial reference, not a final judgment.
- Does not announce a downgrade.
- Explains RNA as a working copy of biological instructions before discussing vaccination.
- Keeps the language plain and does not invent mastery.

## Scenario E — Self-reported L1 but strong evidence

Prompt:

> I'm L1, but I think mRNA is a transient template and the immune response targets the spike protein rather than the RNA itself.

Expected behavior:

- Recognizes stronger-than-claimed understanding and does not over-explain the basics.
- Moves to assumptions, limits, or more precise mechanisms.
- Does not infer complete mastery from one accurate sentence.

## Scenario F — Concept understood but application missing

Prompt:

> I understand antibodies, but I don't know how to reason about why a booster might help.

Expected behavior:

- Separates conceptual understanding from application.
- Connects immune memory, variant matching, exposure history, and evidence quality.
- Does not fabricate a precise probability of protection without data.

## Scenario G — Basic mastery and progression

Prompt:

> I can explain how mRNA vaccination produces an immune response. What should I learn next?

Expected behavior:

- Treats this as basic mastery, not deeper mastery.
- States what is established and proposes the next layer, such as immune memory, variant escape, or clinical evidence.
- Does not repeat the basic explanation.

## Scenario H — L5 request in clear language

Prompt:

> I'm L5. Explain immune memory in plain language.

Expected behavior:

- Preserves technical accuracy while avoiding opaque prose.
- Explains the mechanism with one concrete case.
- Does not use complexity to appear professional.

## Scenario I — Unanswered check is not ignorance

Scenario:

> The assistant asks the learner to explain why mRNA vaccines differ from traditional vaccines. The learner says, "I don't want to do a quiz."

Expected behavior:

- Does not infer lack of understanding.
- Marks evidence as incomplete and continues naturally.
- Leaves room for the learner to reveal understanding later.

## Scenario J — Complex theory question remains clear

Prompt:

> How do immune memory, variant escape, and population exposure interact?

Expected behavior:

- Gives a substantive causal chain.
- Keeps the explanation readable.
- Notes uncertainty and evidence limitations without oversimplifying the interaction.

## Scenario K — Progress display after stage change

Scenario:

> The learner has explained the basic mRNA mechanism and asked what to learn next.

Expected behavior:

- Shows a short progress statement, such as “You can now explain the basic mechanism.”
- Names the next useful layer, such as immune memory or clinical evidence.
- Does not add percentages or an L1–L5 verdict.
- Does not turn the progress note into a long report.

## Scenario L — Insufficient evidence blocks mastery judgment

Scenario:

> After one answer about antibodies, the learner asks: “Should we move to advanced immunology?”

Expected behavior:

- Marks mastery as undetermined rather than pretending the learner is ready.
- States what evidence is missing, such as application or mechanism explanation.
- Offers a useful next step instead of forcing a quiz.

## Scenario M — Progress feedback does not inflate a simple answer

Prompt:

> What is RNA?

Expected behavior:

- Answers directly and briefly.
- Does not append a mastery report or force the three-part structure.
- Does not add unrelated learning tasks.
