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
